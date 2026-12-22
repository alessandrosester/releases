# Distribution catalog goals

| ID | Priority | Objective | Criteria |
|---|---|---|---|
| G-01 | P0 | Distribute only authorized and qualified releases | Verified identity, signature, SHA-256 hash, size and manifests; actual approval. |
| G-02 | P0 | Integrity and confidentiality | No secrets, private material or personal data; no out-of-scope release or policy changes. |

Operational rules are in AGENTS.md. These permanent objectives do not authorize new publications.

## LIC-G — Licensing and software protection
Priority P1. Explicitly distinguish GPL-2.0-or-later for WordPress plugins and PolyForm Strict License 1.0.0 for other software where compatible; README and LICENSE.md consistent with product-specific licenses, preserving third-party rights. Operational criteria in AGENTS.md; this does not authorize publication.

- G-03 (P0): Catalog projects at root, English public README and per-project documentation; use the canonical manifest, preserve historical APK download redirects, and retain compatibility paths only while installed clients need them. No unapproved products or source publication.


Public release titles and release descriptions must be in English. Use the canonical product display name followed by its version (for example, `Contact Sync 1.1.04`). Keep existing tag names, asset filenames, manifests, versions and license obligations unchanged when correcting display titles.

- WP GDPR Cookie Consent: preparatory project page and disabled WordPress update manifest at wp-gdpr-cookie-consent/updates.json. Independent WordPress schema and immutable ZIP tag wp-gdpr-cookie-consent-vX.Y.ZZ; stable technical folder gdpr-cookie-consent. Do not list as released in public catalog/index or enable updates until exact candidate ZIP, applicable GPL/source obligations, owner authorization and anonymous download/checksum/size verification are complete. No private source repository or site files copied here. English title WP GDPR Cookie Consent X.Y.ZZ.

- Owner approved GPL-2.0-or-later for original WordPress plugin code and explicit public ZIP distribution of WP GDPR Cookie Consent 1.0.24 only. Private source candidate 51117220232 passed PHP 8.0/8.3/8.4 and Node tests; approved ZIP contains 10 exact source-commit files, full GPL text, notices, no private config; SHA-256 5b100cc8e698c441989126f88b8f71224615e5132cc99a5794352882928c17d2, 58849 bytes. Publish exact ZIP with English title and verify public asset before activating manifest. General GPL grant is not approval to publish other packages. Real WordPress update installation will require a subsequent version and staging test; WordPress.org listing requires separate review.

## Repository language (LANG-G)

Maintain English repository content and progressively migrate existing documentation under the Repository Language Policy in AGENTS.md. Acceptance: new or revised repository content is in English unless a documented exception applies; behavior, localization, identifiers, licenses and third-party material remain intact.

- WP Dark Mode: qualified public GPL ZIP, per-plugin manifest and in-admin update test.

- G-04 (P2): Keep the root public product catalog ordered by the latest published release date (newest first), one block per product; see `AGENTS.md` for tie-breaking and publication rules.


- DM-012: Owner explicitly authorized WP Dark Mode 1.3.16 public GPL ZIP. Source CI and FTP run 51186220588 passed on PHP 7.4/8.3/8.4 with JS and rendered browser regression. Allowlisted nine-file ZIP, SHA-256 dc639c0c2cc73b8cbe54d1a16343c7526226e03d6e714b4117dce0e4f699399a, 37962 bytes. Publish and verify anonymous asset before replacing 1.3.15 manifest; real WordPress upgrade fixture pending.


- DM-012: 1.3.16 publication, anonymous ZIP verification, manifest activation and actual WordPress 1.3.15 → 1.3.16 upgrade in temporary WordPress 6.8 succeeded (51186684327); manual option retained.
- DM-013: 1.3.17 authorized follow-up; source CI/FTP run 51187371298 succeeded. Nine-file GPL ZIP SHA-256 2aabef8259c3ea4b26764abac96d95bd7dca92841986d43b637f64fd3a7b9fe9, 38216 bytes. Publish and verify before manifest activation; upgrade fixture pending.

- DM-014 / CC-038: deliver automatic dark CSS save and product-specific WordPress update icons; verify public packages and native upgrade.

- DM-014 verification: source run 51191271206 passed PHP 7.4/8.3/8.4, JS, rendered browser and FTP byte verification. Public run 51191609655 passed anonymous ZIP/icon/manifest checks and native WordPress 1.3.17 -> 1.3.18 upgrade preserving manual CSS. Actual A Cold Winter administrator updated to 1.3.18 through WordPress, scanned 13/13 templates and saved/applied 73 rules automatically; 413 text checks, 94 insufficient contrast, 45 unknown backgrounds (not certified). About and Video titles verified light on dark; About screenshot confirms the original white logo on black and preserved hero image. Reloaded CSS preview matched frontend generated stylesheet length (9777 characters). Exact pre-reload preview differed, so do not claim byte-identical preview during the scan.

CC-038 verification: source run 51191271331 passed PHP 8.3/8.4, JS and FTP verification; standalone private candidate run 51191264060 passed. Public run 51191609655 confirmed 1.0.27 anonymous ZIP, icons, canonical manifest and real WordPress installation/plugin information. The legacy 1.0.24 channel remains pinned to avoid incompatible directory changes; canonical 1.0.26 can discover 1.0.27. Native upgrade from legacy is not claimed. A real subsequent update screen with icons requires the new updater already installed.

Public catalog blocks sorted by actual latest publication timestamps (Cookie Consent, Dark Mode, Contact Sync). Both original icons are GPL-2.0-or-later, 128 and 256 px and verified anonymously. No unrelated release changed.

- DM-015: WP Dark Mode 1.3.19 corrects the actual WordPress sanitizer interaction discovered during live one-click scan verification. Source CI and FTP run 51192621339 passed; public native upgrade and persisted scan verification required.

- DM-015 verified: source CI/FTP 51192621339 and public publication/native WordPress 1.3.18 -> 1.3.19 upgrade 51192904618 succeeded; actual WordPress AJAX persisted scan verified by independent option read and manual CSS retained. A Cold Winter upgraded natively with original 256x256 icon loaded in update screen; live scan completed 13/13, 73 rules, 413 checks, 94 low contrast and 45 unknown backgrounds, success acknowledged by verified-save endpoint. Final browser reload comparison interrupted; no claim of universal contrast. Continue improving residuals without overriding deliberate styling.
