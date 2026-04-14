# MBSV Head Girl Election App

Digital voting system for Mahadevi Birla Shishu Vihar's Head Girl Election 2026-27.

## Two Apps, One System

| File | URL | Purpose |
|------|-----|---------|
| `index.html` | `yourdomain.vercel.app` | **Voting Booth** — students vote here |
| `dashboard.html` | `yourdomain.vercel.app/dashboard` | **Live Dashboard** — principal watches results here |

## How It Works

1. **Admin generates tokens** (Admin → Tokens → Generate)
2. **Print token slips** (Admin → Tokens → Print Slips)
3. **Teacher hands one slip per student** after verifying identity
4. **Student enters token code** at the booth → selects candidate → confirms
5. **Bell rings**, screen flashes green → auto-resets for next voter
6. **Token is burned** — can never be used again
7. **Dashboard updates live** every 2 seconds on a separate screen

## Setup

### Quick Deploy to Vercel
1. Push this repo to GitHub
2. Go to [vercel.com](https://vercel.com) → Import → Select this repo
3. Click Deploy
4. Your app is live at `your-project.vercel.app`

### Admin Access
- Click **Admin** button on the home screen
- Default password: `mbsv2026`
- Change it in Admin → Settings

### On Election Day
1. Open `yourdomain.vercel.app` on the voting booth laptop
2. Open `yourdomain.vercel.app/dashboard.html` on a second screen/phone/tablet
3. Hit Fullscreen on the booth
4. Set laptop volume to MAX (for the vote bell)
5. Start handing out token slips

## Data Storage
- Current version uses browser `localStorage`
- Both apps must run in the **same browser** on the **same device** (or same domain on Vercel)
- Data persists across browser restarts but not across different browsers

## Built by
[Knowledge Capsules](https://knowledgecapsules.co.in) for Mahadevi Birla Shishu Vihar, Kolkata.
