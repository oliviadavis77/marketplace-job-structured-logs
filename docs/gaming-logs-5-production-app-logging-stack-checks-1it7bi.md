# Gaming Logs: 5 Production App Logging Stack Checks for Structured JSON Search

A notification incident needs evidence that survives the retry. For a small gaming team operating across US and EU environments, choose a structured logging stack around reconstructing one delivery. Then test whether an on-call engineer can search that evidence without an administrator.

TL;DR: For a FastAPI or Express app, evaluate production JSON logs, collection, search, and dashboards as one evidence path. Require a stable logical delivery ID, a separate attempt ID, explicit outcomes, and a saved incident query. Keep critical delivery events outside a proposed sampling policy until replay tests demonstrate that reconstruction still works.

Consider a hypothetical production exercise: a scheduled tournament reminder is due, a worker records an outbound attempt, and the next event is a retry. The player reports no reminder. This is a design exercise, not an account of an observed outage. The missing fact is whether the earlier attempt was accepted, rejected, or left unresolved.

Preserve the ambiguity.

The invariant is that a retry remains distinguishable from a new notification. Acceptance also needs to remain distinguishable from confirmed delivery. Those distinctions determine the schema, the comparison criteria, and the preventative code path below.

## 1. Can a structured logging stack reconstruct production app notification failures?

Start with one question: what happened to this reminder after its scheduled time? Give the exercise a logical delivery ID, `reminder-042`, and two attempt IDs, `attempt-a` and `attempt-b`. These are illustrative identifiers. Ask an operator to retrieve the scheduler decision and both worker outcomes without using a player's email address or device token.

Define the application contract before choosing storage. A proposed event should contain its name, event time, logical delivery ID, attempt ID when applicable, environment, processing region, and classified outcome. Record the scheduling decision separately from execution. An intentional skip needs a reason; otherwise the investigator cannot distinguish suppression from missing execution evidence. For the fixture, propose six event names: `notification.scheduled`, `notification.claimed`, `notification.attempt_started`, `notification.accepted`, `notification.failed`, and `notification.outcome_unknown`. These names describe an application vocabulary, not a framework API. A valid timeline need not contain every event, but it should account for the transitions expected on the path actually taken. Leave missing transitions visible rather than filling them with an inferred success.

An absent failure event is not a success receipt.

A trace ID can help connect request and worker activity. Keep the delivery ID independently searchable so the runbook does not depend on a particular trace being available. The OpenTelemetry sampling concepts distinguish decisions made at the start of a trace from decisions informed by later trace data. Those concepts do not establish that a notification's complete incident record will be retained.

The practical pitfall is treating a timeout as proof of rejection. In this design, an unresolved response becomes `outcome_unknown`. Require the delivery adapter to establish acceptance or rejection before assigning either classification.

## 2. Compare evidence paths with the same incident fixture

There is no universal easiest stack without the team's operating constraints. Compare architectural choices using the same reminder exercise.

| Candidate design | Proposed benefit to test | Responsibility to accept |
| --- | --- | --- |
| JSON events sent to managed search | Self-service investigation with less search-cluster administration | Verify ingestion, access, retention, and export |
| JSON events collected into team-operated search | Control over processing and storage configuration | Own collection, upgrades, capacity, and recovery |
| Searchable recent events plus a retained archive | Separate active investigation from longer evidence retention | Prove that archived events can be recovered and joined |

These are evaluation hypotheses, not measured performance claims. Replay the fixture and record which manual steps were necessary to recover its timeline. Test access with the permissions an incident responder will actually have.

Make US and EU handling explicit. Identify allowed event destinations, authorized query access, and fields permitted in exported results. A `region` field does not prove where processing occurs. Validate the deployment against the team's requirements and use synthetic player references in test data.

Ownership matters during a page.

The trade-off with team-operated search is the maintenance responsibility the team agrees to carry. Managed search still requires verification of ingestion and evidence recovery. An archive introduces a second retrieval workflow. Include retention and ingestion volume in the review, but don't let a price estimate substitute for a completed reconstruction.

## 3. Put the evidence boundary before the send

Define a durable delivery journal as application state, then export its events for search. Under this proposed policy, the worker records an attempt before starting an external send. If that journal write fails, it returns without sending.

This policy has a limitation: it makes delivery depend on the journal being writable.

The Go example isolates that boundary from the web framework. Its interfaces are implementation contracts. The example does not implement a durable journal, queue claims, or a delivery guarantee.

