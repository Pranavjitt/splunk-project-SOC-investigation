# Alert configuration

## Alert 1 — SSH - Repeated Failed Login Attempt

- Search: `SPL_Queries/02_five_minute_failed_logins.spl`
- Condition: at least three failures per username/source IP in a five-minute fixed bucket.
- Schedule: configured to run every five minutes.
- Trigger condition: number of results greater than zero.
- Action: Add to Triggered Alerts.
- Severity: Medium.
- Captured status: Enabled; triggered-alert entries were visible.

## Alert 2 — SSH - Successful Login After Repeated Failures

- Search: `SPL_Queries/05_success_after_failures_rolling_window.spl`
- Condition: successful SSH login after at least two failures in the five-minute streaming window.
- Schedule: configured as a scheduled alert.
- Trigger condition: number of results greater than zero.
- Action: Add to Triggered Alerts.
- Severity: High.
- Captured status: Saved; a triggered-alert entry was visible.

## Operational note

A scheduled alert only evaluates the search over its configured time range and schedule. Ensure the time range covers the intended detection window. In production, test scheduling, throttling, deduplication, and notification delivery before relying on the alert operationally.
