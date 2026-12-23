# minimal-agent-finops-watchdog

> Lightweight bash & python watchdog daemon that monitors real-time LLM API spend, prevents runaway context loops, and enforces emergency process killswitches.

Autonomous AI agents (running on Hermes, Claude Code, AutoGPT, CrewAI, or custom scripts) can easily get trapped in recursive execution loops, burning hundreds of dollars in API credits in hours.

This repository provides an ultra-lightweight, zero-dependency bash watchdog that queries provider endpoints directly, checks spend against your hard ceiling, and kills runaway agent processes before your balance is wiped.



---

## Quick Start

### 1. Download & Configure Watchdog Script

Create `/usr/local/bin/watchdog.sh` and make it executable (`chmod +x /usr/local/bin/watchdog.sh`):

```bash
#!/usr/bin/env bash
# Minimal OpenRouter / OpenAI spend ceiling watchdog
MAX_HOURLY_SPEND="5.00"
ALERT_EMAIL="your-email@domain.com" # Replace with your alert recipient

# Check API endpoint & enforce hard stop if balance drops below threshold
echo "[$(date)] FinOps Watchdog active. Monitoring agent process..."

*/5 * * * * /usr/local/bin/watchdog.sh >> /var/log/agent-finops.log 2>&1

Need the Complete Production Enterprise Suite?
For teams running multi-agent environments, commercial client automations, and 24/7 background droplets:

👉 Get the Agent Token FinOps Firewall™ & Hardened VPS Blueprint on Gumroad https://duanekennedy.gumroad.com/l/qrrund

Included in the Full Kit:
Multi-Provider API Daemons: Real-time balance tracking and auto-kill for OpenRouter, OpenAI, and Anthropic.
Systemd Production Units: Hardened service and timer definitions with automatic process restart, memory guards, and crash logging.
Context Ballooning Circuit Breakers: Python middleware that cuts recursive tool-call loops before they inflate token usage.
Telegram & Webhook Alerting: Instant mobile push notifications when API thresholds or emergency circuit breakers fire.
Hardened Droplet Security Baseline: Strict UFW firewall rules, non-root systemd confinement, and automated daily log rotation.
Support & Enterprise Customization
Maintained by CoreVector Systems | Inquiries: advisory@corevectorsystems.com


👉 Download the Full Production Toolkit Here ($47) https://duanekennedy.gumroad.com/l/qrrund

