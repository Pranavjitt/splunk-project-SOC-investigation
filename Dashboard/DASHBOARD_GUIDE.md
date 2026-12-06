# Dashboard build guide

Dashboard name: **Linux SSH Security Monitoring**

Description: Monitors SSH authentication activity and suspicious login patterns.

## Panel 1 — Failed SSH Login Attempts Over Time

```spl
index=linux sourcetype=linux_auth "Failed password"
| timechart span=5m count as failed_attempts
```

Visualization: Line chart.

## Panel 2 — Successful Logins

```spl
index=linux sourcetype=linux_auth "Accepted password"
| timechart span=5m count as successful_logins
```

Visualization: Column chart.

## Panel 3 — Successful Login After Repeated Failures

Use `SPL_Queries/05_success_after_failures_rolling_window.spl`.

Visualization: Table.

## Panel 4 — Top Source IPs by Failed SSH Attempts

```spl
index=linux sourcetype=linux_auth "Failed password"
| rex "Failed password for (?:invalid user )?(?<username>\S+) from (?<source_ip>\d+\.\d+\.\d+\.\d+)"
| stats count as failed_attempts by source_ip
| sort - failed_attempts
```

Visualization: Bar chart.

## Dashboard interpretation

The charts show the frequency and distribution of authentication events in the selected time range. The correlation table is the key investigation panel because it highlights successful logins following repeated failures. In this lab, the source is the Windows host-only adapter and the activity is intentionally generated.
