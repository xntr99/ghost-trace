# Detection Rules

Made by Austin BC

These rules are written as Kibana custom query rule starting points. Field availability can vary by Elastic integration version and policy settings, so validate each query against your own indexed events before treating it as final.

## Rule 1: Nmap Scan Detection

Severity: high

Purpose: detect reconnaissance and port-scanning activity from an enrolled Linux endpoint.

```kql
process.name : "nmap" or process.args : "nmap" or process.args : ("-sS" or "-sT" or "-p-")
```

Optional query if your deployment maps scan behavior into a custom action:

```kql
event.action : "nmap_scan"
```

Recommended investigation fields:

- `host.name`
- `user.name`
- `process.name`
- `process.args`
- `process.command_line`
- `process.parent.name`

Triage notes:

- Confirm the scanned target is in scope.
- Review scan flags to determine whether the command is a basic scan, SYN scan, TCP connect scan, or full-port scan.
- Check whether the same host also executed web enumeration or credential attack tools.

## Rule 2: Gobuster and Hydra Detection

Severity: critical

Purpose: detect web content enumeration and credential attack tooling.

```kql
process.name : ("gobuster" or "hydra") or process.args : ("gobuster" or "hydra")
```

Recommended investigation fields:

- `process.name`
- `process.command_line`
- `destination.ip`
- `destination.port`
- `url.domain`
- `user.name`

Triage notes:

- Treat this as higher priority than normal scan activity.
- Check whether the command targets an internal host, router, web server, or SSH service.
- Look for repeated failures, unusual destination ports, or follow-on commands.

## Rule 3: Basic Linux Command Collection Validation

Severity: low

Purpose: confirm the endpoint is forwarding basic process telemetry and diversify dashboard output.

```kql
process.name : ("ls" or "mkdir" or "ping") or process.args : ("ls" or "mkdir" or "ping")
```

Triage notes:

- This is a lab validation rule, not a production-ready detection by itself.
- Use it to confirm that command execution events are indexed.
- Disable it after validation if alert volume is distracting.

## Rule 4: Privileged Command Review

Severity: medium

Purpose: surface privileged command execution for review.

```kql
process.name : "sudo" or process.args : "sudo"
```

Triage notes:

- Review the parent process and command line.
- Compare activity against the expected administrator workflow.
- Pivot to authentication events if the command follows failed login attempts.

## Rule 5: Authentication Failure Spike

Severity: medium

Purpose: detect repeated failed authentication events when the relevant log source is available.

```kql
event.category : "authentication" and event.outcome : "failure"
```

Triage notes:

- Group by `host.name`, `user.name`, and source address.
- Investigate repeated failures followed by success.
- Combine with process telemetry if brute-force tools are present.

## Severity Guidance

| Severity | Lab Use |
| --- | --- |
| Low | Expected validation activity or noisy baseline commands. |
| Medium | Privileged commands, failed authentication, or suspicious admin behavior. |
| High | Reconnaissance and scan behavior. |
| Critical | Offensive tooling tied to brute forcing or web enumeration. |

## Tuning Ideas

- Add host allowlists for known lab scanners.
- Require multiple suspicious commands within a short window before alerting.
- Split Nmap rules by scan type if you want different severity levels.
- Add exclusions for package managers or expected administrative automation.
- Map rules to MITRE ATT&CK techniques for portfolio polish.
