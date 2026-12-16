# Nasser Volume Profile (NVP) for MetaTrader 5

A free fixed-range volume profile indicator for MT5.

![NVP on XAUUSD H1](images/nvp_xauusd_h1.png)

## Why I built it

I wanted to find the horizontal levels that matter most: the prices where the most volume actually changed hands, which is where larger participants are more likely to be active. On TradingView a volume profile comes free. On MetaTrader 5 there was no equivalent I was happy with, so I built one, and it's now part of my own trading.

## What it does

- **Fixed range profile.** Drag two dashed vertical lines to set the range. The profile is built from M1 bars, so the rows are accurate on any chart timeframe. Drop the right line past the last bar and it follows the market live.
- **POC, value area (VAH / VAL)** and the main **high and low volume nodes (HVN / LVN)**, extended to the right so you can see when price comes back to them.
- **20-day composite profile** on the right edge, for the bigger picture.
- **Naked POCs**: daily points of control that price hasn't revisited yet.
- **Tags your own levels.** Draw a horizontal line or a rectangle (or place a pending order) and the panel tells you where it sits in the profile: at the POC, inside the value area, on a node, and the nearest node above and below.
- **Readout panel** with every level in one place. Click it to collapse it.

![NVP on Nasdaq 100 M15](images/nvp_nasdaq_m15.png)

## A note on volume

On most forex and CFD feeds MetaTrader only provides **tick volume** (how many times the price changed), not the number of contracts traded. Tick volume is widely used as a stand-in for showing where activity clustered, but it isn't the same thing, so treat the profile as a map of activity rather than of contracts. NVP uses real volume when your feed has it and tells you on the panel which one it is using.

## Install

1. Download `NasserVolumeProfile.ex5` from the [latest release](../../releases/latest).
2. In MT5: **File > Open Data Folder**, then open `MQL5 > Indicators` and copy the file in.
3. In the Navigator, right-click **Indicators** and choose **Refresh** (or restart MT5).
4. Drag **NasserVolumeProfile** onto a chart.
5. Drag the two dashed vertical lines to the range you want to study.

Two profiles on one chart: add the indicator twice and give each a different **Instance id** in the settings.

## Main settings

| Group | Setting | Default |
|---|---|---|
| Range | First placement: left line N bars back | 120 |
| Range | Build from timeframe | M1 |
| Range | Volume to use | Auto (real if available, else tick) |
| Profile | Price rows | 100 |
| Profile | Value area | 70% |
| Profile | HVNs and LVNs to show | 5 each |
| Tag my levels | Lines / rectangles / pending orders | On |
| Higher timeframe | Composite profile, trading days | 20 |
| Higher timeframe | Naked daily POCs, days to check | 10 |
| Display | Colours, histogram width, panel corner and font | — |

## Good to know

- NVP is an indicator only. It reads your chart objects and pending orders to tag them, but it **never places, modifies or closes an order**.
- It's a tool for reading the market, not a signal and not financial advice. Use it at your own risk.

## Licence

Free to use, including in your own trading. Please don't sell it or re-upload it elsewhere; share a link to this page instead. Full terms in [LICENSE](LICENSE).

## Feedback

Found a bug or have an idea? Open an [issue](../../issues). I'd also like to hear how you use it.

**Nasser Minaei**, PhD researcher, machine learning for algorithmic trading
[LinkedIn](https://www.linkedin.com/in/naser-minaei-708b0926a/)

## Versions

- **1.0.0** (Dec 2026): first public release.
- **1.0.1** (Dec 2026): fix. Removing the indicator now clears everything it drew, including when MT5 is still busy loading.
- **1.0.2** (Dec 2026): fix. Much lighter on busy charts, so the panel and the range lines respond smoothly alongside other indicators and experts.
