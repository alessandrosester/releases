# Distribution catalog tasks

| ID | Priority | Status | Activity / evidence | Dependencies |
|---|---|---|---|---|
| DOC-SKILL | P2 | Completed | Documentation records initialized; repository skill subsequently removed on request. No software update. | — |

This record does not authorize new publications. Add only explicitly approved activities; apply all AGENTS.md checks.

## Licensing alignment

| ID | Priority | Status | Activity / dependencies |
|---|---|---|---|
| LIC-DOC | P1 | COMPLETED (documentation) | PolyForm Strict catalog policy for original material and specific Contact Sync page; no APK, tag, asset or manifest changes. |
| LIC-POLICY | P1 | COMPLETED (documentation) | GPL/PolyForm distinction in catalog, LICENSE.md, AGENTS.md and Copilot instructions; product licenses, third-party notices, links, artifacts, tags, manifests and versions unchanged. | — |
| LIC-AUDIT | P1 | TODO | Verify license and notices for every new release, including the text in packages and attachments. Depends on actual packages and license verification; no implicit approval. |

| MIG-01 | P0 | Complete (owner confirmed Pixel upgrade) | Root Contact Sync catalog and compatibility manifest, rename and anonymous endpoint verification; update publisher and app with new/legacy URL support. Legacy path retired after owner confirmation. |

- MIG-01: Rename and browser checks of both manifest endpoints completed; anonymous full APK size and SHA-256 verified for both URLs by successful GitHub Actions run 51103200704; historical milestone; superseded by successful 1.1.04 publication and owner-confirmed upgrade.

- TITLE-EN: Enforce English public release title and description conventions; correct existing titles only, without modifying release assets or tags.

- TITLE-EN complete: title-only workflow 51107958523 succeeded; 1.1.01–1.1.03 renamed and the empty 1.1.00 draft preserved. Tag/asset/draft checks passed. Verify English title on each catalog update.

- MIG-01 / TITLE-EN: public verification run 51108488620 passed both anonymous manifest and APK size/SHA-256 checks and English title. The 1.1.04 candidate failed standing scope due to npm version drift; corrective source run 51107958502 is pending. Historical pre-publication hold, superseded by successful 1.1.04.

- MIG-01: 1.1.04 publication and both manifest/APK endpoint integrity checks completed in source run 51107958502; matching versionCode/minimumVersionCode 10104 and SHA-256 verified. Owner subsequently confirmed Pixel upgrade and sole usage; legacy manifest and duplicate license may be retired. LIC-AUDIT completed for this release only.

- MIG-02 (P0): Retire duplicated compatibility files and use canonical-only publication; maintain anonymous historical APK redirects. Local schema and release metadata checks passed; public CI verification of cleanup required; no software version change.

- Cleanup verification complete: public GitHub Actions run 51112740080 passed canonical manifest, release title/asset metadata, full anonymous SHA-256/size checks on canonical and redirected APK URLs; legacy directory absent. Existing 1.1.04 release assets and canonical manifest unchanged. Owner-reported device upgrade; no new APK build or version increment. Private publisher simulated locally, no live 1.1.05 publication.

- WP GDPR Cookie Consent: preparatory project page and disabled WordPress update manifest at wp-gdpr-cookie-consent/updates.json. Independent WordPress schema and immutable ZIP tag wp-gdpr-cookie-consent-vX.Y.ZZ; stable technical folder gdpr-cookie-consent. Do not list as released in public catalog/index or enable updates until exact candidate ZIP, applicable GPL/source obligations, owner authorization and anonymous download/checksum/size verification are complete. No private source repository or site files copied here. English title WP GDPR Cookie Consent X.Y.ZZ.

- Owner approved GPL-2.0-or-later for original WordPress plugin code and explicit public ZIP distribution of WP GDPR Cookie Consent 1.0.24 only. Private source candidate 51117220232 passed PHP 8.0/8.3/8.4 and Node tests; approved ZIP contains 10 exact source-commit files, full GPL text, notices, no private config; SHA-256 5b100cc8e698c441989126f88b8f71224615e5132cc99a5794352882928c17d2, 58849 bytes. Publish exact ZIP with English title and verify public asset before activating manifest. General GPL grant is not approval to publish other packages. Real WordPress update installation will require a subsequent version and staging test; WordPress.org listing requires separate review.

- GPL/PUB-104 complete: owner authorized ZIP distribution under GPL-2.0-or-later. Private candidate run 51117220232 succeeded (all PHP/Node tests), site FTP run 51117225728 succeeded; 20 mirror files identical. Public release run 51117850844 passed, 1.0.24 ZIP 58849 bytes SHA-256 5b100cc8e698c441989126f88b8f71224615e5132cc99a5794352882928c17d2 verified anonymously; canonical manifest enabled. No other private source or plugin package published. Real WordPress upgrade to a subsequent version and WordPress.org listing review pending. Future releases require qualifying exact ZIP and publishing to public catalog; the one-time 1.0.24 publisher is not a standing automated approval.

## Repository language

| ID | Priority | Status | Activity / dependencies |
|---|---|---|---|
| LANG-20261222 | High | Implemented (documentation) | Establish the Repository Language Policy and link it from repository-level Copilot instructions. No software changes or publication. |
| LANG-MIGRATION | Normal | Ongoing | Progressively translate existing documentation when touched; depends on preservation of technical meaning, localization, licenses and third-party content. |

