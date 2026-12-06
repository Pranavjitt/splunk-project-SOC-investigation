# Investigation Report — SSH Authentication Monitoring

## Executive summary

A small blue-team lab was built to collect Ubuntu SSH authentication events in Splunk, detect repeated password failures, and identify successful authentication following repeated failures. The project demonstrates log forwarding, SPL field extraction and aggregation, event correlation, scheduled alert configuration, and dashboard visualization.

The test activity was intentionally generated from the Windows host-only interface to the Ubuntu VM. The observed source address was `192.168.56.1`, which belongs to the lab's Windows host. The activity is therefore a controlled simulation, not a real external attack.

## 1. Objective

- Collect Ubuntu SSH authentication events in Splunk.
- Identify repeated failed authentication attempts.
- Detect a successful login following repeated failures.
- Configure alerts and visualize authentication activity.
- Document findings, false-positive possibilities, and recommended response.

## 2. Scope and environment

| Component | Detail |
|---|---|
| Host | Windows 11 |
| Monitored VM | Ubuntu 24.04.5 LTS |
| SIEM | Splunk Enterprise 10.6.2.5 |
| Forwarder | Splunk Universal Forwarder 10.6.1.1 |
| Log file | `/var/log/auth.log` |
| Index | `linux` |
| Sourcetype | `linux_auth` |
| SSH target | `192.168.56.101:22` |
| Observed source | `192.168.56.1` |
| Splunk receiver | TCP 9997 |

**Scope limitation:** Only the private host-only lab network and the project's own test account were involved.

## 3. Methodology

1. Enabled the OpenSSH service on Ubuntu.
2. Confirmed Windows-to-Ubuntu SSH connectivity.
3. Created controlled failed and successful authentication activity.
4. Verified corresponding records in Ubuntu's authentication log.
5. Installed and configured Splunk Universal Forwarder.
6. Forwarded `/var/log/auth.log` to Splunk Enterprise.
7. Confirmed indexed events under `linux` / `linux_auth`.
8. Built SPL searches for successful logins, failed logins, threshold detection, time-bucket detection, and success-after-failure correlation.
9. Configured scheduled alerts and reviewed triggered-alert entries.
10. Built a four-panel dashboard.

## 4. Technical observations

### 4.1 Log collection

Splunk search results showed Ubuntu authentication events with:
- `host`: `ubuntu2`
- `source`: `/var/log/auth.log`
- `sourcetype`: `linux_auth`
- `index`: `linux`

This confirms that the forwarder-to-Splunk ingestion path was functioning during the captured tests.

### 4.2 Failed authentication

The failed-login search extracted:
- `username`: `splunktest`
- `source_ip`: `192.168.56.1`

The captured five-minute detection result showed three failed attempts in a five-minute bucket in an earlier test. A later controlled run showed four failures in a bucket. The precise results vary with the selected time range and test run.

### 4.3 Successful authentication

The successful-login search returned `Accepted password` events for the test account. These events were visible in the Splunk results and in the dashboard's successful-login time chart.

### 4.4 Successful login following failures

The correlation search returned a row for:
- Username: `splunktest`
- Source IP: `192.168.56.1`
- Target host: `ubuntu2`
- `failures_in_5m`: `2`

This demonstrates that the search correlated a successful authentication event with at least two preceding failures for the same username and source IP within its five-minute streaming window.

## 5. Detection and alert results

### Alert 1 — Repeated failed SSH login attempt

The alert `SSH - Repeated Failed Login Attempt` was saved and shown as enabled. The configured detection used a threshold of three failures within a fixed five-minute bucket. Triggered-alert records were visible in Splunk.

### Alert 2 — Successful login after repeated failures

The alert `SSH - Successful Login After Repeated Failures` was saved with High severity and an action to add it to Triggered Alerts. A matching correlation result and a triggered-alert entry were visible in the captured evidence.

**Validation boundary:** The screenshots establish that the alerts were configured and that triggered-alert records/results were visible. They do not establish a production-grade delivery path (for example, email or ticket integration), nor do they establish how the rules perform on a large benign baseline.

## 6. Findings

| ID | Finding | Evidence-based interpretation |
|---|---|---|
| F-01 | Repeated failed SSH authentication | Multiple failed password events for `splunktest` from `192.168.56.1` were indexed and detected. |
| F-02 | Successful login after failures | A successful login was correlated with two preceding failures in the five-minute streaming window. |
| F-03 | Lab source was the Windows host | `192.168.56.1` is the project's own Windows host-only address. The activity was deliberately generated. |

### Overall assessment

The observed sequence matches a suspicious authentication pattern that a SOC analyst should investigate in a real environment. In this lab, the activity was authorized and controlled. There is no evidence here of an external attacker or compromise.

## 7. False-positive analysis

Potential benign causes include:
- User mistyping a password before succeeding.
- An outdated password stored in a client or automation.
- An administrator testing remote access.
- A scheduled process using stale credentials.

The correlation rule should therefore be treated as a triage signal. In a real SOC, analysts should check whether the source is expected, whether the user recognizes the activity, and whether the successful session performed unusual actions.

## 8. Recommended response

For a real, unauthorized occurrence:
1. Confirm the source IP, account, target host, and event timeline.
2. Contact the account owner or system administrator.
3. Review the successful session and surrounding endpoint/network logs.
4. If unauthorized access is suspected, contain the account/session under the organization's incident-response process.
5. Reset or disable credentials when justified by the evidence.
6. Restrict SSH access to approved management networks and prefer key-based authentication; use MFA where supported.
7. Preserve relevant logs and document the response.

## 9. Limitations

- The project monitors SSH authentication logs only.
- Splunk is a SIEM/search platform here, not a vulnerability scanner.
- The source IP is a private lab address belonging to the Windows host.
- The five-minute bucket detection uses fixed clock buckets, which can split events at boundaries.
- The threshold values were selected for a small controlled lab, not tuned against production baselines.
- The lab does not include endpoint process telemetry, Windows Security logs, threat intelligence, or multi-host correlation.

## 10. Conclusion

The lab demonstrates an end-to-end workflow from Linux authentication log collection to SPL detection, alert configuration, event correlation, and dashboard visualization. It provides reproducible evidence of how repeated SSH failures and a subsequent successful login can be surfaced for investigation. The results are intentionally limited to the controlled lab and should not be represented as a real intrusion.
