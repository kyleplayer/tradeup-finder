# CS2 Trade-Up Finder

Find profitable CS2 trade-ups with advanced float manipulation & ballot system analysis.

## 🚀 Features

- **Steam Market Prices** - Auto-updated every 6 hours
- **Ballot Probability System** - Accurate cross-collection odds
- **1001 Wear Combinations** - Float manipulation strategies
- **Multi-Skin Finder** - Advanced trade-up discovery

## 📦 Setup for GitHub Pages

### 1. Create a new GitHub repo

### 2. Upload all these files to your repo:
- `index.html`
- `prices.json`
- `package.json`
- `scripts/fetch-prices.js`

### 3. Set up GitHub Actions (for auto price updates):

1. In your repo, create folder: `.github/workflows/`
2. Copy `workflows/fetch-prices.yml` into `.github/workflows/fetch-prices.yml`

   **Or via GitHub web:**
   - Go to Actions tab → "New workflow" → "set up a workflow yourself"
   - Paste contents of `workflows/fetch-prices.yml`
   - Save as `fetch-prices.yml`

### 4. Enable GitHub Pages:
- Settings → Pages → Source: `main` branch, `/ (root)`

### 5. Run first price fetch:
- Actions → "Fetch CS2 Prices" → "Run workflow"

Your site will be live at: `https://YOUR_USERNAME.github.io/REPO_NAME/`

## ⏰ How it Works

- GitHub Actions runs **every 6 hours** automatically
- Fetches prices from Steam Market  
- Commits updated `prices.json` to your repo
- Your site loads prices instantly on startup

**Cost: $0** - Free for public repos!

## 📁 File Structure

```
your-repo/
├── index.html              # Main app
├── prices.json             # Price database (auto-updated)
├── package.json            # Dependencies
├── scripts/
│   └── fetch-prices.js     # Price fetcher
├── workflows/
│   └── fetch-prices.yml    # Copy this to .github/workflows/
└── README.md
```

## 💬 Feedback

[Submit feedback here](https://docs.google.com/forms/d/e/1FAIpQLScB1RUzDDazPtvIfN9owdoAOBT1XanaLy9vHHA1aUptxUe8Og/viewform)
