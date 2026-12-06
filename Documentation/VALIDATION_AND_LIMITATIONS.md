# Validation, assumptions, and limitations

## Evidence-backed status

- [x] Ubuntu SSH service configured.
- [x] Windows-to-Ubuntu SSH connectivity demonstrated.
- [x] Controlled failed and successful SSH authentication events generated.
- [x] Ubuntu authentication events forwarded to Splunk.
- [x] Events visible under index `linux` and sourcetype `linux_auth`.
- [x] Threshold-based failed-login SPL returned results.
- [x] Five-minute fixed-bucket SPL returned results.
- [x] Successful-login SPL returned results.
- [x] Success-after-failures correlation returned a matching row.
- [x] Repeated-failure alert saved, enabled, and triggered-alert entries visible.
- [x] Success-after-failures alert saved and a triggered-alert entry visible.
- [x] Four-panel dashboard built and saved.

## Not claimed

- No external attacker was involved.
- No account compromise was demonstrated.
- No vulnerability scan or penetration test was performed.
- No production-scale false-positive rate was measured.
- No email/ticket notification integration was demonstrated.

## Important technical notes

- The fixed-bucket search (`bin _time span=5m`) is not a rolling window.
- The success-after-failures search uses `streamstats time_window=5m`.
- Thresholds of two or three are lab choices, not universal security standards.
- The observed source `192.168.56.1` is the Windows host-only adapter.
