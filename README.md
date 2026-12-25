# 📈 Stock Price Alert Dashboard

A free, single-file stock watchlist dashboard with **buy-zone alerts**. Set the price range where you'd like to buy each stock, update current prices, and see at a glance what's in your zone, what's near, and what's broken below your stop.

No account, no build step, no tracking — your watchlist is stored only in your browser (`localStorage`).

> ⚠️ **Not financial advice.** This is a personal tracking tool. Buy zones and the preloaded sample prices are examples you set yourself, not recommendations to buy or sell any security. Always verify prices with your broker and do your own research.

## ✨ Features

- **Watchlist cards** for every ticker with a clean dark dashboard UI
- **Buy zones** — set a low/high price range per stock
- **Status badges**
  - ✅ **In Buy Zone** — price is inside your range
  - 👀 **Near Zone** — within 5% of your zone
  - **Above / Below Zone** — outside your range
  - ⚠ **Below Stop** — price fell to or below your stop/danger price
- **Distance to zone** in % and dollars ("3.2% above your zone — needs a drop of $6.67")
- **Visual zone bar** showing where the current price sits relative to your buy zone
- **Manual price updates** right on each card
- **Optional live price fetch** from Stooq's free public quote endpoint, with graceful fallback to manual entry if your browser blocks it (CORS) or a symbol isn't found
- **Add / remove tickers** with validation (duplicate tickers and inverted zones are rejected)
- **localStorage persistence** — your watchlist survives page reloads
- **Sample data preloaded** (INTC, AAPL, NVDA) with clearly labelled *example* zones so you can see how it works instantly
- Fully responsive — works on phone and desktop

## 🚀 How to use

1. Open `index.html` in any modern browser — that's it. Or host it free with GitHub Pages.
2. Edit the sample prices to today's values, or click **Clear all** and add your own stocks.
3. For each stock, enter the ticker, buy-zone low/high, and an optional stop price.
4. Update prices manually on each card, or try **↻ Try fetching live prices**.
5. Glance at the badges: green means the stock is in *your* zone.

### GitHub Pages (optional)

Repo **Settings → Pages → Deploy from branch → `main` / root**, and your dashboard is live at `https://<username>.github.io/stock-price-alert-dashboard/`.

## 🛠 Tech

- Single `index.html` — vanilla HTML/CSS/JavaScript, zero dependencies
- `localStorage` for persistence
- Optional quotes via [Stooq](https://stooq.com) free CSV endpoint (delayed; may be CORS-blocked in some browsers)

## 🗺 Roadmap

- [ ] Price history sparkline per card
- [ ] Browser notifications when a stock enters its zone
- [ ] Import/export watchlist as JSON
- [ ] Multiple watchlists (e.g. "Long term", "Swing")
- [ ] Currency selector (USD/CAD) for TSX tickers

## 🤝 Contributing

Issues and pull requests are welcome. Good first contributions: new status rules, UI polish, accessibility improvements, or an additional free quote source. Please keep the project dependency-free and single-file if possible.

## 📄 License

[MIT](LICENSE) — free to use, modify, and share.
