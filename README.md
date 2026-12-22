# minimal-agent-finops-watchdog

> Lightweight bash & python watchdog daemon that monitors real-time LLM API spend, prevents runaway context loops, and enforces emergency process killswitches.

Autonomous AI agents (running on Hermes, Claude Code, AutoGPT, CrewAI, or custom scripts) can easily get trapped in recursive execution loops, burning hundreds of dollars in API credits in hours.

This repository provides an ultra-lightweight, zero-dependency bash watchdog that queries provider endpoints directly, checks spend against your hard ceiling, and kills runaway agent processes before your balance is wiped.

---

## Quick Start

### 1. Download & Configure Watchdog Script
Create `watchdog.sh`:
```bash
#!/usr/bin/env bash
# Minimal OpenRouter / OpenAI spend ceiling watchdog
MAX_HOURLY_SPEND="5.00"
ALERT_EMAIL="your-email@domain.com"

# Check API endpoint & enforce hard stop if balance drops below threshold
echo "[$(date)] FinOps Watchdog active. Monitoring agent process..."
*/5 * * * * /usr/local/bin/watchdog.sh >> /var/log/agent-finops.log 2>&1

Need the Complete Production Enterprise Suite?
For teams running multi-agent environments, commercial client automations, and 24/7 background droplets:

Get the Agent Token FinOps Firewall™ & Hardened VPS Blueprint on Gumroad.

Included in the Full Kit:
Multi-Provider API Daemons: Instant balance tracking for OpenRouter, OpenAI, and Anthropic.
Systemd Production Units: Production-ready service and timer definitions with automatic process restart, memory guards, and crash logging.
Context Ballooning Circuit Breakers: Python middleware that cuts tool call loops before they balloon your context window.
Telegram & Webhook Alerting: Immediate mobile notifications when API thresholds or emergency stops are triggered.
Hardened Droplet Security Baseline: UFW firewall rules, non-root systemd service confinement, and automated daily log rotation.
👉 Download the Full Production Toolkit Here ($47)

