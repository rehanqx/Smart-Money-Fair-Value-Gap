# ⚡ Smart Money Concepts V3.3 — Fair Value Gap & Imbalance Engine

![Pine Script Version](https://img.shields.io/badge/Pine_Script-v6-blue?style=for-the-badge&logo=tradingview)
![TradingView](https://img.shields.io/badge/TradingView-Indicator-00897B?style=for-the-badge&logo=tradingview)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

An institutional-grade **Smart Money Concepts (SMC) Fair Value Gap (FVG) & Market Imbalance Engine** written in **Pine Script v6** for TradingView.

V3.3 features a **3-candle inefficiency detection algorithm**, real-time fill percentage tracking (`fill_pct`), ATR displacement filters, and lifecycle management via Pine Script v6 **User-Defined Types (UDTs)**.

---

## 🔥 Key Features

* **🔍 Precision 3-Candle Imbalance Engine:** Detects bullish (`Bar 0 Low > Bar 2 High`) and bearish (`Bar 0 High < Bar 2 Low`) market inefficiencies using normalized ATR thresholds.
* **📏 Real-Time Fill Percentage (`fill_pct`):** Measures exact percentage penetration into fair value gaps as price wicks in to rebalance institutional liquidity.
* **🔄 Full Imbalance Lifecycle Tracking:**
  `CREATED ➔ CONFIRMED ➔ ACTIVE ➔ PARTIALLY FILLED ➔ MITIGATED ➔ FULLY FILLED ➔ INVALIDATED ➔ ARCHIVED`
* **⚡ ATR & Displacement Filtering:** Scores gap quality based on volume expansion, displacement strength, trend alignment, and structural context.
* **📊 Master Imbalance Dashboard:** On-screen HUD displaying active FVG ranges, fill percentages, quality/strength scores (0–100), fill probability ratings, and confluence metrics.
* **🔌 Open Modular Output API:** Standardized variable exports (`export_NearestGap`, `export_GapQuality`, `export_GapFillPercentage`, `export_GapProbability`) designed to feed into **Break of Structure / BOS (V3.4)** and **Confluence Execution (V3.5 / V4)** modules.

---

## 📊 Dashboard Overview

The built-in master status HUD displays key structural imbalance parameters:

| Metric | Description |
| :--- | :--- |
| **Nearest Active Imbalance** | Gap type (*Bullish FVG, Bearish FVG, IFVG*) and directional alignment |
| **Gap Range (Top / Bottom)** | Precision upper and lower boundary levels defining the imbalance void |
| **Lifecycle State** | Live state classification (*ACTIVE, PARTIALLY FILLED, FULLY FILLED, ARCHIVED*) |
| **Quality & Strength Score** | Multi-factor rating (0–100) combining displacement, volume, and regime context |
| **Fill Probability Score** | Algorithmic likelihood rating of price returning to rebalance the gap |
| **Fill Percentage** | Dynamic 0–100% fill meter tracking partial vs full mitigation |
| **Confluence Score** | Consolidated score factoring in ADX trend regime strength |

---

## 🛠️ Configuration & Settings

### 1. Imbalance & FVG Engine Settings
* `Minimum FVG Gap Size (% ATR)` *(Default: 0.10)*: Minimum void width required relative to ATR.
* `Minimum Gap Quality Score` *(Default: 70)*: Score threshold (0–100) required to draw active FVG boxes.
* `Maximum Active Gaps` *(Default: 20)*: Limit for active gaps retained in the UDT memory heap.
* `Gap Expiration` *(Default: 150 bars)*: Bar limit before fully filled gaps are archived.

### 2. Visual & Color Standards
* Toggles for Bullish FVGs, Bearish FVGs, Inverse FVGs (IFVG), and Dashboard HUD.
* Dynamic color mapping for active, partially filled, fully filled, and inverse zones.

---

## 💻 Installation & Usage

1. Open **[TradingView](https://www.tradingview.com)**.
2. Open the **Pine Editor** tab at the bottom of your workspace.
3. Create a new script, clear the default code, and paste the code from `SMC_FVG_Engine_v3_3.pine`.
4. Click **Save** and then select **Add to Chart**.

---

## ⚡ Real-Time Alerts Included

Includes native TradingView alert conditions for automated workflows:
* ⚡ **New Bullish FVG Detected**
* ⚡ **New Bearish FVG Detected**
* 🔥 **FVG Mitigated (Partially Filled)**
* ⚠️ **FVG Fully Filled (Completely Rebalanced)**


---

## 📜 License

This project is open-source and released under the [MIT License](LICENSE).
