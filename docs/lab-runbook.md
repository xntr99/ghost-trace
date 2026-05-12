# Lab Runbook

Made by Austin BC

This runbook turns GhostTrace into a repeatable workflow.

## 1. Build the Elastic Environment

1. Create an Elastic Cloud account.
2. Create a default Elastic deployment.
3. Open Kibana from the Elastic Cloud console.
4. Confirm the deployment is healthy before enrolling the endpoint.

## 2. Prepare the Kali Endpoint

1. Install Kali Linux in VMware or VirtualBox.
2. Use NAT for simple internet access, or bridged mode if scanning a separate host on the same network.
3. Confirm network connectivity:

```bash
ip addr
ping -c 4 elastic.co
```

4. Confirm Nmap is available:

```bash
nmap --version
```

## 3. Install Elastic Defend

1. In Kibana, open Integrations.
2. Search for Elastic Defend.
3. Add the integration to a new or existing Fleet policy.
4. Use clear names for policies and agents, such as `kali-endpoint-policy` and `kali-agent`.
5. Copy the Linux installation command.
6. Paste the command into Kali. Use `Ctrl+Shift+V` when pasting into the terminal.
7. Confirm agent health:

```bash
sudo systemctl status elastic-agent.service
```

## 4. Generate Security Events

Run a controlled sequence of commands from Kali.

```bash
sudo nmap 127.0.0.1
sudo nmap -sS <target-ip>
sudo nmap -sT <target-ip>
sudo nmap -p- <target-ip>
```

Optional higher-risk tool telemetry:

```bash
gobuster dir -u http://<target-ip> -w /usr/share/wordlists/dirb/common.txt
hydra -l test -p test ssh://<target-ip>
```

Baseline process telemetry:

```bash
ls -l
mkdir ghosttrace-test
ping -c 4 <target-ip>
```

Only run scans against systems you own or are authorized to test.

## 5. Query Logs

Open Observability > Logs and search for:

```kql
process.name : "nmap" or process.args : "nmap"
```

Then expand individual events and inspect:

- `host.name`
- `user.name`
- `process.name`
- `process.args`
- `process.command_line`
- `event.category`
- `event.action`

## 6. Build the Dashboard

Create a dashboard with:

- Event count over time.
- Process name breakdown.
- Alert severity distribution.
- Recent command lines table.

Recommended fields:

- Horizontal axis: `@timestamp`
- Vertical axis: count
- Break down by: `process.name` or `kibana.alert.severity`

## 7. Create Detection Rules

Create custom query rules for:

- Nmap activity.
- gobuster and hydra activity.
- Basic Linux command collection validation.
- Privileged command review.

Keep the basic-command rule low severity. It is useful for lab validation, but would be noisy in a production environment.

## 8. Validate Alerts

1. Run the commands again.
2. Open Security > Alerts.
3. Confirm that alerts appear with the expected severity.
4. Expand each alert and verify host, process, and command-line fields.
5. Tune the queries if the alerts are too noisy or too narrow.
