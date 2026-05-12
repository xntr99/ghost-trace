# GhostTrace

> A comprehensive SIEM and endpoint detection engineering project - catch what was not supposed to be seen.

GhostTrace is a hands-on detection engineering project that builds a full endpoint telemetry pipeline using Elastic Cloud, Elastic Defend, and Fleet, with a Kali Linux VM as the test endpoint. The lab walks through agent enrollment, adversary-style activity generation, log hunting, building a SIEM dashboard from scratch, and writing custom detection rules.

The goal is to simulate the complete workflow a SOC analyst or detection engineer would practice in a controlled environment: generate activity, collect telemetry, hunt the evidence, visualize the pattern through a custom dashboard, and convert repeatable behavior into alerts.

Recommended repository name: `ghost-trace`

---

## Objectives

- Deploy an Elastic Cloud environment and access Kibana
- Enroll a Kali Linux VM into Elastic Fleet with Elastic Defend
- Generate endpoint activity with Nmap, gobuster, hydra, and baseline Linux commands
- Query telemetry in Kibana Logs and Security
- Build dashboard visualizations for endpoint event volume
- Write custom detection rules with severity mapping
- Validate alerts in Security > Alerts

---

## Architecture

```text
Kali Linux VM
  `-- Elastic Agent (Fleet-managed, Elastic Defend policy)
        `-- Elastic Cloud Deployment
              |-- Kibana Logs       -> telemetry search and hunting
              |-- Security Alerts   -> rule-triggered detections
              `-- Dashboards        -> event volume and severity views
```

---

## Tooling

| Component | Role |
|---|---|
| Elastic Cloud | Hosts the Elastic deployment and Kibana interface |
| Elastic Defend | Collects endpoint telemetry and security events |
| Fleet | Manages agent enrollment and policy assignment |
| Kali Linux | Lab endpoint for command-line and scan activity generation |
| Nmap | Port scan and service discovery telemetry |
| gobuster / hydra | Higher-risk offensive tooling for alert testing |
| Kibana Dashboards | Event count and severity distribution visualization |

---

## Repository Layout

```text
.
|-- README.md
|-- assets/
|   `-- screenshots/
|-- docs/
|   |-- detection-rules.md
|   |-- lab-runbook.md
|   `-- troubleshooting.md
`-- .gitignore
```

---

## Quick Start

**1. Spin up the environment**

- Create an Elastic Cloud deployment
- Open Kibana > Integrations > install Elastic Defend
- Create a Fleet policy for the lab endpoint
- Copy the Linux enrollment command from Fleet and run it on the Kali VM

**2. Confirm agent health**

```bash
sudo systemctl status elastic-agent.service
```

**3. Generate test activity**

```bash
# Reconnaissance
sudo nmap 127.0.0.1
sudo nmap -sS <target-ip>
sudo nmap -sT <target-ip>
sudo nmap -p- <target-ip>

# Web enumeration
gobuster dir -u http://<target-ip> -w /usr/share/wordlists/dirb/common.txt

# Credential attack simulation
hydra -l test -p test ssh://<target-ip>

# Baseline process noise
ls -l
mkdir ghosttrace-test
ping -c 4 <target-ip>
```

> Only scan systems you own or are explicitly authorized to test.

---

## Hunting Queries

Run these KQL queries in Kibana to confirm telemetry is arriving.

```kql
# Nmap activity
process.name : "nmap" or process.args : "nmap"

# Offensive tooling
process.name : ("gobuster" or "hydra") or process.args : ("gobuster" or "hydra")

# Baseline commands
process.name : ("ls" or "mkdir" or "ping") or process.args : ("ls" or "mkdir" or "ping")

# Privileged execution
process.name : "sudo" or process.args : "sudo"

# Normalized scan events, if applicable
event.action : "nmap_scan"
```

---

## Detection Rules

| Rule | Query Focus | Severity | Purpose |
|---|---|---|---|
| Nmap Scan Detection | Nmap process and scan flags | High | Detect reconnaissance and port enumeration |
| Offensive Tooling Alert | gobuster and hydra process activity | Critical | Detect higher-risk offensive tooling |
| Baseline Command Monitor | ls, mkdir, ping | Low | Verify endpoint telemetry collection |
| Sudo Usage Review | sudo process and argument activity | Medium | Surface privileged command execution |

Full rule logic: [docs/detection-rules.md](docs/detection-rules.md)

---

## Dashboard

Built in Kibana > Analytics > Dashboards using Lens visualizations:

- **Area chart** - event count over time (`@timestamp`)
- **Bar chart** - process volume by command family
- **Severity distribution** - low / medium / high / critical alert spread
- **Data table** - host, user, process, command line, event action

The dashboard answers three questions at a glance:

1. Which endpoint generated activity?
2. Which command family caused the spike?
3. Which alerts need triage first?

---

## Analyst Workflow

