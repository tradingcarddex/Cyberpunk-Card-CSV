# Cyberpunk Card CSVs: Every Set Released in CSV Format

Clean, auto-updated CSV checklists for every Cyberpunk TCG set (**12 sets**, **255 cards**).

**Browse the full [Cyberpunk Card Database](https://cyberpunk.tradingcarddex.com/database)** with high-res card art, 3D card viewer, set statistics, and filters, completely free.

Maintained by **[Trading Card Dex](https://tradingcarddex.com)**: Trading Card Dex (TCD) is a free card database and collection app for 17+ trading card games.

---

## What's Inside

This repository contains CSV files for every Cyberpunk TCG set. Each set CSV includes four columns:

| Field | Description |
|---|---|
| `Name` | Card name |
| `Number` | Collector / serial number within the set |
| `Rarity` | Official card rarity |
| `URL` | Direct link to the card page on [Trading Card Dex](https://cyberpunk.tradingcarddex.com/database) (images, text, variants & market prices) |

Updated automatically every week when new sets release.

---

## Quick Start

### Download a Single Set

```bash
curl -O "https://raw.githubusercontent.com/tradingcarddex/Cyberpunk-Card-CSV/main/sets/Cyberpunk-Welcome-to-Night-City-Retail.csv"
```

### Use in Google Sheets (No Coding Required)

Paste this formula into any cell to import a set directly into your spreadsheet:

```
=IMPORTDATA("https://raw.githubusercontent.com/tradingcarddex/Cyberpunk-Card-CSV/main/sets/Cyberpunk-Welcome-to-Night-City-Retail.csv")
```

### Use in Python

```python
import pandas as pd

df = pd.read_csv("https://raw.githubusercontent.com/tradingcarddex/Cyberpunk-Card-CSV/main/sets/Cyberpunk-Welcome-to-Night-City-Retail.csv")
print(df.head())
```

### Use in JavaScript

```javascript
const response = await fetch("https://raw.githubusercontent.com/tradingcarddex/Cyberpunk-Card-CSV/main/sets/Cyberpunk-Welcome-to-Night-City-Retail.csv");
const csv = await response.text();
```

---

## Who Uses This

- **Collectors** building personal checklists and tracking their collections
- **Content creators** referencing card data for articles, videos, and guides
- **Data enthusiasts** analyzing rarity distributions and set compositions

---

## About Trading Card Dex

Trading Card Dex (TCD) is a free card database and collection app for 17+ trading card games. The [Cyberpunk Card Database](https://cyberpunk.tradingcarddex.com/database) covers every Cyberpunk TCG set with high-res card art, 3D card viewer, rarity, market prices, and full-text search. Track live TCG prices and historical price charts on [Cardlytics](https://cardlytics.app).

### Connect

- 🌐 [Trading Card Dex](https://tradingcarddex.com)
- 🎴 [Cyberpunk Card Database](https://cyberpunk.tradingcarddex.com/database)
- 📈 [Cardlytics (TCG Prices & History)](https://cardlytics.app)
- 📊 [Live TCG Market Dashboard (Notion)](https://tradingcarddex.notion.site/Live-Trading-Card-Market-Dashboard-43aca9362910806ea169f8fbe1ac4956)
- 🤗 [Hugging Face Datasets (17 Games)](https://huggingface.co/tradingcarddex)
- 📉 [Kaggle Datasets](https://www.kaggle.com/tradingcarddex)
- 📌 [Pinterest](https://www.pinterest.com/tradingcarddex/)
- 𝕏 [Twitter / X](https://x.com/tradingcard_dex)
- 📘 [Facebook](https://www.facebook.com/tradingcarddex)
- ⚙️ [GitHub](https://github.com/tradingcarddex)
- ▶️ [YouTube](https://www.youtube.com/@tradingcarddex)
- 🔍 [Google](https://share.google/29KhJqD7Ubp6fCCMZ)
- 📄 [Scribd](https://www.scribd.com/user/949762294/Trading-Card-Dex)
- 🔖 [Substack](https://tradingcarddex.substack.com/)

---

# Cyberpunk Card CSV Index

**Total: 12 sets (255 cards)**

## Sets

| Set Name | Cards | CSV File |
|---|---:|---|
| [Arasaka Demo Deck](https://cyberpunk.tradingcarddex.com/sets/arasaka-demo-deck-card-list) | 14 | [`sets/Cyberpunk-Arasaka-Demo-Deck.csv`](sets/Cyberpunk-Arasaka-Demo-Deck.csv) |
| [Box Toppers - Beta](https://cyberpunk.tradingcarddex.com/sets/box-toppers-beta-card-list) | 5 | [`sets/Cyberpunk-Box-Toppers-Beta.csv`](sets/Cyberpunk-Box-Toppers-Beta.csv) |
| [Box Toppers - Retail](https://cyberpunk.tradingcarddex.com/sets/box-toppers-retail-card-list) | 5 | [`sets/Cyberpunk-Box-Toppers-Retail.csv`](sets/Cyberpunk-Box-Toppers-Retail.csv) |
| [Edgerunners: Burn Bright](https://cyberpunk.tradingcarddex.com/sets/edgerunners-burn-bright-card-list) | 2 | [`sets/Cyberpunk-Edgerunners-Burn-Bright.csv`](sets/Cyberpunk-Edgerunners-Burn-Bright.csv) |
| [Embracing Power - Beta Starter Deck](https://cyberpunk.tradingcarddex.com/sets/embracing-power-beta-starter-deck-card-list) | 15 | [`sets/Cyberpunk-Embracing-Power-Beta-Starter-Deck.csv`](sets/Cyberpunk-Embracing-Power-Beta-Starter-Deck.csv) |
| [Embracing Power - Retail Starter Deck](https://cyberpunk.tradingcarddex.com/sets/embracing-power-retail-starter-deck-card-list) | 15 | [`sets/Cyberpunk-Embracing-Power-Retail-Starter-Deck.csv`](sets/Cyberpunk-Embracing-Power-Retail-Starter-Deck.csv) |
| [Merc Demo Deck](https://cyberpunk.tradingcarddex.com/sets/merc-demo-deck-card-list) | 15 | [`sets/Cyberpunk-Merc-Demo-Deck.csv`](sets/Cyberpunk-Merc-Demo-Deck.csv) |
| [Set 1 Promos](https://cyberpunk.tradingcarddex.com/sets/set-1-promos-card-list) | 3 | [`sets/Cyberpunk-Set-1-Promos.csv`](sets/Cyberpunk-Set-1-Promos.csv) |
| [The Heist - Beta Starter Deck](https://cyberpunk.tradingcarddex.com/sets/the-heist-beta-starter-deck-card-list) | 18 | [`sets/Cyberpunk-The-Heist-Beta-Starter-Deck.csv`](sets/Cyberpunk-The-Heist-Beta-Starter-Deck.csv) |
| [The Heist - Retail Starter Deck](https://cyberpunk.tradingcarddex.com/sets/the-heist-retail-starter-deck-card-list) | 18 | [`sets/Cyberpunk-The-Heist-Retail-Starter-Deck.csv`](sets/Cyberpunk-The-Heist-Retail-Starter-Deck.csv) |
| [Welcome to Night City - Beta](https://cyberpunk.tradingcarddex.com/sets/welcome-to-night-city-beta-card-list) | 73 | [`sets/Cyberpunk-Welcome-to-Night-City-Beta.csv`](sets/Cyberpunk-Welcome-to-Night-City-Beta.csv) |
| [Welcome to Night City - Retail](https://cyberpunk.tradingcarddex.com/sets/welcome-to-night-city-retail-card-list) | 72 | [`sets/Cyberpunk-Welcome-to-Night-City-Retail.csv`](sets/Cyberpunk-Welcome-to-Night-City-Retail.csv) |

---

## License

Licensed under **[CC BY 4.0](LICENSE)** (Creative Commons Attribution 4.0 International).
Free to use in spreadsheets, apps, videos, and commercial projects with attribution to **[Trading Card Dex](https://tradingcarddex.com)**.
