# Design Google Calendar

> A calendar service with events, recurring events, invitations, reminders, and availability.

This question is graded on the data model more than scale. The interviewer wants to see how you store a weekly meeting without one row per week, how a 9 AM meeting stays at 9 AM when the clocks change, and how one organizer edit reaches every attendee's phone.

## 1. Requirements

**Functional**
- Create, update, and delete events.
- Recurring events (daily, weekly, custom rules).
- Invite people and track responses (accepted, declined, tentative).
- Reminders and notifications.
- Free-busy view across calendars, sharing with permissions, sync to every device.

**Non-functional**
- Strong consistency for a user's own schedule.
- Correct timezone handling, including daylight saving transitions.
- Reliable, timely reminders, delivered once.
- Attendee views and free-busy results may lag by a few seconds.

Worth agreeing out loud: a recurring event is one object with a rule, not a list of dates, and the organizer's record is the authoritative copy of a meeting.

## 2. Estimation

Assume 500 million users, each creating 5 events per week.
- Writes: 2.5 billion events per week, about 4,100 per second.
- Reads: each user opens the calendar 10 times a day, one week per open. That is 5 billion reads per day, about 58,000 per second, with a morning peak.
- Storage: at about 2 KB per event, 2.5 billion per week is 5 TB per week, about 260 TB per year.

See the [estimation cheat sheet](../cheat-sheets/estimation.md).

The numbers force a read cache, since reads outnumber writes 14 to 1, and partitioning by calendar from the first version, since storage grows without bound.

## 3. API

- `POST /calendars/{calendarId}/events` with `{ title, start, end, timeZone, recurrence?, attendees?, reminders? }` returns the event with id and version.
- `GET /calendars/{calendarId}/events?timeMin=...&timeMax=...` returns expanded occurrences in the range.
- `PATCH /events/{eventId}?scope=this|following|all` edits one occurrence, the following ones, or all.
- `GET /calendars/{calendarId}/changes?syncToken=...` returns every change since the token, plus a new token.

## 4. Data model

```
Calendar    calendar_id (PK) | owner_id | name | time_zone
Event       event_id (PK) | calendar_id | organizer_id | start_utc | end_utc | start_local | time_zone | rrule | until_utc | version
Exception   series_id, original_start (PK) | overridden fields | cancelled
Attendee    event_id, user_id (PK) | calendar_id | start_utc | until_utc | status | reminders
Acl         calendar_id, grantee_id (PK) | role (free-busy, reader, writer, owner)
ChangeLog   calendar_id, seq (PK) | event_id | op | changed_at
```

Every access pattern keys on calendar_id (events in a range, busy intervals, changes after a sequence number), so calendar_id is the partition key and start_utc the sort key. A series is in range when start_utc is before the range end and until_utc is empty or after the range start, so one scan returns single events plus active series. The Attendee row copies calendar_id, start_utc, and until_utc so an invitee's calendar runs the same scan, then follows event_id. See [sharding and partitioning](../patterns/sharding-partitioning.md).

Time zone rule: a single event is an instant, so it fills start_utc and end_utc only. A series also fills start_local and time_zone ("09:00 America/New_York"), because the rule means 9 AM in that place and the UTC offset changes twice a year; its start_utc is the first occurrence. Expanding in the stored zone keeps the meeting at 9 AM through daylight saving.

The hot path is an indexed range scan with no joins, so a relational store or a wide-column store both work. See [SQL vs NoSQL](../cheat-sheets/sql-vs-nosql.md).

## 5. Storing recurring events

A rule (RRULE, for example `FREQ=WEEKLY;BYDAY=MO`) describes an unbounded series in one row. The question is when it becomes dated occurrences.

| Approach | How | Trade-off |
|----------|-----|-----------|
| Expand on write for a horizon | One occurrence row per instance for the next N months | Simple range reads; a rule edit rewrites many rows |
| Expand on read | Store the rule only; compute occurrences for the requested range | Minimal storage and one-row edits; cross-calendar queries cannot see the series |
| Hybrid with a materialized horizon | Store the rule, plus occurrence rows for the next few months in an index | Fast reads where users look, cheap edits, one more job |

Expand on read is the default. An edit touches one row, and expanding a week of one calendar takes microseconds. An Exception row keyed by series id and original start time handles "edit this one occurrence" by overriding fields or marking it cancelled.

The weak point is free-busy across 20 calendars. The hybrid fixes this: a background job writes occurrences for a rolling horizon into a busy-interval index and extends it as time advances. Reads beyond the horizon expand the rule.

## 6. High-level design

