# WP GDPR Cookie Consent — configuration guide

## 1. Install and prepare
- Requires WordPress 6.4+ and PHP 8.0+. Install the **plugin ZIP**, not GitHub's repository source ZIP. Keep the directory `gdpr-cookie-consent` and main file `gdpr-cookie-consent.php` on upgrade; back up files/database. Activate the plugin; frontend starts disabled on a fresh install.
- Go to Settings → WP GDPR Cookie Consent. Create a published Cookie Policy page containing `[gdpr_cookie_policy]`, select it in Settings, enter the actual controller/contact and link a reviewed Privacy Policy. Add `[gdpr_cookie_preferences]` in the footer. The frontend language follows WordPress's recognized locale (English, Italian, French, German, Spanish); unknown/missing locales use English. Custom translations may be edited per language.
- Audit any other cookie banner, WP plugins, theme snippets, server-side tracking, conversions, analytics and tag integrations. Never run two CMPs simultaneously; Complianz blocks this plugin's frontend automatically. Use staging, backup old CMP settings, export the GTM container and check all pages before switching. Do not copy real site data into this repository.
- Set Basic (default). Advanced is optional only after review by the controller; Google may receive measurement signals without storage consent. This is not a certified CMP or a guarantee of GDPR compliance.

## 2. Google Tag Manager (GTM)
1. In tagmanager.google.com create or choose a web container, copy its GTM-... ID into the plugin's GTM field, and save. Remove copies of the GTM snippet in the theme, Site Kit, header plugin, and other CMP. Do not add a second gtag consent default/update tag; the plugin sends defaults in the page head before loading GTM.
2. In GTM Admin → Container Settings enable Consent Overview if available. Inspect each tag's consent settings. Basic delays GTM until an analytics or advertising choice allows it; each individual tag still needs its own appropriate consent. Advanced loads GTM with default denied, allowing supported Google signals without cookies if configured; all non-Google tags remain explicitly gated.
3. Consent v2 signals: analytics_storage for statistics; ad_storage, ad_user_data and ad_personalization for marketing; functionality_storage for functional consent. Never treat consent to one category as consent to another. The plugin also emits `gdprcc_consent_ready` and `gdprcc_consent_update` with `gdprcc_statistics`, `gdprcc_marketing`, `gdprcc_functional` (legacy `gdprcc_media` alias). In GTM create Data Layer Variables for those booleans. For non-Google tags that need to run immediately after grant, use a custom event trigger for gdprcc_consent_update with its appropriate boolean true and additional consent checks; make initialization idempotent and avoid duplicate firing with All Pages. For stored consent, test the initial ready event/All Pages strategy separately. Do not blindly replay a rejected purchase or form event.
4. Use Preview/Tag Assistant, not Publish, until the matrix below passes. In Consent tab confirm default denied, state transitions and correct tag timing. Publish a named container version and document the former version for rollback.

## 3. Google Analytics 4 (GA4)
1. In analytics.google.com open Admin → Data streams → Web, select/create the correct stream and copy its G-... measurement ID. The plugin needs only the GTM ID, not the GA4 ID.
2. In GTM create one Google tag using the G-... ID and an All Pages trigger (or the Google-recommended initialization trigger when appropriate). Keep one page_view configuration; remove duplicate gtag, Site Kit or theme GA4 injection. Confirm DebugView and Realtime separately from the Tag Assistant firing indicator.
3. **Basic:** require additional consent analytics_storage for the Google tag, and confirm the first statistics grant on an already-open page produces one page_view. For mixed consent (e.g. marketing only and GTM already loaded), verify GA4 does not fire before statistics grant; if a tag does not fire after grant, add an appropriately filtered consent-update trigger with once-per-page firing, not an unconditional duplicate tag.
4. **Advanced:** use built-in Google consent checks for Google tags intentionally sending cookieless signals; do not remove checks on non-Google tags. Test denied state and no optional storage; separately verify accepted hits. A tag firing alone does not demonstrate ingestion; inspect the GA4 collect network request, stream ID, DebugView and Realtime. Review retention, Google Signals, user-provided data and advertising features deliberately; do not turn them on implicitly.