- LANG-COPILOT-20261222: Repository-level Copilot instructions translated into English; remaining legacy documentation migration stays open. Documentation only.

- WP Dark Mode 1.3.15: candidate qualification and FTP passed; public publication workflow and real upgrade verification pending.

- DM-011: WP Dark Mode 1.3.15 completed PHP 7.4/8.3/8.4 and JS regression checks plus FTP verification (51183068454). Public GPL ZIP and anonymous checksum/size verification succeeded (51183331189); canonical manifest enabled. A Cold Winter 1.3.13 requires one manual installation of 1.3.15 before future native updates; actual WordPress upgrade to a subsequent release remains untested.

- CATALOG-ORDER-20261222 (P2): Documentation-only update. Root product blocks sorted by latest published GitHub release timestamp: WP Dark Mode 1.3.15 (22:12:34 UTC), WP GDPR Cookie Consent 1.0.24 (17:04:39 UTC), Contact Sync 1.1.04 (16:27:48 UTC). Canonical ordering rule recorded in AGENTS.md; no binaries, version codes or update manifests changed.


- DM-012: Owner explicitly authorized WP Dark Mode 1.3.16 public GPL ZIP. Source CI and FTP run 51186220588 passed on PHP 7.4/8.3/8.4 with JS and rendered browser regression. Allowlisted nine-file ZIP, SHA-256 dc639c0c2cc73b8cbe54d1a16343c7526226e03d6e714b4117dce0e4f699399a, 37962 bytes. Publish and verify anonymous asset before replacing 1.3.15 manifest; real WordPress upgrade fixture pending.


- DM-012: 1.3.16 publication, anonymous ZIP verification, manifest activation and actual WordPress 1.3.15 → 1.3.16 upgrade in temporary WordPress 6.8 succeeded (51186684327); manual option retained.
- DM-013: 1.3.17 authorized follow-up; source CI/FTP run 51187371298 succeeded. Nine-file GPL ZIP SHA-256 2aabef8259c3ea4b26764abac96d95bd7dca92841986d43b637f64fd3a7b9fe9, 38216 bytes. Publish and verify before manifest activation; upgrade fixture pending.


- DM-012/DM-013 verification: 1.3.16 CI/FTP run 51186220588; public ZIP and native WordPress 1.3.15→1.3.16 upgrade run 51186684327 succeeded. 1.3.17 CI/FTP run 51187371298; public ZIP (38216 bytes, SHA-256 2aabef8259c3ea4b26764abac96d95bd7dca92841986d43b637f64fd3a7b9fe9), canonical manifest and native WordPress 1.3.16→1.3.17 upgrade run 51187641038 succeeded. Live settings served scanner.js?ver=1.3.17; both scans completed 14/14 viewport samples with 148 candidate declarations, 2681 text checks, 714 below 4.5:1 and 184 unknown backgrounds. Grouped preview decreased from 2218868 to 230511 characters (17 groups). No production scan settings saved; contrast remediation and JS-only/interactive visual coverage remain open. No accessibility certification.

- DM-014 / CC-038: source CI and FTP verified; public publication and native upgrade workflow pending.

- DM-014 verification: source run 51191271206 passed PHP 7.4/8.3/8.4, JS, rendered browser and FTP byte verification. Public run 51191609655 passed anonymous ZIP/icon/manifest checks and native WordPress 1.3.17 -> 1.3.18 upgrade preserving manual CSS. Actual A Cold Winter administrator updated to 1.3.18 through WordPress, scanned 13/13 templates and saved/applied 73 rules automatically; 413 text checks, 94 insufficient contrast, 45 unknown backgrounds (not certified). About and Video titles verified light on dark; About screenshot confirms the original white logo on black and preserved hero image. Reloaded CSS preview matched frontend generated stylesheet length (9777 characters). Exact pre-reload preview differed, so do not claim byte-identical preview during the scan.

CC-038 verification: source run 51191271331 passed PHP 8.3/8.4, JS and FTP verification; standalone private candidate run 51191264060 passed. Public run 51191609655 confirmed 1.0.27 anonymous ZIP, icons, canonical manifest and real WordPress installation/plugin information. The legacy 1.0.24 channel remains pinned to avoid incompatible directory changes; canonical 1.0.26 can discover 1.0.27. Native upgrade from legacy is not claimed. A real subsequent update screen with icons requires the new updater already installed.

Public catalog blocks sorted by actual latest publication timestamps (Cookie Consent, Dark Mode, Contact Sync). Both original icons are GPL-2.0-or-later, 128 and 256 px and verified anonymously. No unrelated release changed.

- DM-015: WP Dark Mode 1.3.19 corrects the actual WordPress sanitizer interaction discovered during live one-click scan verification. Source CI and FTP run 51192621339 passed; public native upgrade and persisted scan verification required.

- DM-015 verified: source CI/FTP 51192621339 and public publication/native WordPress 1.3.18 -> 1.3.19 upgrade 51192904618 succeeded; actual WordPress AJAX persisted scan verified by independent option read and manual CSS retained. A Cold Winter upgraded natively with original 256x256 icon loaded in update screen; live scan completed 13/13, 73 rules, 413 checks, 94 low contrast and 45 unknown backgrounds, success acknowledged by verified-save endpoint. Final browser reload comparison interrupted; no claim of universal contrast. Continue improving residuals without overriding deliberate styling.
