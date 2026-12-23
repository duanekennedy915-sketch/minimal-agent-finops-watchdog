# minimal-agent-finops-watchdog
> Lightweight bash & python watchdog daemon that monitors real-time LLM API spend, prevents runaway context loops, and enforces emergency process killswitches.

Autonomous AI agents (running on Hermes, Claude Code, AutoGPT, CrewAI, or custom scripts) can easily get trapped in recursive execution loops, burning hundreds of dollars in API credits in hours.

This repository provides an ultra-lightweight, zero-dependency bash watchdog that queries provider endpoints directly, checks spend against your hard ceiling, and kills runaway agent processes before your balance is wiped.

---

## Quick Start

### 1. Download & Configure Watchdog Script

Create a file named `watchdog.sh`:

```bash
#!/usr/bin/env bash
# Minimal OpenRouter / OpenAI spend ceiling watchdog
MAX_HOURLY_SPEND="5.00"
ALERT_EMAIL="your-email@domain.com" # Replace with your alert recipient

# Check API endpoint & enforce hard stop if balance drops below threshold
echo "[$(date)] FinOps Watchdog active. Monitoring agent process..."
