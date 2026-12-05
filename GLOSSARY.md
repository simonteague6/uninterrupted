# Uninterrupted

A minimal Android app that withholds notifications from chosen apps and delivers them as one batch at a scheduled daily time. This glossary is the shared language of that context.

## Language

**Held app**:
An app whose notifications the user has chosen to withhold until the next Summary time.
_Avoid_: Selected app, deferred app, muted app

**Held notification**:
A notification from a Held app that has been intercepted and is waiting for the next Summary time.
_Avoid_: Delayed notification, queued notification

**Summary time**:
The daily time the user schedules for batch delivery of Held notifications.
_Avoid_: Delivery time, scheduled summary time

**Digest**:
The notification stack delivered at a Summary time: one parent, one child per Held notification, covering everything collected since the previous Summary time.
_Avoid_: Batch, recap, summary

**Hold window**:
The span between consecutive Summary times, during which notifications from Held apps are withheld.
_Avoid_: Day window, collection period

**Pass-through notification**:
A notification never held regardless of its app — ongoing media, navigation, active calls, timers, and downloads.
_Avoid_: Exempt notification, whitelisted notification

**Deliver now**:
Manual early delivery of all currently-Held notifications; the Hold window restarts from that moment.
_Avoid_: Flush, early release
