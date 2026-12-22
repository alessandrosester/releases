# Distribution catalog changelog

## 2026-12-22 — Public catalog ordering (documentation only)

- Sort root README product sections by their latest published GitHub Release timestamp, newest first: WP Dark Mode, WP GDPR Cookie Consent, Contact Sync. Make this a permanent repository rule for subsequent publications. No application version, update manifest, artifact or software deployment changed.

## 2026-12-22 — English catalog records (documentation only)

- Translate the catalog operational instructions, goals, tasks and changelog into English. Product licenses, release assets, manifests and versions unchanged.

## 2026-12-22 — English Copilot instructions (documentation only)

- Translate existing repository-level Copilot instructions into English, preserving technical rules and publication gates. No software changes.

## 2026-12-22 — Repository language policy (documentation only)

- Establish the English-language repository policy and align project instructions and records. No software version, build, deployment or release change.


## 2026-12-22 — Catalog licensing policy clarification (documentation only)

- Clarify GPL-2.0-or-later for WordPress plugins and PolyForm Strict License 1.0.0 for other software where compatible; preserve product-specific licensing, third-party notices and existing links. Align catalog README, LICENSE.md, AGENTS.md, Copilot instructions and project records. No software version, release, asset, manifest, build or deployment change.

## 2026-12-22 — Retire Contact Sync compatibility manifest

- Owner confirmed Pixel 1.1.04 upgrade and sole installation. Remove duplicate manifest/license, tighten canonical schema and verify canonical manifest plus historical APK redirect. Existing released APK, canonical manifest, signing identity, licenses and versions unchanged.

## 2026-12-22 — Contact Sync 1.1.04 publication verified

- Stable source pipeline 51107958502 passed build, tests, signing, standing-scope and notice checks; published `Contact Sync 1.1.04`. Both canonical and legacy manifest entries have versionCode/minimumVersionCode 10104, size 206614116 and SHA-256 `762c24e524779df92951e51acf03e1e7a2ec811dad7520cc819a0acda669dec5`. Both anonymous APK downloads passed full checksum. No new version for documentation updates. Real Pixel upgrade awaits device verification; keep legacy manifesto.

## 2026-12-22 — English release naming

- Specify English release display titles and descriptions. Existing names normalized to Contact Sync 1.1.01–1.1.03; title-only CI verified existing tags, assets and draft states. Add release title validation to public verification workflow; run 51108488620 passed English title and anonymous old/new manifest and APK checks on 1.1.03. No software version, asset or manifest change.

## 2026-12-22 — Catalog layout migration

- Root project directory and English catalog/individual documentation; preserve the old manifest and license. No changes to existing APK assets, version or minimum-version policy. Repository renamed to releases. Both the legacy and new raw endpoints returned the 1.1.03 manifest after renaming; anonymous full APK size and SHA-256 both passed in GitHub Actions run 51103200704. Physical device verification and Contact Sync 1.1.04 publication remain pending.

## 2026-12-22 — License text simplification (documentation)

- Current license stated concisely, without dates or versions in the statement; full text and third-party rights unchanged. No software or manifest update.

## 2026-12-22 — Licensing alignment (documentation)

- PolyForm Strict catalog policy for original material and specific Contact Sync page; no changes to APK, tags, assets or manifests. No version increment, runtime change or new software publication required.

## 2026-12-22 — Contact Sync README description correction (documentation)

- Updated the Contact Sync entry in `README.md` from "pilot, distribution disabled" to an active stable 1.1.03 channel, consistent with the `apps/contact-sync/updates.json` manifest and published release. No application, manifest, software version, build or deployment changes.

## 2026-12-18 — Repository skill removal (documentation)

- Removed the copy of the Codex skill from the repository at the user's request; retained the four main records and project rules. No application, build or deployment changes.



## 2026-12-18 — Codex skill (documentation, version unchanged)

- Added `.agents/skills/completa-progetto/SKILL.md`, available in local and Cloud checkouts; documented invocation and adherence to scope, gates and checks. No runtime change, release or software publication.

- WP GDPR Cookie Consent: preparatory project page and disabled WordPress update manifest at wp-gdpr-cookie-consent/updates.json. Independent WordPress schema and immutable ZIP tag wp-gdpr-cookie-consent-vX.Y.ZZ; stable technical folder gdpr-cookie-consent. Do not list as released in public catalog/index or enable updates until exact candidate ZIP, applicable GPL/source obligations, owner authorization and anonymous download/checksum/size verification are complete. No private source repository or site files copied here. English title WP GDPR Cookie Consent X.Y.ZZ.

- Owner approved GPL-2.0-or-later for original WordPress plugin code and explicit public ZIP distribution of WP GDPR Cookie Consent 1.0.24 only. Private source candidate 51117220232 passed PHP 8.0/8.3/8.4 and Node tests; approved ZIP contains 10 exact source-commit files, full GPL text, notices, no private config; SHA-256 5b100cc8e698c441989126f88b8f71224615e5132cc99a5794352882928c17d2, 58849 bytes. Publish exact ZIP with English title and verify public asset before activating manifest. General GPL grant is not approval to publish other packages. Real WordPress update installation will require a subsequent version and staging test; WordPress.org listing requires separate review.

