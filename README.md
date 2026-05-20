# Trade Journal PWA

Runs entirely in Safari. No app store, no Mac needed after setup.

## Setup (one time, 2 min)

### Option A — Host free on GitHub Pages (recommended)
1. Create a free account at github.com
2. Create a new repository called `trade-journal`
3. Upload all files in this folder
4. Go to Settings → Pages → Source: main branch → Save
5. Your app is live at: `https://yourusername.github.io/trade-journal`
6. Open that URL in Safari on iPhone → tap Share → Add to Home Screen

### Option B — Run locally on Mac (while on same WiFi)
1. Open Terminal
2. `cd ~/Downloads/TradeJournalPWA`
3. `python3 -m http.server 8080`
4. On iPhone Safari: open `http://YOUR-MAC-IP:8080`
5. Share → Add to Home Screen

Find your Mac IP: System Preferences → Network → WiFi → IP address

## After adding to home screen
- Opens full screen, no browser bar
- Works completely offline
- Data stored in IndexedDB (persists across sessions)

## PINs
| PIN    | User  |
|--------|-------|
| 260910 | Parth |
| 049810 | Guest (panic — wipes data) |

## Backup
- Tap ☁️ in header → iOS share sheet opens → tap "Save to Files" → iCloud Drive
- Auto-backup runs weekly in background (stored in localStorage, separate from data)
- Panic wipe only clears IndexedDB — backup in localStorage survives
- Restore: triple-tap "TradeJournal" logo on login screen

## Notes
- Use GitHub Pages option — it's free, always available, works away from home WiFi
- iOS may clear IndexedDB if device is critically low on storage — always keep a cloud backup
