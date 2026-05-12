# Troubleshooting

Made by Austin BC

## Elastic Agent Does Not Enroll

Check network access from Kali:

```bash
ping -c 4 elastic.co
```

Check that the enrollment command was pasted completely. In many Linux terminals, `Ctrl+Shift+V` preserves the copied command correctly.

## Agent Service Is Not Running

Use systemd to inspect the service:

```bash
sudo systemctl status elastic-agent.service
sudo journalctl -u elastic-agent.service --no-pager
```

If the service is stopped, restart it:

```bash
sudo systemctl restart elastic-agent.service
```

## Logs Are Delayed

Elastic ingestion can take a few minutes after first enrollment. Confirm:

- The host appears in Fleet.
- The assigned policy includes Elastic Defend.
- The endpoint has internet access.
- Kibana time range is wide enough to include recent events.

## Queries Return No Results

Start broad, then narrow:

```kql
host.name : *
```

```kql
process.name : *
```

```kql
process.args : *
```

After confirming process events exist, search for specific commands:

```kql
process.name : "nmap" or process.command_line : "*nmap*"
```

## Nmap Is Not Installed

Kali normally includes Nmap. If needed:

```bash
sudo apt update
sudo apt install nmap
```

## Dashboard Looks Empty

Check these common issues:

- The dashboard time range is too narrow.
- The visualization uses a field that is not present in the index.
- The rule has generated alerts, but the dashboard is querying raw logs instead of alert documents.
- The endpoint has not sent new activity since enrollment.

## Alert Rule Does Not Trigger

Test the query in Discover or Logs first. If it returns events, confirm:

- The rule index pattern includes the relevant data stream.
- The rule interval and look-back window are wide enough.
- The rule is enabled.
- The severity and action settings were saved.

## Lab Safety

Keep scan targets limited to lab assets, your own devices, or systems where you have explicit permission. This project is designed for detection engineering practice, not unauthorized testing.