- GPL/PUB-104 complete: owner authorized ZIP distribution under GPL-2.0-or-later. Private candidate run 51117220232 succeeded (all PHP/Node tests), site FTP run 51117225728 succeeded; 20 mirror files identical. Public release run 51117850844 passed, 1.0.24 ZIP 58849 bytes SHA-256 5b100cc8e698c441989126f88b8f71224615e5132cc99a5794352882928c17d2 verified anonymously; canonical manifest enabled. No other private source or plugin package published. Real WordPress upgrade to a subsequent version and WordPress.org listing review pending. Future releases require qualifying exact ZIP and publishing to public catalog; the one-time 1.0.24 publisher is not a standing automated approval.

- Prepare approved WP Dark Mode 1.3.15 GPL ZIP and isolated canonical update manifest; publication verification pending.

- DM-011: WP Dark Mode 1.3.15 completed PHP 7.4/8.3/8.4 and JS regression checks plus FTP verification (51183068454). Public GPL ZIP and anonymous checksum/size verification succeeded (51183331189); canonical manifest enabled. A Cold Winter 1.3.13 requires one manual installation of 1.3.15 before future native updates; actual WordPress upgrade to a subsequent release remains untested.


- DM-012: Owner explicitly authorized WP Dark Mode 1.3.16 public GPL ZIP. Source CI and FTP run 51186220588 passed on PHP 7.4/8.3/8.4 with JS and rendered browser regression. Allowlisted nine-file ZIP, SHA-256 dc639c0c2cc73b8cbe54d1a16343c7526226e03d6e714b4117dce0e4f699399a, 37962 bytes. Publish and verify anonymous asset before replacing 1.3.15 manifest; real WordPress upgrade fixture pending.


- DM-012: 1.3.16 publication, anonymous ZIP verification, manifest activation and actual WordPress 1.3.15 → 1.3.16 upgrade in temporary WordPress 6.8 succeeded (51186684327); manual option retained.
- DM-013: 1.3.17 authorized follow-up; source CI/FTP run 51187371298 succeeded. Nine-file GPL ZIP SHA-256 2aabef8259c3ea4b26764abac96d95bd7dca92841986d43b637f64fd3a7b9fe9, 38216 bytes. Publish and verify before manifest activation; upgrade fixture pending.


- DM-012/DM-013 verification: 1.3.16 CI/FTP run 51186220588; public ZIP and native WordPress 1.3.15→1.3.16 upgrade run 51186684327 succeeded. 1.3.17 CI/FTP run 51187371298; public ZIP (38216 bytes, SHA-256 2aabef8259c3ea4b26764abac96d95bd7dca92841986d43b637f64fd3a7b9fe9), canonical manifest and native WordPress 1.3.16→1.3.17 upgrade run 51187641038 succeeded. Live settings served scanner.js?ver=1.3.17; both scans completed 14/14 viewport samples with 148 candidate declarations, 2681 text checks, 714 below 4.5:1 and 184 unknown backgrounds. Grouped preview decreased from 2218868 to 230511 characters (17 groups). No production scan settings saved; contrast remediation and JS-only/interactive visual coverage remain open. No accessibility certification.

- WP Dark Mode 1.3.18 and WP GDPR Cookie Consent 1.0.27: qualified source CI and FTP; owner-approved staged public distribution with original icons and verified update metadata.

- DM-014 verification: source run 51191271206 passed PHP 7.4/8.3/8.4, JS, rendered browser and FTP byte verification. Public run 51191609655 passed anonymous ZIP/icon/manifest checks and native WordPress 1.3.17 -> 1.3.18 upgrade preserving manual CSS. Actual A Cold Winter administrator updated to 1.3.18 through WordPress, scanned 13/13 templates and saved/applied 73 rules automatically; 413 text checks, 94 insufficient contrast, 45 unknown backgrounds (not certified). About and Video titles verified light on dark; About screenshot confirms the original white logo on black and preserved hero image. Reloaded CSS preview matched frontend generated stylesheet length (9777 characters). Exact pre-reload preview differed, so do not claim byte-identical preview during the scan.

CC-038 verification: source run 51191271331 passed PHP 8.3/8.4, JS and FTP verification; standalone private candidate run 51191264060 passed. Public run 51191609655 confirmed 1.0.27 anonymous ZIP, icons, canonical manifest and real WordPress installation/plugin information. The legacy 1.0.24 channel remains pinned to avoid incompatible directory changes; canonical 1.0.26 can discover 1.0.27. Native upgrade from legacy is not claimed. A real subsequent update screen with icons requires the new updater already installed.

Public catalog blocks sorted by actual latest publication timestamps (Cookie Consent, Dark Mode, Contact Sync). Both original icons are GPL-2.0-or-later, 128 and 256 px and verified anonymously. No unrelated release changed.

- DM-015: WP Dark Mode 1.3.19 corrects the actual WordPress sanitizer interaction discovered during live one-click scan verification. Source CI and FTP run 51192621339 passed; public native upgrade and persisted scan verification required.

- DM-015 verified: source CI/FTP 51192621339 and public publication/native WordPress 1.3.18 -> 1.3.19 upgrade 51192904618 succeeded; actual WordPress AJAX persisted scan verified by independent option read and manual CSS retained. A Cold Winter upgraded natively with original 256x256 icon loaded in update screen; live scan completed 13/13, 73 rules, 413 checks, 94 low contrast and 45 unknown backgrounds, success acknowledged by verified-save endpoint. Final browser reload comparison interrupted; no claim of universal contrast. Continue improving residuals without overriding deliberate styling.
