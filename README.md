# mahjong-ads

Live configuration for the Mahjong Solitaire app, served by GitHub Pages:

- **ads.json**: https://aarushikhunt-code.github.io/mahjong-ads/ads.json
- **Privacy policy** (for the Play Store listing): https://aarushikhunt-code.github.io/mahjong-ads/privacy.html

Edit `ads.json`, commit and push. Players pick up the change the next time they open the app
(the app caches the last good copy, and falls back to the copy bundled in the app).

## ads.json fields

| Field | Meaning |
|---|---|
| `ads_enabled` | Master switch for every ad. |
| `test_mode` | `true` = Google's test ads (safe while developing). Set `false` once real unit IDs are filled in. |
| `android.*`, `ios.*` | Real AdMob ad unit IDs per format (`interstitial`, `rewarded`, `banner`, `app_open`). An empty ID turns that format off. |
| `interstitial.first_after_wins` | First full-screen ad after this many cleared tables (lifetime). |
| `interstitial.every_n_wins` | After that, one every N cleared tables. |
| `interstitial.min_seconds_between` | Never two full-screen ads closer than this. |
| `interstitial.retry_every_n_fails` | Full-screen ad before "Try again" on every Nth loss (`0` = off). |
| `interstitial.on_journey_win` / `on_daily_win` / `on_free_play_win` | Which modes may show one. |
| `rewarded.extra_continue` | After losing: "Continue · watch ad" takes back the move that filled the tray. |
| `rewarded.extra_undo` / `extra_hint` / `extra_shuffle` | With none left: watch an ad for one more. |
| `rewarded.max_per_attempt` | Rewarded ads allowed per attempt at a table. |
| `banner.enabled`, `banner.home` | Banner at the bottom of the home screen. |
| `app_open.*` | Ad when returning to the app after `min_seconds_in_background`, at most every `min_seconds_between`. |
| `meta.app_id`, `meta.client_token` | Meta app (developers.facebook.com → your app → Settings → Basic / Advanced). Read at app start; a change applies from the next launch. Empty = Meta off. |
| `tracking.firebase_ad_revenue` | Send `ad_impression` with value to Firebase (Google Ads tROAS). Turn **off** if AdMob is linked to Firebase, which then reports it automatically, to avoid counting twice. |
| `tracking.meta_ad_revenue` | Send `AdImpression` with value to Meta (value optimisation). |
| `tracking.level_events` | Player analytics in Firebase: `level_start`, `level_end` (success, seconds, moves, tiles left, undos, hints, shuffles, rewarded ads), `level_retry`, `no_moves`, `chapter_complete`, `theme_unlocked`, `setting_change`, `ad_offer`, `ad_reward`, `ad_full_screen`, `review_prompt`; user properties `play_rules` (zen/tray), `theme`, `journey_level`. Meta gets `fb_mobile_level_achieved`, `fb_mobile_tutorial_completion` and `chapter_complete`. |
