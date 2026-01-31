# OpenClaw Docker Setup

Geïsoleerde OpenClaw installatie via Docker.

> **Let op**: OpenClaw kan terminal commands uitvoeren en heeft toegang tot je bestanden.
> Draai dit ALLEEN in een geïsoleerde omgeving (Docker/VM).

## Quick Start

```bash
# 1. Maak .env aan
cp .env.example .env

# 2. Genereer gateway token
echo "OPENCLAW_GATEWAY_TOKEN=$(openssl rand -hex 32)" >> .env

# 3. Maak data directories
mkdir -p data/workspace

# 4. Onboarding (interactief)
docker compose run --rm openclaw-cli onboard

# 5. Start gateway
docker compose up -d openclaw-gateway

# 6. Open dashboard
open http://localhost:18789
```

## Stoppen

```bash
docker compose down
```

## Data wissen (volledige reset)

```bash
docker compose down
rm -rf data/
```

## Poorten

| Poort | Functie |
|-------|---------|
| 18789 | Dashboard + API |
| 18790 | Bridge (integraties) |

## Links

- [OpenClaw Docs](https://docs.openclaw.ai/)
- [GitHub](https://github.com/openclaw/openclaw)
- [Docker Install Guide](https://docs.openclaw.ai/install/docker)
