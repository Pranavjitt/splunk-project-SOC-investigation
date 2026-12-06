# Detection logic and rationale

## Detection A — Threshold-based failures

**Question:** Which username/source-IP pairs generated at least three failed SSH password events in the selected time range?

**Logic:** Extract the username and source IP from `Failed password` messages, aggregate with `stats count`, then filter for counts of three or more.

**Use:** Broad triage across the chosen search period.

**Caveat:** This search does not require the failures to occur close together. The selected time range determines the aggregation period.

## Detection B — Five-minute fixed buckets

**Question:** Which username/source-IP pairs generated at least three failures in the same five-minute bucket?

**Logic:** Extract fields, align `_time` to five-minute buckets with `bin`, aggregate, and filter.

**Caveat:** These are fixed clock-aligned buckets, not rolling windows. An activity burst straddling a bucket boundary may be split.

## Detection C — Success after failures

**Question:** Was there a successful SSH login for a username/source-IP pair after at least two failed attempts in the preceding five-minute streaming window?

**Logic:** Search both failed and accepted password events; extract both event formats; normalize username and source IP; classify each event; sort chronologically; use `streamstats time_window=5m` to count preceding failures; return successful events meeting the threshold.

**Caveats:**
- The search relies on event ordering and the availability/accuracy of `_time`.
- It correlates by username and source IP, which is appropriate for this lab but may not cover NAT, proxies, or shared jump hosts well.
- A legitimate user mistyping a password before succeeding can match the rule.
- The threshold of two was chosen for this controlled lab because the SSH service disconnected the test client after a small number of authentication failures. It is not a universal production threshold.

## Severity and confidence

Repeated failures are a suspicious authentication pattern. A successful login after failures increases the priority of investigation, but neither pattern proves malicious intent or compromise. Validate the account, source, timestamps, and surrounding activity before declaring an incident.
