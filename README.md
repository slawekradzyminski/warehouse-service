# warehouse-service

> [!IMPORTANT]
> **Migrated to Rust.** Since 30 November 2026 [Awesome LocalStack](https://github.com/slawekradzyminski/awesome-localstack) runs the Rust port [warehouse-service-rs](https://github.com/slawekradzyminski/warehouse-service-rs) (image `slawekradzyminski/warehouse-service-rs`) instead of this service. This Java repository is no longer developed; 1.8.1 is its last release.

Warehouse fulfilment for the Awesome Testing stack: shipments, returns (RMA),
suppliers, purchase orders and, since 1.6.0, the stock ledger. Extracted from
`test-secure-backend`; the backend keeps users, JWT issuance, the product
catalog (with `stock_quantity` as a projection of this service's ledger), carts,
coupons and orders.

- Contracts: `awesome-localstack/docs/WAREHOUSE_SERVICE_CONTRACT.md` and
  `awesome-localstack/docs/INVENTORY_OWNERSHIP_CONTRACT.md` (stock ledger)
- Business rules: Tier 2 of `test-secure-backend/docs/COMMERCE_AND_FULFILMENT.md`
- Stack: Spring Boot 4.1 / Java 25, Spring AOT, GraalVM native image
- Port: 4003 · OpenAPI: `/v3/api-docs` · Health: `/actuator/health` · Metrics: `/actuator/prometheus`

## Public API

Paths and bodies are identical to the backend's former endpoints:

| Path | Roles |
| --- | --- |
| `/api/v1/warehouse/**` (queue, shipments, pick list, pick/pack/ship/deliver/cancel, locations, reallocate, short-pick, reconciliation) | `ROLE_WAREHOUSE`, `ROLE_ADMIN` |
| `GET /api/v1/orders/{id}/shipment`, `GET /api/v1/orders/{id}/shipments`, `GET /api/v1/orders/{id}/shipment/tracking` | owner, or `ROLE_ADMIN` for any order |
| `GET /api/v1/tracking/{trackingNumber}` | public (no token) |
| `POST /api/v1/orders/{orderId}/returns`, `GET /api/v1/returns`, `GET /api/v1/returns/{id}` | any authenticated user, own orders only |
| `/api/v1/admin/returns/**`, `/api/v1/admin/suppliers`, `/api/v1/admin/purchase-orders/**`, `GET /api/v1/admin/inventory/reorder-suggestions` | `ROLE_ADMIN` |
| `/internal/v1/stock/**` (stock ledger, see below) | the backend only: `Authorization: Bearer <BACKEND_SERVICE_TOKEN>` |

Authentication uses the backend's RS256 access tokens (roles in the `auth`
claim). The service holds no signing secret: it verifies tokens with the public
keys from the backend's `GET /internal/v1/jwks.json`, cached by `kid` and
refetched when an unknown `kid` appears (at most once per
`JWT_JWKS_REFRESH_INTERVAL`), so backend key rotations and restarts are picked
up. Other algorithms, including HMAC, are rejected. There is no user database.
401/403 bodies are `{"message": ...}`; while the backend is unreachable and the
key is not cached yet, requests get 503.

## How it talks to the backend

`BackendClient` (Spring `RestClient`) calls `/internal/v1` on
`backend.base-url` with `X-Service-Token`. Writes follow "validate locally, call
the backend, then persist", so a failed backend call leaves no local change:

- create shipment: `GET order` → allocate the lines to locations → save one
  parcel per location → `PUT fulfilment AWAITING_PICK` (the parcels are rolled
  back if the backend refuses; see "Warehouse locations and split shipments"). The backend
  accepts a repeated `AWAITING_PICK`, so a release whose response was lost
  is recovered: on 503 the order is read again and the shipment is kept if
  the release reached the backend, and an order already `AWAITING_PICK`
  without a shipment can be released again (it is adopted);
- pick/pack/ship/deliver of a parcel: `PUT fulfilment` with the order's
  aggregate state, only when it moves forward (one call per step); ship then
  queues an `ORDER_SHIPPED` notification for the parcel, and the delivery of
  the order's last parcel an `ORDER_DELIVERED` one (and each records a
  tracking scan, see "Shipment tracking");
- cancel: `POST warehouse-cancel`, then every `AWAITING_PICK` or `PICKED`
  parcel of the order becomes `CANCELLED` (also when the backend reports the
  order as already cancelled, so a retried cancel succeeds); refused with 409
  while another parcel of the order is `PACKED` or later;
- receive return: resellable lines are restocked in the local stock ledger
  (`RETURN_RESTOCKED`, `requestId = UUID.nameUUIDFromBytes("return-" + id)`)
  in the transaction that marks the return `RECEIVED`;
- refund return: `POST orders/{id}/refunds` with the proportional amount
  (`requestId = UUID.nameUUIDFromBytes("refund-" + id)`), then the return
  becomes `REFUNDED`; the backend rejects refunds above the order total;
