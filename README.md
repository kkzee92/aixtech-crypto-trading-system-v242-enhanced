# Automated Cryptocurrency Trading Information System (Enhanced v242)

**Educational & Architectural Framework** — Not financial advice. Use at your own risk. No live trading execution. Paper/simulation only.

This enhanced repository (building on v241 and inspired by zeekiankok92 agent-harness patterns) provides a modular, secure architecture for automated cryptocurrency trading information systems. Focus areas:

- Multi-source data ingestion with validation, multi-horizon analysis, and adaptive indicators (EMA, RSI, StochRSI, MACD, Bollinger, ADX-proxy, VWAP proxy, CMF proxy, OBV proxy)
- Asset-class specific adaptive strategies (Spot, Perpetual Futures, Options, DeFi/Yield, Stablecoins) with improved regime detection, multi-horizon confluence scoring, volume-flow filters, adaptive thresholds, and asset-class tuned rules
- Mandatory RiskGate with multi-level kill switches, tighter position limits, anomaly-aware gating, HMAC audit, and expanded disclosure trails
- Cybersecurity & data security architecture (zero-trust, auditability, advanced anomaly detection, encryption stubs, AI-agent harness inspired disclosure trails, safety gates, and PDPA-like guards)
- Inspired by AI coding-agent harness patterns (CI gates, disclosure trails, safety invariants) for safe, auditable decision flows

## Architecture Overview

```
┌───────────┐    ┌───────────┐    ┌───────────┐
│   Data Layer    │──▶│  Signal Layer  │──▶│   Risk Gate     │
│ (Multi-source, │    │ (Asset-class │    │ (Limits,      │
│ validated,    │    │ specific,   │    │ Sizing, Kill   │
│ multi-horizon)|│    │ regime-aware,│    │ Switch, Anom)  │
│               │    │ anomaly-aware) │    │               │
└───────────┘    └───────────┘    └───────────┘
                                                     │
                                                     ▼
                                            ┌───────────┐
                                            │  Execution    │
                                            │ (Paper /     │
                                            │  Simulated)  │
                                            └───────────┘
```

### Core Principles
1. Separation of concerns: Signals never execute.
2. RiskGate is mandatory and deterministic.
3. Least privilege for any API keys (trade-only, no withdrawal).
4. Full auditability with HMAC-signed logs and expanded disclosure trails.
5. Multiple independent kill switches.
6. Zero-trust for feeds, secrets, and strategy outputs.
7. Anomaly detection on data, signals, and system behavior.
8. Agent-harness style safety gates and transparency (inspired by zeekiankok92).

## Asset Class Strategies (Enhanced v242)

Detailed adaptive outlines in `docs/strategies/`:
- **Spot**: Multi-horizon trend following + mean reversion + DCA with volume/volatility/regime filters, MACD/StochRSI/BB/VWAP/CMF/OBV confluence, adaptive thresholds, and improved alignment scoring.
- **Perpetual Futures**: Funding-rate aware momentum (stub), basis trading, strict leverage caps, volatility regime adaptation, stronger ADX-proxy, flow, and OBV confirmation.
- **Options**: Volatility regime detection, directional with Greeks awareness (educational), tighter size.
- **DeFi / Yield**: LP monitoring, impermanent loss alerts, audited-protocol filters, liquidity checks, low-vol preference.
- **Stablecoins**: Depeg detection, yield arb with capital preservation priority.

## Security & Data Architecture

Expanded in `docs/security-architecture.md`:
- Comprehensive threat model
- Zero-trust secrets & network
- Data validation & multi-source consensus
- Advanced anomaly detection module (incl. VWAP/CMF/OBV deviation proxies)
- Monitoring, incident response, and compliance notes
- AI-agent harness inspired elements (disclosure trail, safety guards, CI-like gates)
- Encryption stubs for local sensitive data

## Getting Started

```bash
git clone https://github.com/kkzee92/aixtech-crypto-trading-system-v242-enhanced.git
cd aixtech-crypto-trading-system-v242-enhanced
python -m venv venv
source venv/bin/activate  # or venv\\Scripts\\activate on Windows
pip install -r requirements.txt
PYTHONPATH=src python -m main
```

**Disclaimer**: Educational project only. Crypto trading involves substantial risk of loss. This system contains no live order execution. Always DYOR and consult professionals.

## License
MIT