```text
1. Generate controlled activity from Kali
2. Confirm Elastic Agent health in Fleet
3. Search Logs for process telemetry
4. Pivot into event details and inspect process.name, process.args, host.name, user.name, @timestamp
5. Build dashboard to compare event families
6. Convert repeatable patterns into custom query rules
7. Validate alerts in Security > Alerts
8. Tune severities and suppress noisy baseline commands
```

---

## Evidence Gallery

All screenshots extracted from the original lab are preserved here as project evidence.

| Elastic Setup | Agent Enrollment |
| --- | --- |
| ![Elastic Cloud signup](assets/screenshots/01-elastic-cloud-signup.png) | ![Elastic Cloud deployment console](assets/screenshots/02-elastic-cloud-deployment-console.png) |
| ![Kibana integrations navigation](assets/screenshots/03-kibana-integrations-navigation.png) | ![Elastic Defend integration search](assets/screenshots/04-elastic-defend-integration-search.png) |
| ![Elastic Defend policy configuration](assets/screenshots/05-elastic-defend-policy-configuration.png) | ![Elastic Defend add integration](assets/screenshots/06-elastic-defend-add-integration.png) |
| ![Fleet policy add host](assets/screenshots/07-fleet-policy-add-host.png) | ![Elastic Agent install command](assets/screenshots/08-elastic-agent-install-command.png) |
| ![Agent install terminal output](assets/screenshots/09-agent-install-terminal-output.jpeg) | ![Elastic Agent service status](assets/screenshots/10-elastic-agent-service-status.png) |

| Activity Generation | Log Investigation |
| --- | --- |
| ![Nmap localhost scan output](assets/screenshots/11-nmap-localhost-scan-output.png) | ![Nmap host scan output](assets/screenshots/12-nmap-host-scan-output.jpeg) |
| ![Nmap service version scan output](assets/screenshots/13-nmap-service-version-scan-output.png) | ![Nmap additional scan output](assets/screenshots/14-nmap-additional-scan-output.png) |
| ![Elastic logs navigation](assets/screenshots/15-elastic-logs-navigation.png) | ![Log stream filter nmap](assets/screenshots/16-log-stream-filter-nmap.png) |
| ![Log event table actions](assets/screenshots/17-log-event-table-actions.png) | ![Process args log field](assets/screenshots/18-process-args-log-field.png) |
| ![Log event details expanded](assets/screenshots/19-log-event-details-expanded.png) | ![Dashboard navigation](assets/screenshots/20-dashboard-navigation.png) |

| Dashboards | Alert Rules |
| --- | --- |
| ![Dashboard visualization type area](assets/screenshots/21-dashboard-visualization-type-area.png) | ![Dashboard Lens empty editor](assets/screenshots/22-dashboard-lens-empty-editor.jpeg) |
| ![Lens horizontal axis timestamp](assets/screenshots/23-lens-horizontal-axis-timestamp.png) | ![Lens vertical axis count](assets/screenshots/24-lens-vertical-axis-count.png) |
| ![Dashboard event count view](assets/screenshots/25-dashboard-event-count-view.jpeg) | ![Dashboard bar and area graphs](assets/screenshots/26-dashboard-bar-and-area-graphs.png) |
| ![Security alerts navigation](assets/screenshots/27-security-alerts-navigation.png) | ![Alerts manage rules button](assets/screenshots/28-alerts-manage-rules-button.png) |
| ![Create custom query rule](assets/screenshots/29-create-custom-query-rule.png) | ![Rule action enable button](assets/screenshots/30-rule-action-enable-button.png) |

| Rule Validation | Alert Output |
| --- | --- |
| ![Rule nmap scan detection](assets/screenshots/31-rule-nmap-scan-detection.png) | ![Rule gobuster hydra detection](assets/screenshots/32-rule-gobuster-hydra-detection.png) |
| ![Rule basic Linux command detection](assets/screenshots/33-rule-basic-linux-command-detection.png) | ![Terminal generated commands](assets/screenshots/34-terminal-generated-commands.jpeg) |
| ![Nmap SYN scan output](assets/screenshots/35-nmap-syn-scan-output.png) | ![Nmap full port scan output](assets/screenshots/36-nmap-full-port-scan-output.png) |
| ![Alerts severity distribution](assets/screenshots/37-alerts-severity-distribution.png) |  |

---

## Suggested Enhancements

- [ ] Add Windows endpoint telemetry with Sysmon and Elastic Agent
- [ ] Add Linux authentication failure rules for SSH and sudo misuse
- [ ] Map all rules to MITRE ATT&CK: Discovery, Credential Access, Execution
- [ ] Add response actions: Slack, email, or webhook notifications
- [ ] Export detection rules as saved objects or NDJSON
- [ ] Build a triage worksheet template for each alert type

---

## Outcome

GhostTrace demonstrates a complete detection engineering loop: endpoint enrollment, telemetry generation, SIEM ingestion, log hunting, visualization, and alert engineering. Small enough to run as a personal lab. Structured like a production SOC workflow.

---

*Built by Austin BC*