- approve/reject/refund return: `RETURN_UPDATED` notification;
- receive purchase order: local ledger movements (`PURCHASE_RECEIVED`, a
  request id derived from the purchase order and the receipt's `requestId`),
  in the transaction that stores the receipt. Since 1.6.0 this service no longer
  calls the backend's `POST inventory/receipts`;
- stock levels: `POST inventory/levels` from the stock level outbox, the
  one-time `GET inventory/export` and the reaper's
  `GET orders/by-reservation/{id}` (see "Stock ledger").

Backend 4xx responses keep status and message. 5xx, connection failures and a
rejected service token become 503 `{"message": "Backend unavailable"}`.

Customer notifications go through a transactional outbox
(`notification_outbox`): the row is written in the same transaction as the
shipment or return change, sent to `POST notifications` right after the
commit, and retried every 30 seconds with exponential backoff (up to 10
attempts) while the backend answers 503. Any other rejection is final. Each
row carries a `requestId`, and the backend sends one email per `requestId`, so
retries never duplicate emails. The notification carries only the template and
its properties; the backend renders the text. The after-commit send runs on a
single `notification-dispatch` thread, never on the committing request thread,
so the request releases its connection without waiting for the backend.

Connection budget: the pool has 3 connections, so a request never needs a
second one while it holds one (no `REQUIRES_NEW` under an open transaction, no
after-commit work on the request thread) and never waits on a lock or monitor
while holding one, except for the shipment, return or purchase order row lock
it took itself. Backend reads that need no lock (release snapshot, pick list,
order tracking, reconciliation, the order of a new return) run outside
transactions; only the backend mirror of a state transition runs while its
row lock, and so its single connection, is held (bounded by the 10 s backend
read timeout). `ConnectionPoolFlowTest` drives eight concurrent fulfilments
and returns against a pool of 3.

A customer may cancel an order on the backend; the backend never calls this
service, so cancellations reach it through the **event feed** (see below)
within seconds. `ShipmentReconciler` stays as a safety net and runs every ten
minutes: for orders with an `AWAITING_PICK` parcel whose order is `CANCELLED`
it cancels the unpacked parcels (`lastActor = "system"`), it adopts orders the
backend reports as `AWAITING_PICK` without a shipment (older than two minutes,
so in-flight releases are left alone; the parcels are allocated as on release
and the backend is not called), and it fills the lines of up to 100 shipments
created before 1.5.0. Between runs, a refused transition reconciles the order
immediately and answers 409 "Order was cancelled by the customer"; reads never
change a shipment's state.

### Event feed

`EventFeedPoller` reads the backend's durable domain event feed every
`warehouse.events.poll-interval` (default `PT5S`):
`GET /internal/v1/events?after={cursor}&limit=100&types=order.cancelled,stock.restore-requested`, which
answers `{events: [{sequence, id, type, occurredAt, orderId, username, data}],
nextCursor, hasMore}` ordered by `sequence`. A run follows `hasMore` for up to
ten pages.

- `stock.restore-requested`: restores the cancelled order's stock in the ledger
  (see "Stock ledger").
- `order.cancelled`: every parcel of the order that is `AWAITING_PICK` or
  `PICKED` becomes `CANCELLED` (`lastActor = "system"`, `cancelledAt` set). The backend is not called, because the order is already cancelled
  there. `PACKED` and `SHIPPED` shipments are left alone and logged (the
  backend refuses those cancellations); finished shipments and orders without
  a shipment are ignored. A warehouse cancellation echoed by the feed is a no-op.
- Each event is handled in its own transaction that locks the consumer's row in
  `event_cursors`, skips event ids already in `processed_events`, applies the
  change, records the event id and advances the cursor, so handling is
  idempotent and several instances never process one event concurrently. After
  a page the cursor moves to `nextCursor` (past events of other types).
- Backend unavailable or a 4xx from the feed: logged, the run ends and the next
  one resumes from the stored cursor. A poison event, one whose own content
  cannot be handled (for example one without an `orderId`, or a stock restore
  with an invalid or out-of-range quantity, or one whose data breaks a database
  constraint such as a duplicate key), is logged at ERROR with its id and
  recorded as processed, so it never blocks the feed. Any other database or
  transaction failure (a dropped connection, a pool or query timeout, a failed
  commit) ends the run with the cursor unchanged and the next run retries the
  event; an unexpected failure (a bug) does the same and is logged at ERROR
  with its stack trace.

### Broker transport (`EVENTS_TRANSPORT=broker`)

The same events can arrive from ActiveMQ Artemis instead of the feed
(awesome-localstack `docs/EVENT_BROKER_CONTRACT.md`). With
`warehouse.events.transport=broker` the poller does not run; a
`DefaultMessageListenerContainer` (`EventBrokerConfig`, always defined because the native image
fixes the bean graph, started only in broker mode) reads this service's queue
`<address>::<address>.warehouse-service` (address `EVENTS_BROKER_ADDRESS`, default
`awesome.commerce.events`). Each message body is one feed event; `EventBrokerListener` parses it
and hands it to `EventFeedPoller#processDelivered`, which runs the same handlers in one
transaction (a stock restore first, at most once per order), skips event ids already in `processed_events` and leaves the feed cursor alone
(switching back to the feed resumes from it).

Every failure (a body that does not parse, a malformed event, a handler or database error)
rolls the JMS session back: Artemis redelivers the message after 1, 2, 4 and 8 seconds and then
moves it to `DLQ.<queue>`. Nothing is skipped silently, unlike the feed. A valid `traceparent`
message property (the backend relay's `publish <type>` span) becomes the parent of the
`process <type>` span. The broker is not part of `/actuator/health`; the listener reconnects
every 5 seconds. Like the poller, the listener waits until the stock ledger is initialised.

The feed needs backend 3.16.0 or later. Against an older backend the request
answers 404, which is logged on every run; the reconciler still cancels
shipments, only later.

Return requests and every fulfilment write for the same order are serialised
with a database row lock (`order_locks`, `SELECT ... FOR UPDATE`), so the
returnable-quantity check and the aggregate fulfilment state hold across
several instances.

Local tables (Flyway `V1`–`V7`, schema `warehouse`): `shipments` (one parcel per
order and location: order id, owner, `location_code`, parcel unit count,
`simulated` flag), `shipment_lines` (product id, name, category and quantity per
parcel), `warehouse_locations`, `location_products` (category stocking),
`tracking_events` (carrier scans), `return_requests` (order id plus order total/subtotal
snapshot for the proportional refund), `return_items` (product id, name and
unit price snapshot), `suppliers`, `purchase_orders`, `purchase_order_lines`
(product id and name snapshot), `purchase_receipts`, `notification_outbox` (with the enqueuing request's `correlation_id` and `traceparent`), `order_locks` (with the fulfilment state last mirrored to the backend),
`event_cursors` (last feed sequence per consumer), `processed_events` (handled feed event ids) and the
stock ledger (`V7`): `stock_items`, `stock_movements`, `stock_reservations`, `stock_reservation_lines`,
`stock_restores` and `stock_level_outbox`.

## Stock ledger

Since 1.6.0 this service owns stock quantities and movements
(`INVENTORY_OWNERSHIP_CONTRACT.md`). The backend keeps `products.stock_quantity`
as a projection and calls this service for every stock-changing command. This
reverses, for stock only, the rule that the backend calls no service; the
decision is recorded in `awesome-localstack/docs/ARCHITECTURE_DECISIONS.md`.

**API** (`/internal/v1/stock`, caller `BACKEND`). The backend sends
`Authorization: Bearer <token>`. The token is compared with
`BACKEND_SERVICE_TOKEN` as SHA-256 digests in constant time. A missing or wrong
token gets 401 `{"message":"Invalid service token"}`. Without a configured token
the API answers 404 `{"message":"Not found"}`, the backend's convention for
disabled internal routes. The JWT chain is not involved.

| Call | Success | Errors |
| --- | --- | --- |
| `POST /reservations` `{"reservationId","username","lines":[{"productId","quantity"}]}` | 201 `{"reservationId","lines":[{"productId","quantityAfter","ledgerVersion"}]}`; a repeat with the same lines returns the stored body | 409 `Insufficient stock for product N` (first short product in id order, with `productId`), 409 `reservationId already used with different lines`, 404 `Product N not found` (with `productId`), 400 |
| `POST /reservations/{id}/confirm` `{"orderId"}` | 200, the reserve body; idempotent for the same order | 409 released, or confirmed for another order; 404 |
| `POST /reservations/{id}/release` | 200 `{"reservationId","status":"RELEASED"}`; idempotent | 409 for a confirmed reservation; 404 |
| `POST /adjustments` `{"productId","delta","reason","requestId","actor"}` | 201 movement plus `ledgerVersion`; a replay of `(productId, requestId)` returns the stored movement | the backend's former messages: 409 `requestId already used with different payload`, `Insufficient stock`, `Inventory quantity exceeds supported maximum`; 404 `Product not found`; 400 |
| `PUT /items/{productId}` `{"initialQuantity","actor","requestId"}` | 201 `{"productId","quantity","ledgerVersion":1}`, or 200 with the existing item unchanged | 400 |
| `DELETE /items/{productId}` | 204, also when absent | |
| `GET /items/{productId}` | 200 `{"productId","quantity","ledgerVersion"}` | 404 |
| `GET /movements?productId=&page=&size=` | 200, the backend's page format, newest first (`createdAt` desc, `id` desc), size clamped to 1–100 | 400 |

Every call answers 503 `{"message":"Stock ledger not initialised"}` until the
startup import has finished.

**Ledger rules.** Multi-product changes lock `stock_items` rows in product id
order. Every change writes one `stock_movements` row, increments the item's
`ledgerVersion` and writes the new level to `stock_level_outbox` in the same
transaction. Movement JSON matches the backend's former `InventoryMovementDto`:
nulls are written, and `createdAt` is a zone-less UTC date-time with up to
microsecond precision. Reservations deduct with `ORDER_DEDUCTED` (actor = username,
reason "Order deduction"). Confirm sets the order id on those movements. Release
writes `ORDER_RESTORED` (actor `system`, reason "Reservation released"). Receipts
and restocks use actor `warehouse-service`.

**Restores after cancel.** The event feed consumer also requests the backend's
internal event `stock.restore-requested`, which the backend records in the cancel
transaction of an order whose stock was deducted. Its data is
`{"orderId","actor","lines":[{"productId","quantity"}]}`. Each line becomes one
`ORDER_RESTORED` movement with the order id, the event's actor and reason
"Order cancellation". This happens at most once per order: `stock_restores` is
keyed by `order_id`, on top of `processed_events`. `order.cancelled` never restores
stock; it only drives the shipment cancellation, and its data is unchanged. The
restore runs in its own transaction before the event is recorded as processed.
A transient failure stops the run, and the next run retries the event. The feed
is not read before the ledger is initialised.

**Projection push.** `StockLevelDispatcher` posts the newest level per product
to the backend's `POST /internal/v1/inventory/levels`
(`{"levels":[{"productId","quantity","ledgerVersion"}]}`). It runs right after
each commit and then every `WAREHOUSE_STOCK_PUSH_RETRY_INTERVAL`. It uses the
existing `BackendClient` with `X-Service-Token`, the correlation ids and the
`traceparent` of the change. Rows are deleted once accepted and retried until
then. The backend ignores levels that are not newer.

**Reaper.** Every `WAREHOUSE_RESERVATION_REAPER_INTERVAL`, reservations still
`PENDING_CONFIRMATION` after `WAREHOUSE_RESERVATION_CONFIRM_TIMEOUT` are checked
with `GET /internal/v1/orders/by-reservation/{id}`. If the backend saved an
order for the reservation, the reaper confirms it for that order; on 404 it
releases it with reason "Reservation expired unconfirmed". While the backend is
unreachable the run stops and the next run retries.

**Startup import.** If `stock_items` and `stock_movements` are empty, the
service reads `GET /internal/v1/inventory/export?afterProductId=&limit=500`
page by page and stores everything in one transaction. Items get `ledgerVersion`
1. Movement ids and timestamps are kept, and the identity moves past the largest
id. Backend 3.24.0 and later drop their frozen movement table and export
quantities only (no `movements` list, read as empty), so a fresh database
starts with one item per product and an empty movement history; deployments
that imported from 3.22.0 or 3.23.0 keep the history they imported. Items that
already exist are skipped. One level per item is queued, so the
projections get version 1. A failed import is retried with backoff (1 s up to
30 s). Until it succeeds, the stock API answers 503 and the health component
`stockLedger` reports `IMPORTING`. `/actuator/health/readiness` is then 503.
`/actuator/health`, which the Compose healthcheck reads over `/dev/tcp`, stays
200.

**Tracing.** With tracing on, each push is a `PRODUCER` span
`push stock levels`, parented by the change that wrote the batch's first row.
Each reaped reservation is a `PRODUCER` span `reap reservation`, parented by the
checkout request that reserved it. The scheduled runs of the push retry and the
reaper are not recorded as root spans.

**Metrics.**

| Metric | Type | Meaning |
| --- | --- | --- |
| `stock_outbox_pending` | gauge | levels not pushed to the backend yet; grows while the backend is down |
| `stock_reservations_reaped_total` | counter | unconfirmed reservations the reaper released |

## Correlation IDs and logging

- `CorrelationFilter` runs right after Spring's server observation filter and
  before every other filter (Spring Security included). It keeps a valid incoming
  `X-Request-Id` (1–128 characters of `[A-Za-z0-9._-]`) and the trace id of a
  valid W3C `traceparent` (`00-<32 hex>-<16 hex>-<2 hex>`, ids not all zeros);
  anything missing or invalid is generated (a UUID request id, a random trace
  id). Every request gets a new span id. `requestId`, `traceId` and `spanId` are
  in the MDC for the request, `X-Request-Id` is returned on every response
  (also 401/403), and the MDC is cleared afterwards.
- Every backend call (`RestBackendClient`) sends the current `X-Request-Id` and a
  child `traceparent` (same trace id, new parent id).
- Event feed: each event is handled (and logged) under the `requestId` and
  `traceId` of the backend request that wrote it (optional feed fields from
  backend 3.17.0); events without them get generated ids.
- Notification outbox: the ids are stored at enqueue time (`correlation_id`,
  `traceparent`) and restored for delivery, so the `POST
  /internal/v1/notifications` carries the request id of the request that
  caused it, also on a retry. Rows from before 1.4.0 get fresh ids.
- Scheduled jobs (event poll, reconciler, carrier simulator, notification
  retries) run each tick under a generated request and trace id.
- With tracing on (below) the trace and span id in the MDC are those of the
  current span; the request id is unchanged.

## Tracing

OpenTelemetry tracing through Micrometer Tracing (OTel bridge, OTLP HTTP
exporter), compiled into the native image and **off by default**. Contract:
`localstack-lab/docs/DISTRIBUTED_LAB_CONTRACTS.md`, section 4.

| Variable | Property | Default |
| --- | --- | --- |
| `TRACING_ENABLED` | `warehouse.tracing.enabled` | `false`: nothing sampled, nothing exported |
| `TRACING_OTLP_ENDPOINT` | `management.opentelemetry.tracing.export.otlp.endpoint` | `http://jaeger:4318/v1/traces` |
| `TRACING_SAMPLING_PROBABILITY` | `management.tracing.sampling.probability` | `1.0` (new traces only; used only when enabled) |

Service name: `warehouse-service` (`spring.application.name`). Propagation: W3C
`traceparent` only (no baggage).

- **Why not `management.tracing.export.enabled`:** Spring Boot's switch is a bean
  condition, and Spring AOT fixes bean conditions when the native image is
  built. The tracing beans are therefore always present and
  `warehouse.tracing.enabled` is read at runtime (`TracingConfig`): off, the
  sampler is `AlwaysOff`; on, it is parent-based with the probability above
  for new traces. The same image runs either way.
- **Dependencies:** `spring-boot-micrometer-tracing-opentelemetry`,
  `micrometer-tracing-bridge-otel` and `opentelemetry-exporter-otlp` with the
  JDK HTTP sender instead of OkHttp: the tracing half of
  `spring-boot-starter-opentelemetry` without its OTLP metrics registry
  (metrics stay on the Prometheus scrape) and without OkHttp/Kotlin in the
  image.
- **Server spans** are parented by a valid incoming `traceparent` (the gateway
  always sends one), so the trace id in the logs and in the backend's
  `domain_events.trace_id` is the exported one.
- **Backend calls:** with tracing on the instrumented `RestClient` sends the
  `traceparent` of its client span; the hand-built child `traceparent` is only
  sent with tracing off. `X-Request-Id` is unchanged.
- **Event feed:** each event is handled in a `CONSUMER` span
  `process <type>` whose parent is the event's `traceId`/`spanId` (backend
  3.21.0). Without a `spanId` the span starts a new trace and records the
  event's trace id as the attribute `event.trace_id`.
- **Notification outbox:** the stored `traceparent` is the span current at
  enqueue time; each delivery is a `PRODUCER` span `send <TEMPLATE>` parented
  by it.
- **Scheduled jobs:** carrier steps and reconciler runs are root spans
  (Spring's scheduled-task observation). The event poll and notification
  retry runs are not recorded, so an idle feed adds no trace every 5 seconds;
  the event and delivery spans inside them are.
- `SMOKE_TRACING=true scripts/native-smoke.sh <image>` runs the native smoke
  test with tracing on and checks the OTLP export (tracing off it checks that
  nothing is exported).
- Micrometer's MDC listener is silenced; the correlation code owns the
  `traceId`/`spanId` MDC keys in both modes.

## Outbox metrics

On `/actuator/prometheus`, following the outbox convention of
`awesome-localstack/docs/ARCHITECTURE_DECISIONS.md` (ADR 3):

| Metric | Type | Meaning |
| --- | --- | --- |
| `warehouse_outbox_pending` | gauge | `notification_outbox` rows with `sent_at` null and `attempts` below 10, counted on each scrape (one indexed `count(*)`) |
| `warehouse_outbox_failed_total` | counter | rows given up by this instance since it started (final rejection or tenth failed attempt) |
- Logs: the default console lines include `[traceId,requestId]`.
  `LOGGING_STRUCTURED_FORMAT_CONSOLE=ecs` (what the server Compose sets)
  writes one ECS JSON object per line with `requestId`, `traceId` and `spanId`
  as fields; it works in the native image (`scripts/native-smoke.sh` checks it).

## Warehouse locations and split shipments

Orders ship from several locations (Flyway `V6`). `warehouse_locations` holds
`KRK` "Krakow Central" (priority 1) and `GDN` "Gdansk North" (priority 2);
lower numbers are preferred. `location_products(location_code, category, role)`
says which categories a location stocks, as `PRIMARY` or `BACKUP`; the category
`*` matches every category without its own row at that location, so products
created later in the backend are still stocked. The migration seeds `KRK *
PRIMARY` and `GDN * BACKUP` (everything ships from Krakow). The `local` and
`demo` profiles add the demo split: `GDN` is `PRIMARY` and `KRK` `BACKUP` for
`Books`, `Home & Kitchen` and `Wearables`, so a cart mixing them with, for
example, `Electronics` is shipped in two parcels.

**Allocation** (on release and adoption, `ShipmentAllocator`): the order's items
are merged by product. A line's tier is `PRIMARY` if an active location stocks
its category as `PRIMARY`, otherwise `BACKUP`; if no active location stocks it,
the release fails with 409 `No active warehouse location stocks <category>` and
nothing is written. When one active location stocks every line in that line's
tier, the highest-ranked such location (priority, then code) takes the whole
order; otherwise each line goes to the highest-ranked active location stocking
it in its tier. One `AWAITING_PICK` parcel is written per location with its
`shipment_lines`; `unique(order_id, location_code)` replaces `unique(order_id)`.
`POST /api/v1/warehouse/shipments` returns the first parcel with `parcelCount`.

**Backend mirror** (`FulfilmentAggregate`): the backend keeps one fulfilment
state per order and is unchanged. The aggregate of the order's parcels is
`AWAITING_PICK` while every non-cancelled parcel awaits pick, otherwise
`max(PICKED, min over non-cancelled parcels)`. The state sent is
`max(last mirrored, aggregate)` (`order_locks.mirrored_state`), so the backend
only moves forward, one `PUT fulfilment` per step, and only when the state
changes: the first pick of a split order makes it `PICKED` (customer
cancellation is closed from then on), it is `SHIPPED` (order status `SHIPPED`)
once every parcel has shipped and `DELIVERED` with the last delivery. The
backend's cancel/ship race keeps a single decider: a refused step whose order
turns out `CANCELLED` cancels every unpacked parcel of the order and answers
409 "Order was cancelled by the customer".

**Locking**: every write to an order's parcels (transitions, cancel, the
event feed, the reconciler, adoption, release, reallocate, short-pick, the
carrier simulator, filling legacy lines) locks the order's `order_locks` row
first, then the parcel row. The aggregate is therefore computed and mirrored by
one writer per order at a time, and a release and an adoption of the same
order create its parcels once. `MultiWarehouseConcurrencyFlowTest` races two
packers, two pickers, a pick against a customer cancellation, and a release
against an adoption.

| Endpoint | Access | Response |
| --- | --- | --- |
| `GET /api/v1/orders/{id}/shipments` | owner, `ROLE_ADMIN` | every parcel, oldest first; `[]` before release; 404 "Order not found" |
| `GET /api/v1/orders/{id}/shipment` | owner, `ROLE_ADMIN` | the first parcel (same shape plus the fields below) |
| `GET /api/v1/warehouse/locations` | `ROLE_WAREHOUSE`, `ROLE_ADMIN` | `[{code, name, city, active, priority, primaryCategories, backupCategories}]` |
| `PUT /api/v1/warehouse/locations/{code}` `{active}` | `ROLE_WAREHOUSE`, `ROLE_ADMIN` | the location; 400 without `active`; 404 unknown code. Existing parcels stay. |
| `POST /api/v1/warehouse/shipments/{id}/reallocate` `{targetLocation?}` | `ROLE_WAREHOUSE`, `ROLE_ADMIN` | the parcel now holding the lines; see below |
| `POST /api/v1/warehouse/shipments/{id}/short-pick` `{productId, missingQuantity}` | `ROLE_WAREHOUSE`, `ROLE_ADMIN` | the parcel that received the units; see below |
| `GET /api/v1/warehouse/reconciliation` | `ROLE_WAREHOUSE`, `ROLE_ADMIN` | `[{orderId, backendState, aggregateState, lastMirroredState, parcels: [{shipmentId, locationCode, status}]}]`; 503 when the backend is down |

Every shipment JSON adds `locationCode`, `locationName`, `parcelIndex`
(1-based, oldest parcel first), `parcelCount` and `lines`
(`[{productId, productName, category, quantity}]`); `totalUnits` and the pick
list are per parcel.

- **Reallocate** (only `AWAITING_PICK` parcels, else 409): without a target
  the parcel goes to the best other active location that stocks all of its
  categories (`PRIMARY` for all first, then a location where the order already
  has an `AWAITING_PICK` parcel, then priority); with `targetLocation` that
  location must exist (404), differ from the current one, be active and stock
  every category (409 otherwise). The lines merge into the order's parcel there
  (the moved parcel is removed) or, without one, the parcel itself changes
  location (same id). 409 when the order's parcel there is past
  `AWAITING_PICK` or no other location qualifies.
- **Short pick** (only `AWAITING_PICK` parcels): moves `missingQuantity` units
  of a line to the order's `AWAITING_PICK` parcel at another active location
  that stocks the category, or to a new parcel there. 404 when the product is
  not in the parcel; 409 when the quantity exceeds the line or no other active
  location stocks the category. A parcel left without lines is removed.
- Neither moves the aggregate forward, so neither calls the backend.
- **Reconciliation** lists (at most 100, lowest order id first) orders with an
  open parcel whose `max(last mirrored, aggregate)` differs from the backend's
  `fulfilmentState`, for example a customer cancellation the feed has not
  applied yet. Read-only.

**Shipments created before 1.5.0** are migrated to location `KRK`. Their lines
cannot be computed in SQL (the order snapshot lives in the backend), so V6
marks them `lines_pending` and seeds their `order_locks` row with the shipment
status as the last mirrored state. The lines (the order's items merged by
product, since such a shipment was the order's only parcel) are filled from the
order snapshot on the first read of the shipment (warehouse or customer
endpoints), before a reallocation or short pick, and by the reconciler in
batches of 100. Filling adds rows only: the shipment's state, `version` and
`updatedAt` stay. While the backend is down the lines read as `[]`; the pick
list of such a shipment is built from the order snapshot directly. Returns stay
per order: the 30-day window starts with the delivery of the order's last
parcel.

## Shipment tracking

`POST /api/v1/warehouse/shipments/{id}/ship` with a `trackingNumber` is the
manual flow, unchanged. Omitting `trackingNumber` (or sending `null`) hands the
parcel to the **simulated carrier**: the service generates a tracking number in
the carrier's format and marks the shipment `simulated`. A blank string is
still rejected with 400.

Every shipped shipment records scans in `tracking_events`: `LABEL_CREATED` at
the hand-over and `DELIVERED` on a manual delivery confirmation. For simulated
shipments, `CarrierSimulator` runs every `warehouse.carrier.step-interval`
(default `PT2M`) and advances each simulated `SHIPPED` shipment whose latest
scan is at least one interval old by one scan (batches of 100, each under a row
lock in its own transaction, so a repeated or concurrent run is a no-op):

```
LABEL_CREATED -> IN_TRANSIT (carrier hub) -> IN_TRANSIT (delivery depot)
  -> OUT_FOR_DELIVERY -> DELIVERED
```

If `abs(trackingNumber.hashCode()) % 5 == 0`, the first `OUT_FOR_DELIVERY` is
followed by `DELIVERY_FAILED` and the next step goes `OUT_FOR_DELIVERY` again.
`OUT_FOR_DELIVERY` and `DELIVERY_FAILED` queue `SHIPMENT_OUT_FOR_DELIVERY` /
`SHIPMENT_DELIVERY_FAILED` notifications (`orderId`, `carrier`,
`trackingNumber`). The `DELIVERED` step is the regular delivery (backend
`PUT fulfilment DELIVERED`, `ORDER_DELIVERED` email, `lastActor = "carrier"`); a
backend outage leaves the parcel `OUT_FOR_DELIVERY` and ends the run. Scan
locations and texts are deterministic (each carrier's hub; the delivery city is
derived from the tracking number).

`estimatedDelivery`: the delivery time once delivered; for a simulated parcel
the latest scan plus one step interval per remaining scan; for a manual parcel
the hand-over plus the carrier's nominal transit days (InPost 1, DPD 2, DHL 2,
UPS 3); `null` before the hand-over.

| Endpoint | Access | Response |
| --- | --- | --- |
| `GET /api/v1/orders/{id}/shipment/tracking` | owner, `ROLE_ADMIN` | `TrackingDto` of the order's first parcel; 404 like `GET .../shipment` |
| `GET /api/v1/tracking/{trackingNumber}` | public | `PublicTrackingDto` (no `orderId`, owner or address); 404 "Tracking number not found" |
| `POST /api/v1/warehouse/shipments/{id}/carrier/advance` | `ROLE_WAREHOUSE`, `ROLE_ADMIN` | one scan now, ignoring the interval; `TrackingDto`; 409 unless simulated and `SHIPPED` |

```json
{
  "shipmentId": 1, "orderId": 42, "carrier": "DHL", "trackingNumber": "1234567890",
  "simulated": true, "currentStatus": "IN_TRANSIT", "estimatedDelivery": "2026-11-10T12:08:00",
  "events": [
    {"status": "LABEL_CREATED", "location": "Awesome Testing Warehouse, Krakow",
     "description": "Shipping label created; the parcel is waiting for DHL pickup", "occurredAt": "2026-11-10T12:00:00"},
    {"status": "IN_TRANSIT", "location": "DHL Hub, Leipzig",
     "description": "Collected from the sender and sorted at the hub", "occurredAt": "2026-11-10T12:02:00"}
  ]
}
```

## Run

Requires Java 25 (Maven comes from the wrapper). The service is
PostgreSQL-only in every profile; H2 is a test-scope dependency for the fast
JVM unit tests only.

```bash
# Next to the backend's local profile (same localhost:5432/testdb, schema "warehouse"),
# backend at http://localhost:4001, demo suppliers seeded
./mvnw spring-boot:run -Dspring-boot.run.profiles=local

# Against PostgreSQL (schema "warehouse" is created by Flyway)
SPRING_DATASOURCE_URL='jdbc:postgresql://localhost:5432/testdb?currentSchema=warehouse' ./mvnw spring-boot:run
```

Profiles:

| Profile | Database | Backend | Notes |
| --- | --- | --- | --- |
| (none) | Postgres `jdbc:postgresql://localhost:5432/testdb?currentSchema=warehouse` | `http://localhost:4001` | token `local-warehouse-token` |
| `local` | Postgres `jdbc:postgresql://localhost:5432/testdb?currentSchema=warehouse` (user/password `postgres`) | `http://localhost:4001` | token `local-warehouse-token`, seeds demo suppliers and the demo location split, carrier step `PT30S` |
| `docker` | Postgres `jdbc:postgresql://postgres:5432/testdb?currentSchema=warehouse` | `http://backend:4001` | `WAREHOUSE_SERVICE_TOKEN` and `BACKEND_SERVICE_TOKEN` required |
| `demo` | – | – | combine as `docker,demo` to seed the demo suppliers and the demo location split; carrier step `PT30S` |

Demo suppliers (idempotent): "Nordic Electronics" (orders@nordic-electronics.test,
7 days) and "Baltic Gadgets" (purchasing@baltic-gadgets.test, 14 days).

### Environment variables

| Variable | Property | Default |
| --- | --- | --- |
| `SPRING_PROFILES_ACTIVE` | active profiles | none (Postgres on localhost) |
| `JWT_JWKS_REFRESH_INTERVAL` | `security.jwt.jwks-refresh-interval` | `10s` (minimum time between JWKS refetches for unknown key ids) |
| `WAREHOUSE_EVENTS_ENABLED` / `WAREHOUSE_EVENTS_POLL_INTERVAL` | `warehouse.events.enabled` / `.poll-interval` | `true` / `PT5S` |
| `EVENTS_TRANSPORT` | `warehouse.events.transport` | `feed` (or `broker`: Artemis listener instead of the poller) |
| `EVENTS_BROKER_ADDRESS` / `EVENTS_BROKER_CONCURRENCY` | `warehouse.events.broker.address` / `.concurrency` | `awesome.commerce.events` / `1` |
| `SPRING_ARTEMIS_BROKER_URL` / `_USER` / `_PASSWORD` | `spring.artemis.*` | `tcp://activemq:61616` / `admin` / `admin` (used only in broker mode) |
| `WAREHOUSE_RECONCILE_ENABLED` / `_INTERVAL` | `warehouse.reconcile.*` | `true` / `PT10M` |
| `WAREHOUSE_NOTIFICATIONS_RETRY_ENABLED` / `_RETRY_INTERVAL` | `warehouse.notifications.*` | `true` / `PT30S` |
| `WAREHOUSE_CARRIER_ENABLED` / `_STEP_INTERVAL` | `warehouse.carrier.enabled` / `.step-interval` | `true` / `PT2M` (`PT30S` in `local` and `demo`) |
| `WAREHOUSE_SERVICE_TOKEN` | `warehouse.service-token` | `local-warehouse-token`; no default in `docker` |
| `BACKEND_SERVICE_TOKEN` | `warehouse.backend-service-token` | unset (stock API answers 404); no default in `docker` |
| `WAREHOUSE_STOCK_IMPORT_ENABLED` | `warehouse.stock.import-enabled` | `true` (`false` starts from the local tables without the backend export) |
| `WAREHOUSE_STOCK_PUSH_RETRY_ENABLED` / `WAREHOUSE_STOCK_PUSH_RETRY_INTERVAL` | `warehouse.stock.push-retry-enabled` / `.push-retry-interval` | `true` / `PT5S` |
| `WAREHOUSE_RESERVATION_REAPER_ENABLED` / `WAREHOUSE_RESERVATION_REAPER_INTERVAL` | `warehouse.stock.reaper-enabled` / `.reservation-reaper-interval` | `true` / `PT30S` |
| `WAREHOUSE_RESERVATION_CONFIRM_TIMEOUT` | `warehouse.stock.reservation-confirm-timeout` | `PT2M` |
| `BACKEND_BASE_URL` | `backend.base-url` | `http://localhost:4001` (`http://backend:4001` in `docker`) |
| `SPRING_DATASOURCE_URL` / `_USERNAME` / `_PASSWORD` | datasource | see profiles |
| `MANAGEMENT_ENDPOINTS_WEB_EXPOSURE_INCLUDE` | actuator exposure | `health,prometheus` |
| `LOGGING_STRUCTURED_FORMAT_CONSOLE` | `logging.structured.format.console` | unset (human-readable lines with `[traceId,requestId]`); `ecs` for JSON lines |
| `TRACING_ENABLED` / `TRACING_OTLP_ENDPOINT` / `TRACING_SAMPLING_PROBABILITY` | see [Tracing](#tracing) | `false` / `http://jaeger:4318/v1/traces` / `1.0` |

## Test

```bash
./mvnw verify                 # unit, contract and flow tests + PMD + JaCoCo (90% lines / 75% branches)
./mvnw -Pfast-verify verify   # same tests without PMD and JaCoCo
```

No Docker, Postgres or backend is needed. Flow tests boot the service on H2
(`test` profile, test-scoped driver) and
replace the HTTP client with `FakeBackend`, an in-memory implementation of the
internal-API rules (including the event feed; scheduled jobs are disabled in the
`test` profile and driven explicitly). `RestBackendClientContractTest` pins every internal-API
request (method, path, query, `X-Service-Token`, JSON body) with
`MockRestServiceServer`.

## Native image

```bash
docker build -t warehouse-service:local .          # needs ~9 GB for the builder (Docker VM >= 12 GB)
docker run --rm -p 4003:4003 \
  -e SPRING_PROFILES_ACTIVE=docker \
  -e SPRING_DATASOURCE_URL='jdbc:postgresql://<postgres-host>:5432/testdb?currentSchema=warehouse' \
  -e WAREHOUSE_SERVICE_TOKEN=<token> warehouse-service:local
```

The image is PostgreSQL-only (H2 is never compiled in, so the `local` profile
does not work in it). Flyway creates the `warehouse` schema on first start.
`docker build --build-arg NATIVE_XMX=...` changes the builder heap (default 10g).

The build stage (`ghcr.io/graalvm/native-image-community:25`) runs
`./mvnw -Pnative native:compile`; the runtime stage is `debian:trixie-slim`
with the single binary, running as UID 10001. The image contains `bash`, so the
Compose healthcheck can probe `/actuator/health` through `/dev/tcp` (there is
no curl). Proposed published name: `slawekradzyminski/warehouse-service`.

`Dockerfile.jvm` builds a plain JVM image (Temurin 25 JRE) as a fallback when
no machine with enough memory for the native build is available.

Native-image hints live in `config/NativeRuntimeHints` (internal-API JSON types
and JJWT implementation classes); Flyway, PostgreSQL, H2 and Micrometer are
covered by Spring Boot and the GraalVM reachability-metadata repository.

### Footprint (measured 2026-11-08, arm64, Docker `--memory 160m`, Postgres 16)

| Metric | Value |
| --- | --- |
| Native build | ~100 s on 8 threads, builder peak RSS 8.4 GB (`-Xmx10g`) |
| Binary / image | 200 MB binary; image 99 MB compressed (`docker images` shows 408 MB unpacked) |
| Startup | Spring context 0.3 s; healthy 0.54 s after `docker run` |
| Memory idle | 55.5 MiB (`docker stats`, cgroup working set) |
| After 210 sequential + 600 concurrent (30 parallel) authenticated requests | 55–56 MiB, no OOM; process RSS 197 MB of which 54 MB anonymous and 143 MB file-mapped binary pages (reclaimable) |
| With tracing compiled in (1.5.0, measured 2026-11-14 at the end of `scripts/native-smoke.sh`) | tracing off 64.7 MiB, tracing on (`SMOKE_TRACING=true`, spans exported) 61.9 MiB; image 415 MB unpacked |
| With the stock ledger (1.6.0, measured 2026-11-14 at the end of `scripts/native-smoke.sh`, after the import, reservations, level pushes and a reaper run) | tracing off 72.5 MiB, tracing on 92.3 MiB (`docker stats`, limit 160 MiB); native build 2 min 38 s |
| Postgres connections | at most 3 (Hikari `maximum-pool-size: 3`, `minimum-idle: 1`, idle connections retired after 2 min); a request waits at most 5 s for one (`connection-timeout: 5000`), then answers 503 `{"message": "Database unavailable"}` |

Runtime tuning: the image runs with `CMD ["-Xmx64m"]` (native heap cap,
override with Compose `command`), Tomcat `threads.max: 20`, `accept-count: 50`,
JMX off, open-in-view off, no devtools. Recommended Compose `mem_limit`:
128m is enough for the measured load; 160m (the contract value) leaves headroom
for the 64 MB heap cap plus native and thread memory.

## Release pipeline

Pushing a `vX.Y.Z` tag runs `.github/workflows/publish-image.yml`:

1. `validate` checks that the commit is on `master` and that the tag matches the project version.
2. `check-prior-verification` reads the git tree of the tagged commit and compares it with
   the trees of the commits behind the last 100 successful `ci.yml` runs (GitHub API,
   `actions: read`). PRs are squash-merged, so the tag commit is new but its tree is the
   tree of the PR head that passed CI (when the branch was up to date with `master`), or
   of the `master` push whose run has already finished. For `pull_request` runs GitHub
   tests the merge commit, which has that same tree when the branch is up to date.
3. When a matching run exists, the `verify` job (`./mvnw verify` plus the amd64 native
   build and smoke test) is skipped and the run summary links the CI run that verified
   the tree. Otherwise it runs as before. Manual (`workflow_dispatch`) prereleases always
   run it, and any API error falls back to the full verification. A failed or cancelled
   `verify` still blocks the release.
4. `build` compiles the native image on an amd64 and an arm64 runner, pushes each by
   digest and runs `scripts/native-smoke.sh` against that pushed image on both paths, so
   every published architecture is booted against Postgres; `publish` merges the digests.

A tag whose tree already passed `ci.yml` publishes in about 14 minutes instead of 20.

The release does not reuse an image: `ci.yml` builds `warehouse-service:native` locally and never
pushes it, and the published image carries the release commit in its labels and is built
on both architectures. It does reuse compiled layers: on every `master` push `ci.yml`
writes the BuildKit layer cache (GitHub Actions cache, scopes `native-linux-amd64` and
`native-linux-arm64`; the `native-arm64` job runs only on pushes and also boots the arm64
binary), and `publish-image.yml` reads those scopes. When the tagged tree is the tree of
the `master` push, the native compile layers are cache hits; otherwise (cache evicted after
7 days without access, or a different tree) the build compiles from scratch as before.
PR runs read the `master` cache but never write it, so they reuse the dependency layers and,
for a PR that changes no build input (for example a Dependabot workflow bump), the whole image.
The publish build only reads the cache: exporting it from a tag ref cost about a minute per
build and no later run could read it.

## Mutation testing

- PITest: `./mvnw -Pmutation-testing test-compile pitest:mutationCoverage`
  (scope: `Carrier`, `ShipmentService`, `ShipmentAllocator`, `FulfilmentAggregate`, `ReturnService`, `RefundCalculator`,
  `PurchasingService`, `JwtTokenValidator`, `JwtTokenFilter`,
  `RestBackendClient`, `BackendErrorMapper`, `service.tracking.*`, `service.event.*`, `correlation.*`,
  `StockService`, `StockLedger`, `ReservationReaper`, `StockRestoreConsumer`). Advisory, not a gate.
