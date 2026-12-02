# Changelog — GlampSys Partner API

All notable changes to the Partner API contract are listed here. The contract
follows [Semantic Versioning](https://semver.org/): a new **major** version
removes or renames a field or changes what an endpoint does, a **minor** version
adds something, a **patch** fixes documentation or examples.

We add fields to responses without a version bump. Treat unknown fields and
unknown enum values as valid.

## 1.7.0 — 2026-11-26

### Added

- **Partner discount paid by the property.** A property can now allow you
  to give the guest a discount it pays for itself — for example a last-minute
  price cut. The limit is a whole percentage (0–50) set per property on your
  line; the default `0` means no discount.
  - `Quote` carries `partner_discount_limit_minor` (`POST /quotes` and
    `GET /quotes/{quote_id}`): the most you may give for that stay, in the
    quote's currency — the limit applied to the `accommodation` and
    `promotion` lines only, rounded down (whole crowns in CZK). The local
    tax is never discounted.
  - `POST /reservations/confirm` and
    `POST /reservations/{partner_reservation_id}/modify` accept an optional
    `partner_discount` object: `amount_minor` (integer ≥ 1, whole crowns in
    CZK) and `reason` (`last_minute`). Charge the guest the quote's total
    minus `amount_minor`; the payment check compares against that lower
    amount, your tolerance still applies on top.
  - A discount above the cap (re-computed from the line's limit in force at
    that moment) is `422 BUSINESS_RULE_VIOLATION` with
    `details.rule = PARTNER_DISCOUNT_LIMIT` and `details`
    `requested_discount_minor`, `max_discount_minor`, `max_discount_percent`,
    `currency`. Nothing is created or changed and the hold stays.
  - The reservation is stored at the discounted price: `total_price_minor`
    is the discounted price and `breakdown` gains a negative line of the new
    type `partner_discount`, so the lines still sum to the total. A later
    cancellation fee is computed from the discounted price.
  - On a modification a discount given earlier does not carry over — send
    `partner_discount` again if the new price is discounted too.
  - In the sandbox the limit is a fixed 30 %, so you can test an accepted
    and a refused discount.

### Unchanged

- Without `partner_discount` everything works exactly as in 1.6.0: GlampSys
  never infers a discount from a lower payment, which is still
  `409 PRICE_MISMATCH`.
- `409 PRICE_MISMATCH` on confirm now also lists
  `details.partner_discount_minor` when you sent a discount, and
  `expected_total_minor` is then the price after the discount.

## 1.6.1 — 2026-11-25

### Fixed

- **A paid reservation is never refused because of a rate limit.**
  `POST /reservations/confirm`, `POST /reservations/{partner_reservation_id}/modify`
  and `POST /reservations/{partner_reservation_id}/cancel` still count towards
  the `write` limit, but no longer return `429 RATE_LIMITED` when it is used
  up — the call goes through and GlampSys looks into the overrun on its side.
  The three operations no longer list `429` among their responses.
  `DELETE /quotes/{quote_id}` is still limited.
- Partner API requests no longer count towards GlampSys's general per-IP
  limit for the whole application. Before, several hundred requests a minute
  from one server could be refused below the documented per-partner limits,
  with a body outside this contract (no `error.code`). Only the limits
  documented here apply now.

### Added

- **Failed authentication is capped per source IP.** After 100 requests that
  fail authentication (`401`, or `403` for a paused account or an IP outside
  the allow-list) from one IP within 15 minutes, further requests from that IP
  get `429 RATE_LIMITED` with `error.details.rule = AUTH_FAILURES` and
  `Retry-After`. Successfully authenticated requests never count towards it,
  and a token that authenticated successfully from that same IP in the last
  48 hours still passes while the IP is blocked, until it fails
  authentication from that IP. This replaces the general per-IP limit for
  requests with a bad token.

### Documentation

- Getting started lists every error code with its HTTP status, including
  `413 PAYLOAD_TOO_LARGE` (body over 64 kB), and says what the IP allow-list
  accepts: IPv4 addresses and IPv4 CIDR ranges; IPv6 only as exact addresses.

## 1.6.0 — 2026-11-04

### Live

- **Modifying a reservation.** Change a confirmed reservation's dates, unit
  or guests (adults, children's ages, pets) in two steps:
  1. `POST /quotes` with `hold: true` and the reservation's
     `partner_reservation_id` as `modifies_partner_reservation_id` (new,
     optional). The availability check leaves out the reservation's own
     current nights, so it can move to dates that overlap them. Everything
     else is checked as for a new sale. The quote's
     `cancellation_milestones` come from the terms frozen when you confirmed
     the reservation — a modification does not change them.
  2. `POST /reservations/{partner_reservation_id}/modify` with
     `{ "quote_id": … }` and an `Idempotency-Key`. The response is the
     reservation with the new dates, unit, guests, `total_price_minor`,
     `breakdown` and `quote_id`, `status: "confirmed"`.
  - Same property and same currency only: another property is
    `422 BUSINESS_RULE_VIOLATION` with `rule: PROPERTY_CHANGE`, another
    currency `rule: CURRENCY_CHANGE`.
  - A cancelled reservation, a completed stay or one the property moved to
    its waitlist is `409 CONFLICT` (`details.reason` =
    `RESERVATION_CANCELLED` / `RESERVATION_COMPLETED` /
    `RESERVATION_NOT_MODIFIABLE`) — already when you request the quote. A
    quote for another reservation, or a quote of a new stay, is
    `409 CONFLICT` with `details.reason = QUOTE_MISMATCH`; a quote created
    before the reservation's last change, `QUOTE_SUPERSEDED`.
  - Hold rules as for confirming: an expired hold can still be applied for
    24 hours if the nights are free (`409 UNAVAILABLE` with
    `details.reason = HOLD_EXPIRED` if not), then `410 QUOTE_EXPIRED`.
  - **Money stays with you.** GlampSys does not charge or refund the guest
    and issues no document; it records the price difference as settled by
    you. **The guest hears nothing from GlampSys about the change** — tell
    them yourself. Pre-arrival and stay emails move to the new dates.
  - Your own modification does not come back to you as a
    `reservation.modified` webhook.
- `Quote` carries `modifies_partner_reservation_id` — the reservation the
  quote prices a change of, or `null`.

### Changed

- `GET /reservations/{partner_reservation_id}` returns `quote_id`,
  `total_price_minor` and `breakdown` of the quote last applied to the
  reservation — after a modification, the modification's quote. `status`
  is `modified` only when the property changed the reservation after your
  last confirmation or modification.
- The `409` of `POST /reservations/{partner_reservation_id}/modify` is
  described by its own response (`ModifyConflict`); the generic `Conflict`
  response, used only by that planned operation, is gone. Generated clients
  may rename the type.

## 1.5.0 — 2026-11-04

### Live

- **Webhooks.** GlampSys now pushes changes you did not make yourself to
  your HTTPS endpoint, signed with your webhook secret
  (`X-GlampSys-Signature: t=<unix>,v1=<hex HMAC-SHA256(secret, "<t>.<raw body>")>`).
  See "Webhooks" in the contract's introduction and in `getting-started.md`.
  - `availability.changed` — occupancy of a unit you can see in that
    environment changed: a booking or cancellation, a moved stay, a manual
    block, another partner's hold, a hold that expired, an OTA reservation.
    Changes of one unit within 30 seconds arrive as one event; `from`/`to`
    are inclusive and never in the past.
  - `reservation.cancelled` — the property cancelled one of your
    reservations. `cancellation_fee_minor`, `currency` and `cancelled_at`
    are exactly what `GET /reservations/{partner_reservation_id}` returns.
  - `reservation.modified` — the property changed the dates, unit or guest
    count of one of your reservations; `previous` holds the values before.
  - `reservation.restored` (new) — the property restored one of your
    cancelled reservations; its nights are occupied again.
  - `webhook.test` (new) — sent once when GlampSys operations tests your
    endpoint.
  - Your own API writes — holds, releasing a hold, confirming, cancelling —
    are never echoed back to you.
  - Any `2xx` within 10 seconds acknowledges. A `4xx` other than `408` and
    `429` is final; anything else is retried after 1, 5, 30, 120 and 720
    minutes (on `429` no sooner than `Retry-After`), then dropped and our
    operations team is alerted.
  - Delivery is at least once and in no guaranteed order: deduplicate on
    `event_id` (= `X-GlampSys-Delivery-Id`) and re-read the current state.

### Changed

These webhooks were `planned` until this release; nothing was delivered
under the old shape.

- Every event carries `environment` (`production` / `sandbox`): one endpoint
  receives both, so route on it. `X-GlampSys-Environment` repeats it.
- Every event's `data` carries `partner_unit_id` (your own unit ID, or
  `null` when the unit is not mapped) next to `unit_id`.
- `reservation.modified` carries `number_of_guests` in `data` and in
  `previous`, so a guest-count change is visible.
- Dates in events are `YYYY-MM-DD` strings and timestamps bare ISO 8601
  strings, as everywhere else in the contract (the planned schemas said
  `format: date` / `format: date-time`).
- A `4xx` from your endpoint other than `408` and `429` is final and not
  retried (the planned description of `400` said it would be retried).

## 1.4.0 — 2026-10-14

### Live

- `POST /reservations/{partner_reservation_id}/cancel` is deployed. It
  cancels a reservation you confirmed and releases its nights at once — in
  `GET /ari`, on the property's own website and on every other channel.
  `Idempotency-Key` is required; the body (`{ "reason": "…" }`) is optional.
  - **The money stays with you.** GlampSys never refunds the guest and never
    charges or collects a cancellation fee. The response's
    `cancellation_fee_minor` is what the property's cancellation policy
    charges for cancelling now, in the reservation's currency, computed
    exactly like the quote's `cancellation_milestones` — cancelling inside a
    milestone band costs that band's `charge_minor`. GlampSys records it as
    the property's retained revenue; settle it with the property under your
    agreement.
  - **The guest gets no cancellation email from GlampSys**, whatever email
    policy the location has with you; pending pre-arrival and stay emails
    are withdrawn. Inform the guest yourself.
  - Idempotent: the same key and body replays the original response;
    cancelling an already cancelled reservation again, with any key,
    returns `200` with its current state and no new fee.
  - A `completed` reservation (departure day has passed) cannot be
    cancelled: `409 CONFLICT` with `details.reason = RESERVATION_COMPLETED`.
    Another partner's reservation, or one from the other environment, is
    `404 NOT_FOUND`. A paused location link or an unmapped unit does not
    block cancelling.
- `GET /reservations/{partner_reservation_id}` (and the
  `GET /reservations` feed) report a cancellation made through the API with
  exactly the `cancellation_fee_minor` the cancel call returned.

### Changed

This operation was `planned` until this release; nothing was live under the
old shape.

- `POST /reservations/{partner_reservation_id}/cancel` returns the full
  `Reservation` (the same schema as `GET /reservations/{partner_reservation_id}`)
  instead of `ReservationCancellationResult`, which is removed together with
  its `cancelled_revenue_received_minor` (it always equalled
  `cancellation_fee_minor`).
- An already cancelled reservation is `200`, not `409`; `409` on cancel
  documents its codes (`CancelConflict`): `CONFLICT`
  (`RESERVATION_COMPLETED`) and `IDEMPOTENCY_KEY_REUSED`.
- `CancelReservationBody.reason` is limited to 500 characters.

## 1.3.0 — 2026-10-14

### Live

- `POST /reservations/confirm` is deployed. It turns a held quote into a
  reservation the guest has already paid you for. GlampSys records it as paid
  outside GlampSys: no charge, no payment request or reminder, no automatic
  invoice. `Idempotency-Key` is required.
  - The price is the quote's price — GlampSys does not re-price at
    confirmation. `payment` (what the guest paid you) must be in the quote's
    currency and within your account's tolerance of `total_price_minor`
    (zero unless agreed otherwise), otherwise `409 PRICE_MISMATCH` with both
    values in `details`.
  - **Late payment.** A quote whose hold has expired can still be confirmed
    for **24 hours after `expires_at`**: GlampSys re-checks, under the same
    lock every other sale takes, that the unit is still yours and active, the
    location is not paused, the nights are in season, arrival is not in the
    past and the dates are free. Free → the reservation is created at the
    quoted price. Not free → `409 UNAVAILABLE` with
    `details.reason = "HOLD_EXPIRED"`; refund the guest. After the 24 hours,
    or for a quote you released with `DELETE /quotes/{quote_id}`,
    `410 QUOTE_EXPIRED` with `details.status` (`expired` / `cancelled`).
  - A sales pause the owner sets during your hold covers the hold; confirming
    inside the pause is `409 UNAVAILABLE` with
    `details.reason = "SALES_PAUSED"`.
  - `partner_reservation_id` is your id for the reservation, unique within
    your account (`409 CONFLICT`, `details.reason =
    DUPLICATE_PARTNER_RESERVATION_ID`, when reused).
  - Guest emails after confirmation follow the email policy agreed per
    location: a confirmation without payment details (naming you and your
    `partner_reservation_id`, linking the online check-in portal) and stay
    emails, only stay emails, or nothing. GlampSys never sends a guest of a
    partner reservation a payment request, reminder or invoice.
    `guest_portal_url` in the response is the same portal link.
- `GET /reservations/{partner_reservation_id}` is deployed. Status
  (`confirmed`, `modified`, `cancelled`, `completed`), dates, guests, the
  confirmed price and, once cancelled, `cancellation_fee_minor` and
  `cancelled_at`.

### Added

- `GET /reservations?updated_since=&cursor=&limit=` — a reconciliation feed
  of your reservations changed at or after `updated_since`, oldest change
  first, paged with an opaque `next_cursor` (`limit` 1–200, default 50).
- `ConfirmReservationBody.partner_reservation_id`, `.payment`
  (`ReservationPayment`) and `.notes`; `guest.nationality` (optional,
  `ReservationGuest`).
- `Reservation.partner_reservation_reference`, `.quote_id`,
  `.partner_unit_id`, `.nights`, `.cancellation_fee_minor`, `.cancelled_at`.
- `409` on confirm documents every code it can carry
  (`ConfirmConflict`): `QUOTE_ALREADY_USED`, `CONFLICT`, `PRICE_MISMATCH`,
  `UNAVAILABLE`, `IDEMPOTENCY_KEY_REUSED`.

### Changed

These operations were `planned` until this release; nothing was live under
the old shape.

- `ConfirmReservationBody`: `quote_id`, `partner_reservation_id`, `payment`
  are required. `partner_reservation_reference` is no longer the reservation
  id — it stays an optional free-text reference.
- `POST /reservations/confirm` never re-prices the stay (the 1.2.0
  description said it would compare against a fresh price).
- `Consents.accepted_at`, `Reservation.created_at`, `.updated_at` are plain
  strings and `Reservation.check_in` / `.check_out` `YYYY-MM-DD` patterns
  instead of `format: date-time` / `format: date` — the same declaration
  change the quote endpoints got in 1.2.0.
- `GET /quotes/{quote_id}` description: an expired quote can still be
  confirmed for 24 hours (see above).

## 1.2.0 — 2026-10-14

### Live

- `POST /quotes` is deployed. It prices a stay exactly like the public booking
  engine — same rates including dynamic pricing, same automatic promotions,
  same local-tax rule — with your line's markup, and with `hold: true` holds
  the dates. A hold is serialized against every other sale of the unit,
  including the operator's own website, so of two requests for the last free
  unit exactly one gets it and the other `409 UNAVAILABLE`.
  - `hold: true` → `201`, `status: "held"`, `quote_id`, `expires_at`,
    `hold_ttl_seconds` (1800 s unless agreed otherwise, 300–3600).
    `Idempotency-Key` required.
  - `hold: false` → `200`, `status: "priced"`, `quote_id: null`; nothing is
    held, no `Idempotency-Key` needed, the hold cap is not consumed.
  - Checks run in a fixed, documented order; business rules return
    `422 BUSINESS_RULE_VIOLATION` with `error.details.rule` (`CURRENCY`,
    `CAPACITY`, `BOOKING_WINDOW`, `OUT_OF_SEASON`, `ARRIVAL_DAY`,
    `DEPARTURE_DAY`, `MIN_STAY`) and that rule's limit.
  - Active holds are capped per environment (200) and per unit (3) unless
    agreed otherwise. Over a cap: `429 RATE_LIMITED` with
    `error.details.rule = "HOLD_LIMIT"`, `error.details.scope`
    (`partner` / `unit`) and `Retry-After`.
  - The price follows the group you send. Where the operator prices by the
    number and ages of guests, the nights include per-guest surcharges for
    `adults` and each child's age on the arrival day — the same as the public
    booking engine for that group. Elsewhere the group affects only capacity
    and the local tax.
- `GET /quotes/{quote_id}` is deployed. A hold past its `expires_at` reads as
  `expired` immediately, even before the background sweep releases it.
- `DELETE /quotes/{quote_id}` is deployed. Releases the hold at once;
  idempotent.

### Added

- `Quote.partner_unit_id`, `Quote.hold_ttl_seconds` and
  `Quote.taxes.local_tax.collected_by` (`partner` / `property_on_site`).
- `CancellationMilestone.from` and `CancellationMilestone.until` — the exact
  instants (ISO 8601 UTC, both inclusive) each band applies. They are computed
  the way the cancellation fee itself is computed: from midnight **UTC** of
  the check-in day, in whole 24-hour days.
- Response header `Idempotent-Replayed: true` on a replayed response.
- Documented the idempotency details that already applied: a key is 1–255
  printable ASCII characters (pattern on `IdempotencyKeyValue`); keys are
  scoped per environment; `409 IDEMPOTENCY_KEY_REUSED` carries
  `details.state = "in_progress"` while the original request is still being
  processed; a replayed error body carries the original `request_id`; `5xx`
  and `429` are never stored.
- `409 UNAVAILABLE` with `details.reason = "PRICE_NOT_CONFIGURED"` when the
  operator has not priced some nights of the stay.
- `partner_reservation_reference` is limited to 255 characters.

### Changed

- `GET /ari` description: the indicative `price` is for the unit's included
  occupancy and excludes promotions. Version 1.1.0 said a quote comes out at
  or below the sum of the ARI nights; with per-guest surcharges (and
  short-stay surcharges) it can also come out above. The values on the wire
  do not change.

These operations were `planned` until this release; nothing was live under
the old shape.

- `DELETE /quotes/{quote_id}` returns the quote in its current state (the same
  `Quote` body as `GET`), not a separate `QuoteCancellationResult`, which is
  removed. Releasing an already expired quote returns `status: "expired"`.
- Hold caps return `429 RATE_LIMITED` (`details.rule = HOLD_LIMIT`), not
  `422 BUSINESS_RULE_VIOLATION`.
- `currency: "EUR"` on a line without EUR at a fixed rate is refused with
  `422 BUSINESS_RULE_VIOLATION` (`details.rule = CURRENCY`) instead of falling
  back to CZK.
- `guest` is optional with `hold: true` and must be absent or `null` with
  `hold: false` (`400 INVALID_REQUEST`). It is never echoed back.
- `CancellationMilestone.days_before_checkin` can be `null` — for the 100 %
  band after the last configured rule, and for the single 0 % band of a
  property without rules.
- `check_in`, `check_out` and `nightly[].date` are declared as `YYYY-MM-DD`
  patterns, and `expires_at` / `created_at` as plain strings, instead of
  `format: date` / `format: date-time` — the same declaration change `GET /ari`
  got in 1.1.0. The values on the wire do not change.

## 1.1.0 — 2026-09-18

### Live

- `GET /ari` is deployed. Availability, an indicative nightly rate and the
  stay restrictions, per unit and per day.

  `available` and `available_count` are the same numbers the GlampSys booking
  engine shows a guest on the web that day — the endpoint runs the same code,
  so a day you can sell here is a day the operator can sell.

  `price` is **indicative**. It is one night starting that day, from the rate
  plan (including dynamic pricing), with your line's markup applied, rounded
  to whole CZK. It deliberately excludes promotions, which depend on the
  length and timing of the real stay: `POST /quotes` is the binding price and
  will come out at or below the sum of the nights you see here.

  The booking window is **not** applied: a day past the operator's booking
  window can still read as available, exactly as it does on the web. `GET
  /units` gives you `booking_window_months` per unit; `POST /quotes` enforces
  it.

### Added

- `GET /ari` takes an optional `currency` query parameter (`CZK` default,
  `EUR`). `EUR` is only honoured on a line that has it enabled with a fixed
  exchange rate; anywhere else every day comes back with a null `price` and
  `price_unavailable_reason: CURRENCY_NOT_ENABLED` instead of being silently
  priced in CZK. Amounts are always minor units — haléře for CZK, cents for
  EUR, never rounded to whole euros.

### Changed

- `AriDay.date` is declared as a `YYYY-MM-DD` pattern instead of
  `format: date`. The value on the wire is unchanged — it was and is a plain
  `"2026-10-01"` string. Only the declaration changed, so that the generated
  validators accept what the endpoint actually sends. `GET /ari` was
  `planned` until this release, so nothing was built against the old
  declaration.

## 1.0.1 — 2026-09-10

### Fixed

- The server URL is `https://glampsys.cz/api/partner/v1`. Version 1.0.0 listed
  `https://api.glampsys.cz/api/partner/v1`, a host that does not exist. Nothing
  else changed: paths, request and response shapes are identical.

## 1.0.0 — 2026-09-10

First published contract.

### Live

- `GET /ping` — checks the token and returns the number of units you can reach.
- `GET /units` — mapped units with their conditions of stay: check-in and
  check-out times, minimum stay, booking window, season, allowed arrival and
  departure days (ISO 8601), cancellation rules, terms and cancellation policy
  links, and the local tax.

### Planned

Published now so you can build against the final shape; each is marked
`x-status: planned` in the contract until it is deployed.

- `GET /ari` — availability, indicative rates and restrictions per unit and day.
- `POST /quotes` — binding price of a stay, with or without holding the dates.
- `GET /quotes/{quote_id}`, `DELETE /quotes/{quote_id}` — read and release a hold.
- `POST /reservations/confirm` — turn a held quote into a reservation.
- `GET /reservations/{partner_reservation_id}` — current state of a reservation.
- `POST /reservations/{partner_reservation_id}/modify` — change dates, unit or
  guests using a new quote.
- `POST /reservations/{partner_reservation_id}/cancel` — cancel, with the
  cancellation fee calculated from the property's rules.
- Webhooks `reservation.cancelled`, `reservation.modified` and
  `availability.changed`, signed with HMAC-SHA256.
