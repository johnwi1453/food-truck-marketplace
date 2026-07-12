# Product

## Problem

Venues that host food trucks need to keep a rotating cast of trucks scheduled against open time slots. Right now that
coordination is entirely manual. Finding trucks happens over email, phone
calls, and word of mouth. Booking a slot means back and forth over text or
email with no shared calendar. When a truck cancels, the venue often finds out
late and has to scramble to find a replacement or just eat the loss of not
having a truck that day. There's no real visibility either. Whoever manages
the venue's schedule ends up as the single point of failure for knowing who's
booked when.

## Who this is for

There are two sides here, but the plan is not to build for both at once. A
marketplace only works once both sides have enough supply and demand to make
it worth visiting, so building for just one side first avoids that cold
start problem.

**Venues** want their calendar filled reliably.
They want to find a replacement truck fast when someone cancels, and they want
to spend less time on phone and email logistics.

**Food trucks** want visibility into open slots at venues that fit their
schedule and cuisine. They want a lower friction way to book, get paid if
that's part of the deal, and avoid double booking themselves.

## Vision

A marketplace where venues post their available slots, whether recurring or
one off. Trucks can browse and apply for open slots that match their
availability. When a cancellation happens, there's an easy refill flow, like
notifying a waitlist or reopening the slot, instead of a scramble. Both sides
share a trusted record of who's booked where and when.

## Explicit non goals

Payment processing and POS integration are not part of day one. Public
marketing pages for consumers looking for "a food truck near me tonight" are
also out of scope for now. That could be a future layer. The starting focus
stays narrow to a single venue for now.

## Why start single sided

A two sided marketplace is only useful once both sides have enough supply and
demand to make it worth visiting. Starting with a tool that helps one venue
manage its own truck relationships and calendar, even before any truck self
service exists, gets something useful out the door fast. It also allows the
real rules of the workflow to be learned before opening things up to
strangers on both sides.
