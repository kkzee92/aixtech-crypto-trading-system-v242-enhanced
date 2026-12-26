# Spot Asset Class Strategies (Enhanced v242)

**Focus**: Capital preservation with moderate multi-horizon multi-factor trend and mean-reversion exposure, regime-aware. Incorporates StochRSI, VWAP proxy, CMF proxy, and OBV proxy for better confluence, flow, and volume confirmation. Adaptive thresholds based on regime.

## Primary Approaches
1. **Multi-Horizon Multi-Factor Trend Following**
   - EMA crossovers across short (12/26), mid (26/50) and longer (50/100) horizons with alignment scoring.
   - MACD histogram + StochRSI confirmation, Bollinger position, ADX-proxy strength, VWAP alignment, CMF positive flow, OBV positive volume.
   - Volume confirmation and ATR-based volatility filter.
   - Regime detection: only full size in confirmed trending regimes with horizon + indicator + flow + OBV alignment and above-VWAP.
   - Size scaled by volatility, confidence, confluence, and horizon score. Adaptive RSI thresholds.

2. **Mean Reversion**
   - RSI extremes (adaptive <30/35 / >65/70) + StochRSI extremes + Bollinger band touch only in ranging regimes (low EMA spread, low ADX).
   - Smaller size than trend trades; multi-factor confirmation and low volatility preference.

3. **DCA / Accumulation**
   - Time- or volatility-based regular buys for long-term holdings.
   - Hard max allocation per asset; pause on high anomaly.

## Risk Controls
- Max position: 2.2% of equity per asset (stricter on high vol/anomaly).
- Daily loss limit triggers kill switch.
- Volume, liquidity, flow, OBV, and regime filters.
- Multi-horizon + multi-factor confluence required for larger sizes.
- Anomaly score gating (reject >0.55, reduce >0.32).

## Notes
Simplest entry point. Start here for paper trading. Strategies are educational proxies only.
