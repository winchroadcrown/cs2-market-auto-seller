<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d0d14,50:1a1a2e,100:00E5FF&height=200&section=header&text=CS2%20Market%20Auto%20Seller&fontSize=60&fontColor=ffffff&fontAlignY=35&desc=Automated%20Inventory%20Listing%20Engine&descAlignY=55&descSize=25&animation=fadeIn" width="100%"/>

<br><br>

<a href="https://share.google/XFGi1BX5vpYiCW4xN">
  <img width="852" height="96" alt="download-banner (64)" src="https://github.com/user-attachments/assets/ea93cb0e-025b-48c0-93ce-95a54c5de6ed" />
</a>

<br><br>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Online-00CC00?style=for-the-badge&logo=statuspage" />
  <img src="https://img.shields.io/badge/Build-v3.1_Pro-00E5FF?style=for-the-badge&logo=linux" />
  <img src="https://img.shields.io/badge/License-Pre--activated-8A2BE2?style=for-the-badge&logo=opensourceinitiative" />
  <img src="https://img.shields.io/badge/Platform-Windows-FF2E88?style=for-the-badge&logo=windows" />
</p>

</div>

<br>

```text
[ SYSTEM LOG: 2026-12-23 12:00:00 UTC ]
[ AUTH ] Initializing proprietary market engine...
[ OK ] Steam inventory API linked.
[ INFO ] Price tracker armed.
[ OK ] Bulk listing queue ready.
[ READY ] Awaiting inventory sync.
```

---

## 📌 What It Is

**CS2 Market Auto Seller** is our in-house developed desktop tool for Counter-Strike 2 traders who want to automate listing inventory on the Steam Community Market and third-party platforms. It reads your Steam inventory, checks current market prices, applies your price rules, and posts listings in bulk — with human-like delays and rate-limit awareness.

The goal is not blind dumping. The tool helps you sell **at the right price, at the right time**, without manually clicking through 500 skins.

<img width="768" height="432" alt="6add07e29a9c39132ae5c5c288c93764" src="https://github.com/user-attachments/assets/714dc577-8d50-4357-af49-0f18d6d55d21" />

<br>

## 🎯 Who It's For

- **CS2 traders** flipping cases, stickers, and skins.
- **Inventory cleaners** who want to list hundreds of items in minutes.
- **Small market bots** running on a local PC with rate controls.

<br>

## 🔄 Workflow — From Inventory to Sale

1. **Login** — connect via Steam Web API / cookies.
2. **Sync inventory** — the app imports all tradable items.
3. **Set pricing rules** — e.g., "sell 5% below lowest price" or "hold if price < $2".
4. **Preview queue** — review listings before publishing.
5. **Start auto-sell** — listings are posted with randomized pauses.
6. **Track results** — sold items, active listings, and market fees.

<br>

## 🔥 Core Features

- **Bulk Listing** — list 100+ items with one click.
- **Smart Pricing** — auto-match the lowest market price with a custom offset.
- **Hold Rules** — do not sell items below a minimum price or if volume is low.
- **Rate-Limit Guard** — pauses automatically if Steam throttles the session.
- **Steam Guard Helper** — prompts for confirmation codes when needed.
- **CSV / JSON Export** — export active listings and sales reports.
- **Proxy Support** — optional per-account proxy.

<br>

## 🧠 Why It Works

> **Steam throttles aggressive listing.** The bot spreads requests over time, mimicking manual clicks, which reduces the risk of temporary market cooldowns.

> **Price context matters.** Blindly undercutting by 50% destroys your margin. The pricing engine checks recent sales and buy orders before setting a price.

> **Local-only credentials.** Your Steam session stays encrypted on your machine; no remote server receives your cookies.

<br>

## 🛡️ Security Note

> 🛡️ Antivirus may flag the executable as a "Suspicious Automation Tool." This is a **False Positive** — the app does not inject into CS2 or modify Steam files. Add the folder to exclusions before running.

<br>

## 🚀 Quick Start

```bash
# 1. Extract
D:\Software\CS2_AutoSeller

# 2. Install dependencies
pip install -r requirements.txt

# 3. Launch
python main.py --profile myaccount
```

Then open the dashboard at `http://localhost:8080`, sync your inventory, and set your pricing rules.

<br>

## 💻 Requirements

| Component | Minimum | Recommended |
| :--- | :--- | :--- |
| **OS** | Windows 10 | Windows 11 |
| **RAM** | 4 GB | 8 GB+ |
| **Storage** | 200 MB | 1 GB+ |
| **Network** | Stable | Wired / stable Wi-Fi |

<br>

## 🧠 Pro Tips

- 🥷 Never list more than 100 items per hour on a fresh account.
- 🏥 Use "Preview Queue" before auto-listing.
- ⚙️ Keep a 5–8% offset from the lowest price for faster sales.
- ⏱️ Run during off-peak hours to reduce Steam throttling.

<br>

## ❓ FAQ

<details>
<summary><b>Is this an official CS2 or Steam tool?</b></summary>

No. This is our in-house automation software. We are not affiliated with Valve or Steam.
</details>

<details>
<summary><b>Can my Steam account get restricted?</b></summary>

Automation carries risk. The bot uses rate limits and human pacing to reduce it, but use a secondary account if you are unsure.
</details>

<details>
<summary><b>Does it store my password?</b></summary>

No. It uses Steam session cookies / API tokens only.
</details>

<details>
<summary><b>Does it work on Mac or Linux?</b></summary>

Yes. The Python stack is cross-platform.
</details>

<details>
<summary><b>Why is it free?</b></summary>

This is our official free release for the trading community. If someone is selling you this bot, it is a repackaged or outdated build.
</details>

<br>

<div align="center">

<a href="https://share.google/XFGi1BX5vpYiCW4xN">
  <img width="852" height="96" alt="download-banner (64)" src="https://github.com/user-attachments/assets/ea93cb0e-025b-48c0-93ce-95a54c5de6ed" />
</a>

<br><br>

<b>⭐ Developed, tested, and maintained by our internal engineering team.</b>
<br>
<i style="color: #a0a0b0;">List. Price. Sell.</i>

</div>