# User Flows

Everything below is a guess based on how these setups typically work, not a
confirmed description of how the venue actually operates today. Treat it as a
sketch to correct once there's a real conversation with the venue operator,
not as ground truth. See [`questions.md`](questions.md) for what's still
unconfirmed.

## Today: the manual process

This is unconfirmed.

1. **Finding a truck.** The venue reaches out to trucks it already knows,
   by phone, text, or email, when a slot needs filling.
2. **Booking a slot.** Date and time get agreed informally. Where this gets
   tracked, whether a calendar app, notebook, spreadsheet, or just memory,
   is unknown. See [`questions.md`](questions.md).
3. **Leading up to the date.** No formal reminder system is assumed. The
   venue likely relies on memory or an occasional check-in message.
4. **Cancellation.** A truck lets the venue know it can't make it, with an
   unknown amount of notice. The venue then scrambles, calling around to
   other trucks it knows, or accepts an empty slot for that day.
5. **No shared record.** There's no single accurate view of what's booked,
   what's open, and what fell through. Whoever manages the venue's schedule
   is the only source of truth.

## Possible future flow

This is rough and not committed to.

1. The venue posts an open slot (date, time, notes) in one place.
2. Trucks the venue already trusts can see open slots and confirm
   availability without a phone call.
3. If a truck needs to cancel, it reopens the slot in the same place, ideally
   with enough notice for the venue to react.
4. The venue has a quick way to see who's already booked and reach out to a
   backup the moment a slot opens up unexpectedly.

## What this depends on

This whole file is downstream of the "About the current process" and "About
the trucks themselves" sections in [`questions.md`](questions.md), especially
how bookings actually happen today, how much notice a cancellation typically
comes with, and whether any informal backup process already exists. Nothing
here should be treated as a requirement until those are answered.
