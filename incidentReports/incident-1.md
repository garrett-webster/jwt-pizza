# Incident: 2026-12-02 17-08-03

## Summary

Between 17:08:03 and 17:12:33 UTC on 2026-12-02, every pizza order placed through JWT Pizza failed with an HTTP 500. During that window 76 of 76 order attempts failed; logging in, browsing the menu and the other endpoints were unaffected.

The event was triggered by the third-party JWT Pizza Factory, which began rejecting every order request with `500 {"message":"chaos monkey"}`. The JWT Pizza Service passes factory failures straight through to the diner, with no retry or fallback, so each rejection became a failed order.

The event was detected by the Grafana "Order error rate" alert, which paged the on-call engineer through Grafana OnCall. The engineer found the factory's error response in the service's factory logs and called the support `reportUrl` included in it, which ended the factory failures. Ordering, the core revenue path, was fully unavailable for about 4.5 minutes, so this is treated as a high-severity incident. Every order attempted during the window (100%) was affected.

No support tickets or other external reports were raised.

## Detection

This incident was detected when the **Order error rate** alert (order requests returning 5xx above 20% for 1 minute) fired at 17:12 UTC, and Grafana OnCall paged the on-call engineer (Garrett Webster) at the same time. The page was acknowledged at 17:15 UTC.

That was about 4 minutes after orders started failing (17:08:03). The alert computes the error rate over a 2-minute window, evaluates every 30 seconds and must stay above 20% for 1 minute, so the earliest it could fire is roughly 1.5 to 2 minutes into an outage. The rest of the delay comes from metrics being exported and ingested in batches. The **No successful orders** alert, which looks at a 5-minute window, never fired because the outage was shorter than that window.

Time to detection could be cut by more than half by splitting the single 20% alert into tiers, where the more severe the failure rate, the shorter it has to last before alerting. A rate near 100% is never noise, so it can page almost immediately, while a smaller rise in errors still needs to persist before it pages, to avoid false alarms. With a 30-second critical tier, this incident would have paged at about 17:09 instead of 17:12.

## Impact

For 4 minutes 33 seconds, between 17:08:03 UTC and 17:12:33 UTC on 12/02/26, users could not purchase pizza.

This incident affected 100% of the order requests made in that window: 76 orders, all placed by the diner account `d@jwt.com`. Each one received an HTTP 500 response with the message `Failed to fulfill order at factory`, and no pizza JWT. Other endpoints (login, logout, menu, franchise) kept working normally.

Because the service saves an order to the database before contacting the factory, all 76 failed orders were still recorded in the diner's order history, for example order IDs 16223 through 16298.

## Timeline

All times are UTC.

- _17:07:58_ - Last successful order before the incident
- _17:08:03_ - First factory failure: `500 {"message":"chaos monkey", "reportUrl": "https://pizza-factory.cs329.click/api/support/20ba6aaa71b24c6f8774c23b70285acc/report/fvmz84p9"}`. Every order from this point fails
- _17:12_ - **Order error rate** alert fires in Grafana, and Grafana OnCall pages the on-call engineer
- _17:12_ - Engineer finds the factory error, and its `reportUrl`, in the factory log panel of the JWT Pizza Health dashboard
- _17:12:33_ - Last failed order (76 failures in total)
- _~17:12:34_ - Engineer calls the factory `reportUrl`
- _17:12:36_ - First successful order. All orders succeed from this point
- _17:15_ - Engineer acknowledges the page in Grafana OnCall
- _17:16_ - Order error rate confirmed back at 0%, and the incident is resolved in Grafana OnCall

## Response

After receiving a page at 17:12 UTC, the on-call engineer (Garrett Webster) went straight to the JWT Pizza Health dashboard, and mitigated the incident before acknowledging the page in Grafana OnCall at 17:15 UTC. The incident was resolved in OnCall at 17:16 UTC.

The dashboard showed the order error rate at 100%, with every failure classified as a factory failure rather than a service exception. The factory log panel showed the factory's response body, which named the cause (`chaos monkey`) and included a support `reportUrl`. The engineer called that URL to report the problem to the factory, and orders recovered within 3 seconds.

There were no escalations. The response itself was fast: orders recovered about 30 seconds after the page. The main delay was detection, since the alert fired about 4 minutes into the outage. A smaller one was that the recovery step (the `reportUrl`) was only visible in the raw factory log entries, not in the alert itself.

## Root cause

The JWT Pizza Factory, a third-party dependency, deliberately rejected every order request as chaos testing. The JWT Pizza Service treats the factory as a hard dependency: a failed factory call becomes a failed order, with no retry, no fallback and no queuing, so the vendor's outage became a full ordering outage for diners.

A related issue is that the service writes the order to the database before confirming it with the factory. Orders that fail at the factory are therefore left recorded as if they had been placed.

## Resolution

Service was restored by calling the support `reportUrl` that the factory returned in its error responses. This notified the factory, which stopped injecting failures. The incident was considered over once orders succeeded consistently, starting at 17:12:36 UTC, and the order error rate on the dashboard returned to 0%.

Time to mitigation could be cut by including the factory's error message and `reportUrl` directly in the alert notification, so the responder could act from the page without searching the logs first.

## Prevention

This is the first incident with this root cause. During earlier chaos testing (2026-11-24), JWT Pizza's own chaos endpoint produced the same symptom of failed orders, and the same Order error rate alert and OnCall path detected it. That earlier test validated detection, but it did not lead to any change in how the service handles factory failures.

## Action items

1. Replace the single order error rate alert with tiered alerts. Each tier uses a 1-minute rate window and is evaluated every 15 seconds:

   | Tier     | Order error rate | Sustained for | Action                  |
   | -------- | ---------------- | ------------- | ----------------------- |
   | Critical | ≥ 90%            | 30 seconds    | Page immediately        |
   | High     | ≥ 50%            | 1 minute      | Page                    |
   | Medium   | ≥ 20%            | 3 minutes     | Page                    |
   | Low      | ≥ 5%             | 10 minutes    | Notify only, no page    |

1. Add the same tiers for factory failures specifically (factory log entries with a non-200 status), so the alert names the factory as the failing component.
1. Include the factory's error message and `reportUrl` in the alert notification, and document the `reportUrl` in an on-call runbook as the vendor escalation path.
1. Retry failed factory calls with backoff, and add a timeout so a slow factory fails fast.
1. Do not save an order to the database until the factory confirms it, or mark it as failed when the factory rejects it.
1. Return a friendlier error to diners when the factory is unavailable, so they know to try again later.
