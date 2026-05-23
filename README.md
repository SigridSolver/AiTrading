# Hybrid Ai Trader 🤖📈

![Build Status](https://img.shields.io/badge/build-passing-brightgreen)
![Python Version](https://img.shields.io/badge/python-3.13-blue)
![MQL5](https://img.shields.io/badge/MQL5-Integration-orange)

Welcome to the **Hybrid Ai Trader** framework. This is a high-performance, institutional-grade algorithmic trading infrastructure designed to bridge complex Machine Learning environments (Python) with retail and institutional liquidity providers via MetaTrader 5.

> **Note:** This repository contains the public architectural framework and documentation. The specific deep learning weights, generative hyper-parameters, and exact trading strategies (The "Alpha") are kept strictly in private repositories. 

## 🧠 Core Philosophy: Biomimetic Risk & Meta-Learning

Unlike traditional algorithmic bots that rely on static rules, this architecture is designed to emulate **elite human trader behavior**:

1.  **Biomimetic Risk Regulation:** The AI monitors its own psychological state. If it hits a losing streak, it automatically halves its position size and demands higher statistical confirmation (Defense Mode). If it enters a winning streak, it scales its risk up to capitalize on the momentum (Attack Mode).
2.  **Live Environment Analyst:** The AI continuously audits the broker. If it detects hidden spreads, slippage, or toxic conditions during specific UTC hours or specific symbols, it autonomously hard-blocks trading in those conditions. It defends the capital from malicious liquidity environments.
3.  **Meta-Learning & Strategy Evolution:** The system doesn't rely on one strategy. It dynamically evolves, backtests, and selects the most optimal mathematical models for the current market regime.

## 🏗️ Architecture

The system operates on a dual-engine architecture connected via a native **TCP/IP ZeroMQ Gateway** (sub-millisecond latency):

### 1. Python Brain (The Quant Engine)
*   **Data Ingestion:** Real-time Tick and M5/H1/H4 data aggregation.
*   **Feature Engineering:** Dynamic creation of technical, quantum, and sentiment features.
*   **Decision Engine:** Neural networks and Meta-Learning models processing inputs to generate a probabilistic `min_score`.
*   **Risk Guard:** Institutional-level drawdown protection, Prop Firm compliance, and Smart Partial Profit taking.

### 2. MetaTrader 5 Execution (The Muscle)
*   Written in native MQL5.
*   Acts strictly as an execution client. It listens to the ZeroMQ socket on port 5555 and executes market orders, trailing stops, and partial closes the exact millisecond the Python Brain sends the command.

## 🚀 Key Features

- [x] **ZeroMQ TCP Bridge:** Sub-millisecond communication between Python and MT5.
- [x] **Prop Firm Risk Guard:** Strict equity-based daily drawdown protection.
- [x] **Smart Partial Profit:** Algorithmic scaling out of winning positions (+1.0R partial closes + Breakeven).
- [x] **Broker Toxicity Profiling:** Autonomous detection of bad execution hours and symbols.
- [x] **Biomimetic Sizing:** Dynamic lot sizing based on recent performance streaks.

## 🤝 Investors & Collaborators

We are currently incubating the AI in live market conditions. The infrastructure is built for massive scalability across multiple asset classes (Forex, Indices, Metals) and accounts.

If you are a Hedge Fund, Prop Firm, or Angel Investor interested in the intersection of Artificial Intelligence and Financial Markets, feel free to reach out.

---
*Built with ❤️ for the future of algorithmic trading.*
