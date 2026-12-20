# Katori — Indian Calorie Tracker (prototype v1.1)

A MyFitnessPal alternative for Indian household food. Installable PWA: lives on the
phone home screen, works offline for search/logging, uses Gemini vision for photo meals.

## Features in v1
- Photo logging: snap a thali → items, portions (katori/roti units), kcal + protein/carbs/fat/fibre, editable quantities
- Search: ~100 Indian household foods with home portions, quantity steppers
- Custom foods (saved, searchable), meal grouping (Breakfast/Lunch/Dinner/Snacks)
- Profile & goal in-app (sex/age/height/weight/activity/cut-maintain-bulk/pace/protein-per-kg) with Mifflin-St Jeor auto targets; editable anytime, auto-updates on weigh-in, manual override available
- Daily targets (kcal/protein/carbs/fat/fibre), remaining calories, protein-to-go
- Steps + weight manual entry, 14-day history, weight trend average
- All data on-device (localStorage), JSON export backup, no account

## Not yet (phase 2)
- Auto steps sync: needs a native Android wrapper with Health Connect (PWA cannot read it)
- Accounts/cloud sync, barcode scan, adaptive TDEE, recipe builder

## Run / deploy
Any static HTTPS host works. Options:
1. GitHub Pages: push this folder to a repo → Settings → Pages → deploy from branch.
2. Existing hosting: upload to a subdomain folder (e.g. fit.<domain>) with AutoSSL.

Install on phone: open the URL in Chrome (Android) → ⋮ → "Add to Home screen" / Install app.
iPhone Safari: Share → "Add to Home Screen".

## Photo AI key
Free Gemini API key: https://aistudio.google.com/apikey → Create API key.
Paste it in the app under Settings. Stored only on the device; sent only to Google.
Default model: gemini-3.8-flash (editable in Settings).