```mermaid
flowchart TB
    C[Web and mobile clients] --> GW{{API gateway}}
    GW --> ES[Event service]
    GW --> SS[Sync service]
    GW --> FB[Free-busy service]
    ES --> DB[("Events, rules,<br/>exceptions, attendees")]
    ES --> Q[[Change stream]]
    Q --> SS
    Q --> IDX[(Busy-interval index)]
    Q --> SRCH[(Search index)]
    Q --> RS[Reminder scheduler]
    RS --> NS[Notification service]
    FB --> IDX
    SS --> LOG[(Change log)]
```

- Event service: writes the event, attendee rows, and the organizer calendar's log entry in one transaction.
- Change stream: feeds sync, the busy index, search, and reminders, so none sits on the write path.
- Sync service: appends a change log entry to each attendee calendar from the stream and answers the changes call.
- Free-busy service: reads the busy-interval index for each calendar in parallel and merges the sorted intervals. It returns busy or free, never titles, unless the Acl role allows more.
- Reminder scheduler: stores (fire_time, event_id, user_id) and hands due rows to the notification service, as in [design a reminder and alert system](design-reminder-alert-system.md); a recurring reminder is rescheduled after each fire.
- Search index: an inverted index over title, description, and attendees. See [Elasticsearch and Lucene](../deep-dives/elasticsearch-lucene.md).

The path that matters is the invitation, because one write fans out to many devices:

```mermaid
sequenceDiagram
    participant O as Organizer app
    participant E as Event service
    participant Y as Sync service
    participant A as Attendee phone
    O->>E: create weekly event
    Note over E: write event, attendees, log
    E-->>O: event id, version 1
    E->>Y: event created, via stream
    Note over Y: log entry per attendee
    A->>Y: changes since token 41
    Y-->>A: new event, token 42
    Note over A: expand rule in event zone
```

Attendees hold a reference to the organizer's event, not a copy, so one organizer edit is one write on the save path; the per-attendee log entries follow from the stream. A response is a write to the Attendee row, carried back to the organizer's devices by the same stream.

## 7. Bottlenecks and trade-offs

- Morning peak: cache the expanded current week per user and invalidate on write. See [caching](../patterns/caching.md).
- Large meetings: fan out to 500 attendees from the stream, never inside the save.
- Reminder bunching: reminders bunch on the hour, so shard the scheduler by user id, not fire time, and make delivery idempotent on (event_id, user_id, fire_time).

The most common follow-up is offline conflict. Two phones edit the same event offline, then both sync. Each write carries the version it was based on, and the server rejects a stale base version. This is [optimistic locking](../cheat-sheets/optimistic-vs-pessimistic-locking.md). The rejected client fetches the current event and merges by field; same-field edits need a user choice. Last writer wins by device clock is wrong here: clocks drift, and the loser's edit disappears without notice.

## The deep dives to expect

**How does a sync token work?** The token encodes the change log sequence number the client last saw, and the server returns every entry after it plus the new sequence. Entries older than about 30 days are dropped, so an older token gets a 410 response and the client does a full fetch.

**What happens on a daylight saving change?** A recurring 9 AM meeting stored as local time plus zone stays at 9 AM. Attendees in a zone that shifts on a different date see it move by an hour, which is correct.

**How does "this and following" work?** The old rule gets an UNTIL before the split date and a new series starts there. Exceptions after the split move to the new series, so an edited occurrence survives.

**How is search kept consistent with events?** Search is fed from the change stream and lags by about a second; the list view reads the primary store and never lags.

## Related pages

- The scheduler that fires reminders on time: [design a reminder and alert system](design-reminder-alert-system.md).
- Delivering reminders to devices: [design a notification system](design-notification-system.md).
- The concurrency control behind offline edits: [optimistic vs pessimistic locking](../cheat-sheets/optimistic-vs-pessimistic-locking.md).

## Go deeper

- Full worked solution: the chapter [Design Google Calendar](https://www.designgurus.io/course-play/grokking-system-design-interview-ii/doc/design-google-calendar?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-google-calendar) in [Advanced System Design Interview, Volume II](https://www.designgurus.io/course/grokking-system-design-interview-ii?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-google-calendar), an 8-step walkthrough.
- The API contract: the lesson [Interview Question: Design a Calendar API](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/interview-question-design-a-calendar-api?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-google-calendar) in [Grokking Modern API Design Interview](https://www.designgurus.io/course/grokking-modern-api-design-interview?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-google-calendar).
- The frontend design: the lesson [Design a Calendar App](https://www.designgurus.io/course-play/grokking-the-modern-frontend-system-design-interview/doc/design-a-calendar-app?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-google-calendar) in [Grokking the Modern Frontend System Design Interview](https://www.designgurus.io/course/grokking-the-modern-frontend-system-design-interview?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-google-calendar).
- Full course: [Grokking the System Design Interview](https://www.designgurus.io/course/grokking-the-system-design-interview?utm_source=github&utm_medium=repo&utm_campaign=grokking-system-design&utm_content=questions-design-google-calendar)
