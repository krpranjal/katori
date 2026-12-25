# Katori — Indian Food Calorie Tracker

A free, open-source MyFitnessPal alternative built for Indian household food —
the food paid apps get wrong. Live app: https://krpranjal.github.io/katori/

Installable PWA + Android APK shell. All data stays on-device; no account,
no ads, no paywall.

## Features
- **Photo logging** — snap a thali, AI vision identifies items and portions
  (katori/roti units) with kcal + protein/carbs/fat/fibre/sugar/sodium/potassium
- **Voice logging** — speak in Hinglish ("do roti aur ek katori dal"),
  transcribed by Whisper, parsed locally; unlisted foods estimated by AI
- **Search** — 144 Indian/common foods with home portions, manual quantity
  in g/oz/katori/plate/bowl/cup/tbsp and more
- **Barcode scanning** — packaged-food lookup with a personal database that
  compounds: scan once, recognised forever
- **Exact macro targets** — typed numbers never auto-change; saving is blocked
  until macros total exactly 100% of the calorie target
- **Health Connect steps**, sleep log, supplement reminders, water tracker
- **Glow tab** — skin/hair routine with live UV index and sunscreen guidance
- **Train tab** — structured workout split with optional weight logging
- Face-progress photos, sodium/potassium face-bloat guidance, weekly reports
- Google Drive backup (API keys never leave the device or enter backups)

## Tech
Single-file vanilla JS PWA (`index.html`), service worker for offline use,
native Android WebView shell for camera/mic/notifications/Health Connect.
AI providers are bring-your-own-key (Gemini Flash, Cloudflare Workers AI),
entered in Settings and stored only on the phone.

## Run it
Any static HTTPS host works — open `index.html` via a local server, or just
use the live deployment above.

## License
MIT — see [LICENSE](LICENSE).
