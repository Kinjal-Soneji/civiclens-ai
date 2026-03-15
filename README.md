# CivicLens AI

**Know Your Rights. Hold Power Accountable.**

> AI Tool Development Challenge 2026 · OneEarth  
> Organized by: School of Computing, Goldsmiths, University of London  
> Theme: **SDG 16 — Peace, Justice & Strong Institutions**

---

## What is CivicLens AI?

CivicLens AI is an AI-powered civic assistant that helps ordinary citizens:

- **Ask Anything** — Get plain-language answers about laws, rights, and governance
- **Know Your Rights** — Understand fundamental rights (RTI, Education, Labour, Privacy, and more)
- **Draft Complaint** — Generate formal complaint letters to government authorities
- **Policy Explainer** — Understand any government policy with a structured benefits/concerns breakdown

Powered by **Claude AI (Anthropic)**.

---

## Deployment Options

### Option A — Cloud Hosted (Netlify, Vercel, GitHub Pages)

Upload `index.html` to any static hosting service:

**Netlify (recommended, free):**
1. Go to https://app.netlify.com/drop
2. Drag and drop the `index.html` file
3. Your live URL is ready in seconds

**Vercel:**
```bash
npx vercel deploy index.html
```

**GitHub Pages:**
1. Push `index.html` to a GitHub repo
2. Settings → Pages → Deploy from branch
3. Access at `https://yourusername.github.io/civiclens-ai`

---

### Option B — Run Locally (No installation required)

**Requirements:** Python 3.x (pre-installed on macOS/Linux)

```bash
# Step 1: Navigate to this folder
cd civiclens-ai

# Step 2: Run the local server
python app.py

# Step 3: Browser opens automatically at http://localhost:5000
```

**Windows:**
```cmd
python app.py
```

The browser will open automatically. Press `Ctrl+C` to stop.

---

### Option C — Open Directly in Browser

Simply double-click `index.html` — works in Chrome, Firefox, Edge, Safari.

> Note: Some browsers restrict API calls from `file://` URLs.  
> Use `python app.py` or cloud hosting for guaranteed functionality.

---

## Project Structure

```
civiclens-ai/
├── index.html      ← Main application (single file, fully self-contained)
├── app.py          ← Local Python server (no dependencies needed)
└── README.md       ← This file
```

---

## Technical Architecture

| Layer       | Technology                    |
|-------------|-------------------------------|
| Frontend    | HTML5 + CSS3 + Vanilla JS     |
| AI Engine   | Claude API (Anthropic)        |
| Fonts       | Playfair Display + DM Sans    |
| Hosting     | Any static host or local Python|
| Dependencies| None (zero npm, zero build)   |

---

## SDG 16 Alignment

| Feature         | SDG Target                          |
|-----------------|-------------------------------------|
| Ask Anything    | 16.3 — Access to justice for all    |
| Know Your Rights| 16.3, 16.7 — Inclusive participation|
| Draft Complaint | 16.3 — Effective legal redress      |
| Policy Explainer| 16.6, 16.10 — Public information    |

---

## License

Open source — MIT License  
Built for the AI Tool Development Challenge 2026 · OneEarth