```go
package delivery

import (
    "context"
    "errors"
)

type Event struct {
    Name       string `json:"event"`
    DeliveryID string `json:"delivery_id"`
    AttemptID  string `json:"attempt_id"`
    Outcome    string `json:"outcome"`
}

type Journal interface {
    Append(context.Context, Event) error
}

type Sender interface {
    // The adapter defines the scope and lifetime of this key.
    Send(ctx context.Context, idempotencyKey string) error
}

func Attempt(ctx context.Context, j Journal, s Sender,
    deliveryID, attemptID string) error {
    event := Event{
        Name:       "notification.attempt_started",
        DeliveryID: deliveryID,
        AttemptID:  attemptID,
        Outcome:    "pending",
    }
    if err := j.Append(ctx, event); err != nil {
        return err
    }

    sendErr := s.Send(ctx, deliveryID)
    event.Name = "notification.accepted"
    event.Outcome = "accepted"
    if sendErr != nil {
        // A generic error does not establish remote rejection.
        event.Name = "notification.outcome_unknown"
        event.Outcome = "unknown"
    }
    recordErr := j.Append(ctx, event)
    return errors.Join(sendErr, recordErr)
}
```

Define a nil send result as acceptance under the adapter's contract. Add a confirmed failure classification only when that adapter has a documented basis for it. A later receipt should have its own event.

Acceptance is not proof that the player saw the reminder.

The same delivery ID is passed on each retry. That expresses an idempotency intention, not a duplicate-prevention guarantee. Verify the actual sender's key scope and lifetime. If it cannot honor the required contract, require reconciliation or a different delivery mechanism. Give a genuinely new reminder a new logical ID; reusing the key across distinct notifications would erase a distinction the incident record needs to preserve.

The uncomfortable case is a crash after sending but before the final journal append. The fixture must leave that attempt unresolved. Do not interpret its error return as an instruction to resend blindly. A worker needs a reconciliation policy for this window, plus durable ownership of the job. Search export is another responsibility: a successful journal append says nothing about when the corresponding event becomes searchable. The design therefore needs a way to inspect the journal when export is delayed, and a way to detect that delay before an investigator mistakes a partial search result for a complete timeline.

Keep that window in the runbook.

## 4. Test reconstruction during deployment

Exercise five cases: acceptance, an explicit rejection where the adapter can establish it, an ambiguous timeout, repeated queue delivery, and journal failure before sending. Add an event that reaches search after a later event. Require the query to distinguish event time from arrival order.

Write expected outcomes first.

A repeated queue delivery should remain attributable to the original notification. Journal failure before sending should leave the sender uncalled. A crash after sending should leave an unresolved attempt for reconciliation. These are proposed test expectations, not reported measurements.

Then pause export in a controlled environment. Verify how an operator learns that search is behind the journal, restore export, and replay the backlog. Inspect missing and repeated records. Require a stable journal event identifier so a repeated export remains distinguishable from another send.

Use aggregate metrics for delivery failures and evidence delays, with bounded labels such as environment and outcome. Keep delivery IDs in searchable event records. The metric naming guidance in the references warns about resource consequences from additional label dimensions and high-cardinality labels; an identifier for every notification is a poor default for an aggregate metric.

For a schema change, keep the incident query working across old and new records, or version the query alongside the rollout. Another team member should be able to reconstruct the fixture using ordinary incident access.

That is the self-service test.

## 5. Define where the policy does not fit

A durable journal before every send may be unsuitable for disposable presence hints when the team explicitly accepts missing delivery evidence. Use a lighter event path for that case and document its limitation. Do not silently apply the exception to reminders that require an accountable delivery history.

There is a second boundary.

If the incident question is whether the player received or read a notification, establish what receipt evidence the channel can provide. Without that evidence, the finding may remain limited to acceptance or an unresolved attempt. No search dashboard can establish a receipt that the system never recorded.

Choose the logging architecture after the reconstruction fixture passes and ownership is assigned. Keep the journal recoverable, make unresolved attempts searchable, and require a reasoned retry decision. For a missed tournament reminder, those checks provide a concrete selection rule.

## References

The metric guidance supports the label-cardinality discussion. The sampling concepts support the distinction between head and tail decisions; they do not establish an event-retention guarantee. The event vocabulary, interfaces, and acceptance tests above are proposed engineering practices.

## Sources

- Prometheus metric and label naming guidance: https://prometheus.io/docs/practices/naming/
- OpenTelemetry sampling concepts: https://opentelemetry.io/docs/concepts/sampling/
