##  ⚠️ Development of this project is on-going

# BookieArbitrage ⚖️

**Detecting real-world market inefficiencies using prediction-market APIs**

This project explores short-term arbitrage opportunities across decentralized prediction markets such as **Polymarket**, combining data engineering, probability modeling, and trade-simulation logic.  

It pulls live market data, evaluates mispricings between “yes” and “no” contract pairs, and tests arbitrage feasibility under transaction-cost and liquidity constraints.

---

## 🎯 Objective

To identify and quantify *statistical arbitrage* opportunities in prediction markets — specifically where the sum of opposing contract odds deviates from fair probability.

For example, if:
\[
P(\text{Yes}) + P(\text{No}) < 1
\]
then a theoretical risk-free profit exists (ignoring fees and slippage).

---

## 🧠 Core Concept

In efficient markets:
\[
P(\text{Yes}) + P(\text{No}) = 1
\]
But due to illiquidity, information delay, or asymmetric order books, this equality often fails.

BookieArbitrage:
1. Fetches and stores live market data from Polymarket’s public API.  
2. Cleans and normalizes market prices.  
3. Flags potential arbitrage candidates where total implied probability ≠ 1.  
4. Logs results and visualizes deviations through time.

---

## 🔗 Data Source

| API | Description | Endpoint |
|-----|--------------|-----------|
| **Polymarket CLOB API** | Real-time markets (events, outcomes, prices, liquidity) | [https://clob.polymarket.com/markets](https://clob.polymarket.com/markets) |

The `get_polymarket_data()` function in `polymarket_api.py` hits this endpoint and saves timestamped JSON snapshots under `data/raw/`.

---