## 4. Google Ads and conversions
- Configure only necessary conversion/linker/remarketing tags, using the intended AW-... ID and conversion label, with real event triggers. In Basic require the applicable ad_storage, ad_user_data and ad_personalization consent; don't send statistics-only users advertising data. In Advanced evaluate the built-in Google consent behavior for each tag. Do not include an email/phone/user ID or enable enhanced conversions by default.
- In testing verify no duplicate conversion, no advertising storage before appropriate consent, no personalised advertising when denied, and consistent GTM consent states. Keep external pixels and custom HTML independently gated.

## 5. Meta Pixel (Facebook/Instagram)
1. In Meta Events Manager select/create the website data source/Pixel and obtain its numeric ID. Choose **either** direct plugin integration **or** GTM implementation, not both.
2. Direct: enter numeric ID in the plugin Meta Pixel field; remove Meta Pixel tags in GTM, theme, other WordPress plugins and auto-injection. The plugin initializes the pixel and PageView only after marketing consent; it does not implement Conversions API.
3. GTM alternative: leave the plugin Meta ID blank. Configure a reviewed Meta tag with marketing consent gate (data-layer boolean and appropriate additional consent checks); ensure it handles first grant and prior consent, fires once per page, and does not send unrelated/user-provided data. Do not add an unconditional noscript tracking pixel. Disable CAPI or coordinate it independently with consent server-side.
4. Test Events and browser Network: reject and analytics-only must not initiate Meta Pixel via the chosen integration; marketing grant should produce a single expected PageView. Check revocation, fresh navigation, ad blockers separately. Verify downstream event receipt, not just tag firing.

## 6. Embedded services and cookie inventory
- Static recognized YouTube, Spotify and other media embeds are held until functional consent. Review dynamically generated scripts, iframes, Google Fonts, reCAPTCHA, payment integrations and any unidentified provider manually; no universal scanner/blocker is promised.
- Start the bounded scan from the admin panel; review each category, provider, duration and purpose before publishing the policy. HTTP observations are not proof of JS storage, third-party cookies or lawful classification. Run browser storage/network tests as well. Never paste cookie values, visitor IDs or private diagnostics into GitHub.

## 7. Pre-production checklist
| Scenario | Expected from configured integrations |
|---|---|
| Fresh visit or reject, Basic | No Google/Meta requests from plugin, no optional cookies, optional embeds inert |
| Analytics only | GA4 eligible after grant; ads and Meta blocked; functional denied |
| Marketing only | Advertising eligible after grant; GA4 blocked in Basic; Meta PageView once if enabled |
| Functional only | Known media allowed; analytics and marketing denied |
| Accept all | Correct signals before tags, single page_view/Meta PageView |
| Add a grant without reload | Only newly authorized integration starts, no duplicates |
| Revoke a granted category | Consent update, known first-party cookie cleanup, safe reload; denied integrations inactive |
| Persisted choice/new page | Same category decisions, no extra duplicate tags |
| Advanced denied | Google may send cookieless signals; no optional cookies, Meta gated |
Check desktop/mobile, language fallback, preference reopening, keyboard accessibility, consent expiry/revision, page cache/CDN, script delay/minify exclusions for gdprcc-config and consent.js, and real GA4/Meta ingestion. Restore previous CMP/container and purge caches for rollback. A successful CI test is not a production-browser or legal certification.

## Official references
- [Google consent overview](https://developers.google.com/tag-platform/security/concepts/consent-mode)
- [Google consent implementation](https://developers.google.com/tag-platform/security/guides/consent)
- [Google Tag Manager](https://tagmanager.google.com/)
- [GA4](https://analytics.google.com/)
- [Meta Events Manager](https://business.facebook.com/events_manager2/)
- [WordPress third-party update hook](https://developer.wordpress.org/reference/hooks/update_plugins_hostname/)

## Updates and distribution
The display name is WP GDPR Cookie Consent; directory, text domain, settings, shortcodes and main file remain unchanged. The Update URI isolates the plugin from unrelated WordPress.org updates. While active, WordPress checks the canonical public manifest; disabled/missing/malformed metadata means no update. A newer qualified release must match the pinned ZIP path, PHP/WP requirements, SHA-256 and length before install. WordPress's own automatic-update preference controls installation; the plugin never turns it on. An inactive plugin may require manual update by ZIP. Download the approved public plugin ZIP from the central release page when the manifest is enabled. GPL-2.0-or-later applies to original code and assets; third-party terms remain applicable. The site-managed deployment must coordinate versions to avoid conflicting with its own FTP workflow; leave automatic WordPress updates off on managed sites unless explicitly coordinated.
