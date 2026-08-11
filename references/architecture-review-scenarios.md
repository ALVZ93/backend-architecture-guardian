# Architecture Review Scenarios

Use these scenarios when the developer wants a quiz, incident, or architecture review.

## Concurrency
- Two customers reserve the same slot within milliseconds.
- Two admins update the same object at once.
- Two workers consume duplicate deliveries of the same job.

## Payments
- Payment succeeds but callback response is lost.
- Same webhook arrives 10 times.
- Refund API times out after the provider may already have refunded.
- Provider says paid while local DB update failed.

## Transactions / Outbox
- DB commit succeeds; process dies before enqueue.
- External email succeeds; process dies before marking job complete.
- One of several DB writes fails halfway through the operation.

## Cache
- Cached dashboard disagrees with source-of-truth screen.
- 50,000 users miss the same key simultaneously.
- Five backend instances all attempt the same recomputation.
- Cache invalidation fails.

## Queues
- Provider is down for one hour and 10,000 jobs accumulate.
- One poison job fails forever.
- Worker fleet restarts while jobs are in progress.
- New jobs must remain responsive while retry backlog exists.

## Auth / Multi-tenancy
- Authenticated user changes a URL ID to another tenant's resource.
- Owner token is stolen.
- Frontend hides a button but API endpoint remains callable.
- Service-role key accidentally reaches browser code.

## Database performance
- CPU reaches 100% after customer growth.
- Query scans millions of rows to return 20.
- N+1 creates hundreds of queries per page.
- Too many indexes slow a bulk import.

## Deployment / Migration
- New app deploys before schema migration is complete.
- Migration locks a table used by all requests.
- Rollback must run while old and new schemas coexist.

## Time
- Reservation crosses daylight-saving clock change.
- Expiring hold uses server-local timezone.
- Businesses operate in multiple time zones.

## Reliability
- Database unavailable for 30 seconds.
- Redis unavailable while cache and locks depend on it.
- A third-party API returns 429 for 15 minutes.
- Network timeout leaves outcome unknown.

For each scenario ask:
1. What is the source of truth?
2. What invariant must remain true?
3. What can repeat?
4. What can happen concurrently?
5. What happens if the process dies after each step?
6. What recovery mechanism exists?
7. How will production tell us it happened?
