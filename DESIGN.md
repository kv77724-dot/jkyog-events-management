# DESIGN.md

## Approach

I will build a customer-facing booking flow for Sharad Utsav 2026 using
Next.js, TypeScript and PostgreSQL. The first implementation will focus
on this event, while keeping ticket, date, form and extra rules
data-driven so the domain can support other events later. There will be
no event-management dashboard; the initial event configuration will be
seeded or managed through protected APIs.

## Domain model

-   **Event / EventDate:** event details, currency, venue and the five
    dated festival occurrences.
-   **TicketType / TicketRule / TicketPrice / TicketInventory:** stable
    ticket identity, eligibility and date rules, pricing model and
    stock.
-   **Booking / BookingContact / Attendee:** one booking contact (who
    may not attend) and the people attending. Under-5s are recorded as
    attendees but do not need an entry ticket.
-   **BookingItem / TicketEntitlement:** the purchased product is
    separate from the admission granted to each person. This supports a
    Family Pass purchase creating four individual attendee entitlements,
    each with its own QR code and selected date(s).
-   **Extra / ExtraSelection:** add-ons, schedules, prices, stock and
    the attendee/date they apply to.
-   **Coupon / CouponReservation / CouponRedemption:** discount
    configuration, usage holds and confirmed usage.
-   **InventoryReservation / Payment / CheckIn:** temporary stock holds,
    payment outcome and check-in per attendee per event date.

A booking has one contact, attendees and purchased items. A purchased
item can create multiple individual entitlements: one Family Pass
creates four entitlements. Each entitlement belongs to one attendee and
has its own covered event dates and QR code. Extras belong to the
attendee receiving them and, where relevant, a specific date/session. A
unique constraint on `(ticket_entitlement_id, event_date_id)` prevents
duplicate check-in for the same date.

Prices will be stored as integer cents. Day passes are priced per person
per selected day; all-day passes cover all five dates at a fixed price;
Family Pass covers the required group for one date. The server
calculates subtotal, discount, tax and final amount.

## Rules and validation

Rule definitions use known types with configuration (for example
`AGE_RANGE`, `DATE_SELECTION`, `COMPOSITION`, `ALLOWED_DATES` and
`MAX_QUANTITY`). The frontend renders event form sections and supported
field types from a declarative API response. Shared TypeScript schemas
and pure validators provide immediate frontend feedback, but the backend
independently loads trusted configuration and validates every request. I
will not store executable JavaScript or arbitrary expressions in the
database.

The backend validates age from date of birth, ticket eligibility,
attendee/ticket matching, date selection, Family Pass composition, extra
eligibility, coupon status and price. The booking contact must be 18+.
My age-reference assumption is the first event date, so ticket category
does not change during the festival.

## API plan

- `GET /api/events` — list published/bookable events.
- `GET /api/events/:eventId/booking-config` — return event dates, ticket types, prices, rules, attendee forms, extras and coupon options.
- `POST /api/events/:eventId/quote` — validate the current booking draft and return a server-calculated price breakdown. This does not create a booking or reserve stock.
- `POST /api/events/:eventId/checkout` — perform final validation, create a pending booking, and reserve ticket/extra inventory plus coupon usage in one database transaction. Require an `Idempotency-Key`; return the booking ID, reservation expiry and authoritative amount due.
- `POST /api/bookings/:bookingId/payment` — simulate payment using the amount stored on the booking. On success, confirm the booking and consume reservations; on failure, mark payment failed and release reservations.
- `GET /api/bookings/:bookingId` — retrieve booking/payment status so the customer can recover after navigation or network loss.
- `GET /api/bookings/:bookingId/tickets` — return individual attendee ticket entitlements and QR payloads after confirmation.
- `POST /api/check-ins` — record one attendee's check-in for a specific event date; restricted to volunteer/admin access.

A quote request sends attendee DOBs, ticket type IDs, selected
event-date IDs, extra selections and an optional coupon code. It does
not send prices or totals. The quote response returns line items,
subtotal, discount, tax and total in cents.

The checkout request sends the selected attendee/ticket/date/extra data,
booking contact details and optional coupon code. The backend must not
trust a previous quote: it reloads current configuration, revalidates
all rules, recalculates the amount and atomically reserves stock and
coupon usage. The payment endpoint uses the amount stored on the pending
booking, not an amount supplied by the browser.

## Tricky cases considered

-   Age boundaries, invalid/future DOBs, a booking contact under 18, and
    a ticket type that does not match the attendee's age.
-   Attendee details staying synchronized when ticket selections change;
    free toddlers still need attendee records.
-   Different date selections per attendee; all-day tickets cannot be
    edited; Family Pass composition and one-day restriction.
-   Extras selected for dates without admission, workshop dates,
    quantity limits and sold-out stock.
-   Invalid, expired, exhausted or ineligible coupons; discounts
    exceeding the subtotal; tax and rounding.
-   Concurrent attempts for the final inventory item, double-clicks,
    idempotent checkout/payment retries, payment failure, reservation
    expiry and network loss after checkout/payment.
-   Duplicate check-in for the same attendee/date and event
    configuration changes after a booking.

Inventory and coupon usage are reserved in a database transaction during
checkout, then consumed on successful simulated payment or released on
failure/expiry. PostgreSQL constraints/locking will prevent overselling.
Confirmed bookings retain their price breakdown and configuration
version.

## Not doing in this version

I will not build an event-management dashboard, multiple-organisation
support, arbitrary user-defined rule expressions, reserved seating, real
payment-provider integration/webhooks, refunds, customer cancellations
or post-confirmation edits. These add substantial scope without being
necessary to demonstrate the required booking flow. I will focus tests
on age validation, price calculation, inventory concurrency and
important booking edge cases.

## Assumptions to document

The brief does not specify an age-reference date, tax rate/rounding
policy, `FLAT20` minimum subtotal or reservation duration. I will make
these explicit configuration/implementation decisions rather than
silently assume they are requirements. Family Pass mixing policy and
extra quantity limits are also product decisions, not stated rules in
the brief.
