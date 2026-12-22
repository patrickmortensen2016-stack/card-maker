# CARD UNIVERSE

A responsive, installable collectible-card PWA starter for Windows and iPhone, designed for GitHub Pages.

## Included features
- Overview dashboard, collection search and rarity filtering
- Three booster pack types with randomized card generation
- Card creator with type, rarity, power, description, emoji and image artwork
- Touch/mouse drawing studio with brush, eraser, undo, clear and PNG artwork export into the creator
- Local single-player battles against generated computer opponents
- Local trade proposal manager
- Demo coin marketplace with card listings and purchases
- Eight selectable visual template concepts
- Profile settings, JSON backup export/import and local reset
- Responsive layout, web app manifest and service-worker offline cache

## Run locally
Open `index.html` in a browser. For service-worker/PWA testing, serve the folder over localhost (for example `python -m http.server 8000`) and open `http://localhost:8000`.

## Publish on GitHub Pages
1. Create a GitHub repository, for example `card-universe`.
2. Extract this ZIP and upload **the contents** of this folder to the repository root (so `index.html` is at the root).
3. In repository Settings → Pages, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
4. Open the published Pages URL. On iPhone, open it in Safari → Share → Add to Home Screen. On Windows, use the browser's Install app option when available.

## Implementation roadmap

### Phase 1 — Static client (included)
Responsive PWA shell, local profile, card data model, collection UI, creator, canvas studio, randomized packs, battle loop, local trade offers, demo marketplace, templates, import/export and offline caching.

### Phase 2 — Accounts and cloud save
Add a hosted backend (e.g. Supabase or Firebase), authentication, database tables for profiles/cards/inventory, secure row-level access, cloud sync and account recovery. GitHub Pages alone cannot provide this.

### Phase 3 — Real social trading and marketplace
Add friend identities, trade state machine (offer/accept/reject/cancel), server-side ownership checks, transaction history, rate limits, moderation/reporting and anti-duplication constraints. Marketplace purchases should be atomic server transactions. Do not add real-money payments without a compliant payment provider and age-appropriate safeguards.

### Phase 4 — Online battles
Add matchmaking, server-authoritative turn validation, battle rooms, reconnect handling, matchmaking limits, ranked seasons and replay logs. Never trust client-submitted card power or battle outcomes.

### Phase 5 — Content and operations
Add curated card catalogues, template editor, image upload/storage, content reporting, backups, analytics with privacy controls, accessibility checks, automated tests and release versioning.

## Data model suggestion for backend
- `profiles(id, display_name, created_at)`
- `cards(id, owner_id, title, type, rarity, power, description, artwork_url, template_id, created_at)`
- `templates(id, owner_id, name, config_json, visibility)`
- `trade_offers(id, from_user, to_user, offered_card_id, requested_card_id, status, created_at, updated_at)`
- `market_listings(id, seller_id, card_id, price_coins, status, created_at)`
- `coin_ledger(id, user_id, delta, reason, reference_id, created_at)`
- `battles(id, player_a, player_b, state_json, winner_id, created_at, ended_at)`

## Current limitations
This build is a working local-first prototype. Collection, coins, battles, trade proposals and marketplace listings are stored in the browser's local storage. They do not sync between Windows and iPhone and are not visible to friends. Local marketplace/trading is a demonstration only. Cloud accounts, genuine friend trading, shared marketplace and live multiplayer require the backend phases above.

## Notes
- No external JavaScript framework or build step is required.
- The interface loads a Google Font when online and falls back to system fonts offline.
- Avoid clearing browser data unless you have exported a JSON backup.
