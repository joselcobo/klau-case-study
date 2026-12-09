# Workflows

Two production workflows from the Klau ordering system, exported from a self-hosted n8n instance and sanitised for publication. They are the flagship order path and the smallest workflow that shows the staff-token pattern. The other eleven workflows of the system (session init, bill read, bill request and settle, cancel order, staff bill, takeaway entry, takeaway status, voice interpretation, panel data, error alert) are not published; they are described in the [case study](../README.md).

| File | What it does | Trigger | Nodes |
| --- | --- | --- | --- |
| `qr-order.json` | Takes an order from the diner's phone, validates the session, derives the table server-side, guards channel and availability, writes the order, extends the session, formats one ESC/POS ticket per station, checks each printer's state and prints (with an e-mail fallback when a printer is offline), answers the phone | `POST /webhook/CLIENT-qr-order` | 32 |
| `set-availability.json` | Lets staff list dishes, switch one to sold out (or back), and open or close the takeaway and delivery channels from a phone page, behind a staff token looked up in a registry table | `POST /webhook/CLIENT-set-availability` | 21 |
| `availability-reset.json` (optional) | Every morning at 06:00 venue time, sets every sold-out dish back to available; never touches menu membership | Schedule (cron), timezone `Atlantic/Canary` | 3 |

The schema these workflows read and write is in [`../schema/klau_schema.sql`](../schema/klau_schema.sql).

## `qr-order.json` — the order path

1. **Webhook** (`responseMode: responseNode`) receives `{ token, session, items[], order_type, customer_name?, pickup_phone?, delivery_*?, input_channel }`; each item carries its quantity, chosen modifiers and its own `special_request` (per line, 120 characters).
2. **Static token check** → `401 Unauthorized` if the webhook token does not match.
3. **Session validation**: a `count` aggregate against `QR_Sessions` (`token = session AND expires_at > now()`), read by a Code node that emits an explicit boolean. The `count` aggregate is used because PostgREST always returns one row for it; a plain select that returns zero rows ends an n8n branch silently.
4. **Table from the session row** — the table number is read from `QR_Sessions`, never from the request body. The body's table field is unreachable by design. A session whose table is `LLEVAR` marks a remote (pickup or delivery) order.
5. **Order number and totals** (Code node): reads the highest existing number (`Always Output Data` ON — an empty table must not end the branch) and increments; computes `order_total` and `line_count` with modifier deltas; validates pickup name/phone and the delivery address for remote orders.
6. **Customer check** → `400 missing_customer` when a remote order lacks a valid name, phone or address.
7. **Channel guard** → `409 channel_closed` when the venue has switched takeaway or delivery off in `CLIENT_Settings`.
8. **Availability guard** → `409 unavailable` if any item in the cart has `available = false` at commit time (a dish can sell out while a cart is open). The same read resolves each line's print station from `Menu.station`.
9. **Insert order**, then **insert items** (one row per line, `modifiers` as JSON, `station` persisted per line).
10. **Respond** `{ status: 'ok', order_id }` to the phone, and in parallel **extend the session** by two hours and read `CLIENT_Stations`.
11. **Format the ticket** (Code node): venue name, station label, table or `*** RECOGER ***` / `*** A DOMICILIO ***` banner, order number, items with modifiers, notes word-wrapped at 32 characters, local time (`Atlantic/Canary`, `es-ES`), 12 line feeds before the cut command, ESC/POS bold and double-size for banners. The order is split by station; a mixed order produces one ticket per station with its subtotal, the order total and a `TAMBIEN EN <other station>` line.
12. **Printer preflight**: reads each station printer's state from PrintNode. Online → the job is posted. Offline or unknown → the job is still posted (PrintNode queues it) and an alert e-mail goes out with the order details, so nothing is lost silently.

Every deny path responds with a status code *and* a JSON body — a workflow that fails before any Respond node returns HTTP 200 with an empty body, so clients and tests check the body. Voice orders enter this same workflow with `input_channel = 'voz'`; the voice interpretation workflow only proposes and never writes.

## `set-availability.json` — the staff switch

1. **Webhook** receives `{ token, action, ... }` where `token` is the staff token from the staff page URL.
2. **Staff token lookup** in `CLIENT_StaffTokens` (`token = ? AND active`, as a `count` aggregate) → `401` if absent. Staff identity, like table identity, is a server-side registry lookup on an opaque token.
3. `action = set` → `PATCH Menu` with `available` on `id = dish_id AND restaurant_id = 'CLIENT'` (the compound filter is the tenancy guard) with `Prefer: return=representation`; an empty echo means the dish does not belong to this venue → `404 dish_not_found`.
4. `action = channel` → validates `channel` (`takeaway` | `delivery`, else `400 bad_channel`) and `PATCH`es the matching `*_open` flag on the venue's `CLIENT_Settings` row; an empty echo → `404 channel_update_failed`.
5. `action = get_channels` → reads the two flags and responds with them.
6. Any other action → `GET Menu` (id, name, category, available) for the venue, ordered for display → responds with the list.

## Placeholders to fill after import

| Placeholder | Where | Put |
| --- | --- | --- |
| `REPLACE_ME` | every node's `credentials` block (`id`) | the id n8n assigns when you re-select the credential in the editor |
| `REPLACE_WITH_STATIC_TOKEN` | the first IF node of `qr-order.json` | a long random string; the same value goes in the page that calls the webhook |
| `REPLACE_WITH_ALERT_EMAIL` | the e-mail node of `qr-order.json` (from and to) | the mailbox that receives printer-offline alerts |
| `https://YOUR_PROJECT.supabase.co` | every HTTP Request node | your Supabase project URL |
| `PRINTER_ID_KITCHEN`, `PRINTER_ID_BAR` | `CLIENT_Stations` rows, not the workflow | your PrintNode printer ids |
| `CLIENT` | webhook paths, `restaurant_id` filters, table names | your venue slug, consistently with the schema |
| `VENUE NAME` | the ticket-format Code node | the name printed on tickets |

## Credentials expected (by type, created in n8n's credential store)

- **Supabase (service role)** — Header Auth or the Supabase credential type: `apikey` + `Authorization: Bearer <service_role key>`. Service-role-only tables need both headers; `apikey` alone resolves to the anonymous role.
- **PrintNode** — Basic Auth with the PrintNode API key as the username.
- **SMTP (alerts)** — any SMTP account; used only by the printer-offline fallback e-mail in `qr-order.json`.

No credential material is stored in the files: every `credentials` block carries `id: REPLACE_ME` and a generic name; re-select the credential on each node after import.

## Settings to restore after import

n8n does not carry these two settings in a file import; set them on each workflow before publishing:

- **Error workflow**: attach your global error workflow (ours emails every failure from every workflow).
- **Timezone**: the venue's timezone (`Atlantic/Canary` in the original). The ticket-format Code node also sets it explicitly, because the n8n sandbox defaults to UTC.

Import is additive: importing onto an existing canvas appends nodes. Import into an empty workflow.

## Known limits of these exports

They are read-only references for the case study. They were sanitised by a deterministic script (tenant names, project URL, static token, alert e-mail, credential ids, webhook ids, instance ids, tags, error-workflow id) and scanned for secrets and personal data before publishing; `active` is set to `false`. They were not re-imported into a clean instance as part of that process. Node positions and code comments (which reference the project's session numbers) were left as they were.

Licence: MIT (see `../LICENSE`).
