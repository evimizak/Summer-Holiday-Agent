# ☀️ Summer Holiday Agent 2025
### Hong Kong 🇭🇰 July · Copenhagen 🇩🇰 August

A family AI holiday agent — plan itineraries, track bookings, monitor prices, and manage the activity schedule. Powered by Claude AI.

---

## 🚀 Option 1 — GitHub Pages (free, shareable URL)

1. **Create a new GitHub repo** at github.com → New repository
   - Name it something like `summer-holiday-2025`
   - Set it to **Public**

2. **Upload `index.html`** to the repo root

3. **Enable GitHub Pages**
   - Go to repo → Settings → Pages
   - Source: Deploy from branch → `main` → `/ (root)`
   - Click Save

4. **Your URL will be:**
   `https://YOUR-USERNAME.github.io/summer-holiday-2025`

   Share this with the kids — works on any phone, tablet, or computer!

---

## 💻 Option 2 — Run locally

Just open `index.html` in any browser. No server needed.

```bash
open index.html        # macOS
start index.html       # Windows
xdg-open index.html    # Linux
```

---

## 🖥️ Option 3 — Self-hosted (your own server/NAS)

Drop `index.html` into any web server's root directory:

```bash
# Nginx example
cp index.html /var/www/html/holiday/index.html

# Or quick Python server
python3 -m http.server 8080
# Then open http://localhost:8080
```

---

## 🔑 API Key Setup

On first launch, enter your **Anthropic API key** (get one at console.anthropic.com).

- The key is stored in the **browser's localStorage** — it never leaves the device
- Each family member's device stores their own key
- To reset: open browser DevTools → Application → Local Storage → clear `ha_*` keys

---

## ✨ Features

| Tab | What it does |
|-----|-------------|
| **Agent** | Chat with Claude — knows your bookings & schedule |
| **Itinerary** | AI-generated day-by-day plans for HK or Copenhagen |
| **Bookings** | Track flights, hotels, activities with status |
| **Prices** | Watch prices with current vs target |
| **Schedule** | Classes, activities, reminders sorted by date |

---

## 🔧 Extending it further

Open `index.html` in Claude Code and ask it to add:
- Weather widget (OpenWeatherMap API)
- Google Calendar sync
- Push notification reminders
- Multi-language support for the kids
- Dark/light mode toggle
- PWA support (installable on phone home screen)

---

Built with Claude Sonnet · Tabler Icons · DM Sans & Dela Gothic One
