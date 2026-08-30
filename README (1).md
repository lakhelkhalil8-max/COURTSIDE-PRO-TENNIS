# 🎾 Courtside — Pro Tennis Scoring & Admin Hub

Courtside is a single-file web app for live-scoring tennis matches point by point, tracking full match statistics, and sharing the live scoreboard with viewers in real time — no backend, no build step, no dependencies beyond a browser.

Built as part of an academic end-of-studies project (PFE), Courtside started as a personal live-scoring tool and evolved into a lightweight, professional-grade match management hub with an admin/viewer permission model.

---

## ✨ Features

**Live Scoring Engine**
- Full point-by-point scoring with correct tennis rules: deuce/advantage, tiebreaks (first to 7, win by 2), no-ad scoring option, and best-of-3 / best-of-5 formats
- Automatic game, set, and match completion detection
- Coin toss to determine first server, with automatic serve alternation
- 1st/2nd serve fault tracking, double faults, aces, winners, and unforced errors
- Real-time **break point detection** — points are automatically flagged and logged as break points as they happen
- Retirement handling (end a match early while preserving the full score)
- Undo — step back through the last action if a mistake is logged

**Match Statistics**
- Per-player stats: aces, double faults, winners, unforced errors
- 1st serve percentage and points won on 1st/2nd serve
- Break points faced/saved and break points converted/opportunities
- Stats are tracked both for the full match and broken down per set

**Admin & Viewer Modes**
- Admin login system to control who can create matches and enter live scores
- Everyone else automatically gets read-only **Viewer Mode** — they can follow the match live but can't edit it
- Multiple admin accounts with role labels (e.g. Super Admin, Master Admin)

**Match Archive**
- Every match is saved locally and listed in a searchable, filterable archive (All / Live)
- Archive cards show live set scores, current game points, and match status (Live / Completed / Retired) at a glance
- Admins can delete archived matches

**Sharing**
- Each match gets a short, shareable join code and link
- One-tap "copy share message" formatted for Instagram/DM
- Native share sheet support on supported devices/browsers
- Live view auto-refreshes (polling) so spectators see points as they happen

**Player Profiles**
- Optional player photo upload per match, with a default avatar fallback

---

## 🛠 Tech Stack

- **Vanilla JavaScript** (no frameworks, no build tools)
- **HTML5 + CSS3** with CSS custom properties for theming
- **Google Fonts**: Space Grotesk, Inter, JetBrains Mono
- Client-side persistence via `localStorage`
- Single self-contained `.html` file — open it directly in a browser or serve it from anywhere

---

## 🚀 Getting Started

No installation required.

```bash
# Clone the repo
git clone https://github.com/<your-username>/courtside.git
cd courtside

# Open directly in a browser
open courtside.html      # macOS
start courtside.html     # Windows
xdg-open courtside.html  # Linux
```

Or serve it with any static file server, e.g.:

```bash
npx serve .
```

### Admin Access

Courtside ships with an admin login gate that controls who can create and score matches. **Before deploying this publicly, change the default admin credentials** — see [Security Notes](#-security-notes) below.

---

## 📖 Usage

1. **Log in as Admin** from the home screen.
2. **Create a match** — enter tournament name, both player names, optional photos, match format (Bo3/Bo5), and whether to use no-ad scoring.
3. **Score live** — tap point winners, log aces/winners/faults/errors, and Courtside handles games, sets, tiebreaks, and break points automatically.
4. **Share the match** — copy the join link or share message so others can follow along in read-only Viewer Mode.
5. **Review** — every match lands in the archive with live stats and status, viewable any time.

---

## 🔒 Security Notes

This project was built for demo/academic purposes and prioritizes a fully client-side, dependency-free architecture. A few things worth knowing before using it beyond a local demo:

- Admin credentials are currently defined client-side in the source code. **Change these before deploying or sharing this repo publicly**, and consider moving authentication to a real backend if this evolves beyond a demo.
- Match data is stored in the browser's `localStorage`, which is per-device/per-browser — it isn't synced across devices unless paired with a shared backend.

---

## 🗺 Roadmap

- Networked/LAN mode for real-time score sync across devices (in progress)
- Export match summaries as PDF/image
- Tournament bracket support

---

## 📄 License

Add a license of your choice (MIT is a common pick for portfolio/academic projects) before publishing.

---

## 🙏 Acknowledgements

Built as part of a PFE (Projet de Fin d'Études) academic project.
