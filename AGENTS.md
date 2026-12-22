# AGENTS.md
- Canonical central public distribution repository for all approved software projects; source repositories retain independently chosen visibility. Do not copy private source/history/credentials/logs or real user data here.
- Use root updates.json as index and <slug>/updates.json per project by default. Register only explicitly authorized public-facing applications; disabled entries must have release:null. Do not enumerate private projects without permission.
- Use X.Y.ZZ software versioning, after 1.0.99 -> 1.1.00. Software changes increment version and align app metadata; catalog/documentation-only changes do not increment the software.
- Release tags <slug>-vX.Y.ZZ; asset names unique per app/version. Version code monotonically increases. Validate matching package/app ID, verified signer, SHA-256, byte length, approved distribution binary, licenses, privacy/security qualification and successful CI/device verification.
- Stage a draft, then only publish after explicit approval and verify actual public asset digest/size. Commit the canonical and any required compatibility manifests last, in one atomic compare-and-swap commit on main. Maintain the public project README download and history links in the same commit. Never change mandatory policy of other projects. Never reuse tags or replace existing approved APK assets. No automatic publication of debug, diagnostic, private or unqualified APKs. Do not publish a release or enable a manifest solely because a build passed.
- Client must verify download origin, digest, size, package identity, version and signer; preserve recovery/access to data. Default no telemetry, no client tokens, no server backend. Do not invent installation counts from downloads.
- Use least privilege for CI, restrict publishing to approved maintainers, no credential in source, mobile app or public metadata. Future projects adopt manifest contract by default where applicable, but no unrequested product code/visibility changes.


## Catalog presentation order

- Present product sections in the root `README.md` in descending order of the latest **published, non-draft GitHub Release** for each product (`published_at`), newest first. Show each product only once, regardless of earlier versions; do not sort by application version across products, folder name, commit time or manual addition order. Ignore drafts and unpublished candidates. For an exact timestamp tie, sort by product display name ascending for deterministic output.
- When publishing or updating a public product, verify release timestamps and place its README block in the correct chronological position without changing other products' manifests, assets, license or release metadata. Keep product-specific release history in its own README. Documentation-only reordering requires no application version increment, build or deployment.

## Continuity through Codex

- Maintain the four root records (`AGENTS.md`, `GOALS.md`, `TASKS.md`, `CHANGELOG.md`). The personal Codex skill, if available, is optional and does not replace repository instructions. In Cloud use `/goal` with approved objectives and activities; always respect project gates. No software increment, build or deployment for documentation-only changes.

### Licensing and intellectual property
- Standard for exclusively owned WordPress plugins: GPL-2.0-or-later. Do not impose PolyForm restrictions, commercial limitations or other additional constraints on GPL rights; comply with corresponding source obligations.
- Standard for other personal software (Android/desktop apps, standalone web applications and other non-WordPress products): PolyForm Strict License 1.0.0 where compatible, unless a specific different license applies. Original catalog material remains PolyForm Strict 1.0.0.
- Follow scope and exceptions in LICENSE.md; specify the license in the public README and product documentation. Preserve third-party licenses, attribution, rights and earlier grants. Keep source repositories private unless explicitly authorized and subject to applicable license obligations; public distribution only through approved channels. The GPL choice does not itself authorize publication of new packages.
- Before release: SBOM inventory of resolved dependencies and the actual package (including transitive and native components, assets, models and fonts); preserve licenses, attribution, any copyleft obligations and source offers; verify redistribution rights and service terms. Block new releases when incompatibility or missing evidence exists under current gates; record results and authorizations, and do not infer approval from a partial audit.
- Include full applicable license text, third-party notices and IT/EN information in README, packages and About section where applicable. Signing and obfuscation where compatible, testing and integrity verification. No changes to immutable releases or manifests without a new authorized cycle. Documentation-only changes: version unchanged.

## Repository migration
Contact Sync 1.1.04 prefers the canonical manifest; the owner confirmed the Pixel upgrade and confirmed there are no other installed clients. The duplicated legacy manifest/license is retired. Preserve the old repository name redirect for historical APK links; never recreate app-releases. Verify the canonical manifest and both anonymous APK URL variants. See RELEASING.md.


Public release titles and release descriptions must be in English. Use the canonical product display name followed by its version (for example, `Contact Sync 1.1.04`). Keep existing tag names, asset filenames, manifests, versions and license obligations unchanged when correcting display titles.

- WP GDPR Cookie Consent: preparatory project page and disabled WordPress update manifest at wp-gdpr-cookie-consent/updates.json. Independent WordPress schema and immutable ZIP tag wp-gdpr-cookie-consent-vX.Y.ZZ; stable technical folder gdpr-cookie-consent. Do not list as released in public catalog/index or enable updates until exact candidate ZIP, applicable GPL/source obligations, owner authorization and anonymous download/checksum/size verification are complete. No private source repository or site files copied here. English title WP GDPR Cookie Consent X.Y.ZZ.

- Owner approved GPL-2.0-or-later for original WordPress plugin code and explicit public ZIP distribution of WP GDPR Cookie Consent 1.0.24 only. Private source candidate 51117220232 passed PHP 8.0/8.3/8.4 and Node tests; approved ZIP contains 10 exact source-commit files, full GPL text, notices, no private config; SHA-256 5b100cc8e698c441989126f88b8f71224615e5132cc99a5794352882928c17d2, 58849 bytes. Publish exact ZIP with English title and verify public asset before activating manifest. General GPL grant is not approval to publish other packages. Real WordPress update installation will require a subsequent version and staging test; WordPress.org listing requires separate review.

- GPL/PUB-104 complete: owner authorized ZIP distribution under GPL-2.0-or-later. Private candidate run 51117220232 succeeded (all PHP/Node tests), site FTP run 51117225728 succeeded; 20 mirror files identical. Public release run 51117850844 passed, 1.0.24 ZIP 58849 bytes SHA-256 5b100cc8e698c441989126f88b8f71224615e5132cc99a5794352882928c17d2 verified anonymously; canonical manifest enabled. No other private source or plugin package published. Real WordPress upgrade to a subsequent version and WordPress.org listing review pending. Future releases require qualifying exact ZIP and publishing to public catalog; the one-time 1.0.24 publisher is not a standing automated approval.

## Repository Language Policy

- Use English for all repository content: README and technical documentation, project records, agent instructions, code comments, commit messages, issue titles and bodies, pull request titles and descriptions, and release titles, descriptions and notes.
- Preserve UI localization, translation files, identifiers and technical literals, official license texts, third-party content and notices, and bilingual Italian/English legal documentation. Do not change runtime behavior or translate external content that must remain unchanged.
- Conversations and operational reports addressed to Alessandro Sester remain in Italian.
- Progressively translate existing project documentation into English while preserving meaning, technical instructions and links. Documentation-only changes do not require a software version increment, build, deployment or new release.

- Owner explicitly approved public WP Dark Mode distribution. Qualified 1.3.15 candidate from source commit 0368c19f453c08e70ab128e1d5022c518f04a407; PHP 7.4/8.3/8.4 regression checks and FTP workflow 51183068454 succeeded. Review the allowlisted seven-file GPL ZIP and verify SHA-256 6d6b0a44861549202a162e0a84abffe7d6023a0c4b1e09c9f91c59abaa681e7f (29111 bytes) before enabling the manifest. Earlier installations need a one-time manual installation; real in-admin upgrade to a subsequent version remains pending.


- DM-012: Owner explicitly authorized WP Dark Mode 1.3.16 public GPL ZIP. Source CI and FTP run 51186220588 passed on PHP 7.4/8.3/8.4 with JS and rendered browser regression. Allowlisted nine-file ZIP, SHA-256 dc639c0c2cc73b8cbe54d1a16343c7526226e03d6e714b4117dce0e4f699399a, 37962 bytes. Publish and verify anonymous asset before replacing 1.3.15 manifest; real WordPress upgrade fixture pending.


- DM-012: 1.3.16 publication, anonymous ZIP verification, manifest activation and actual WordPress 1.3.15 → 1.3.16 upgrade in temporary WordPress 6.8 succeeded (51186684327); manual option retained.
- DM-013: 1.3.17 authorized follow-up; source CI/FTP run 51187371298 succeeded. Nine-file GPL ZIP SHA-256 2aabef8259c3ea4b26764abac96d95bd7dca92841986d43b637f64fd3a7b9fe9, 38216 bytes. Publish and verify before manifest activation; upgrade fixture pending.

## WordPress plugin icons

Every public WordPress plugin must have an original product-specific icon in PNG format at 128x128 and 256x256 pixels, with stable public HTTPS URLs in the distribution catalog. Include icon metadata in the native WordPress update response (`icons` keys `1x` and `2x`) and plugin information where supported. Verify anonymous image access, dimensions, licensing and actual update-screen rendering before qualifying a new release. Preserve existing immutable packages and update integrity checks.

- DM-014 / CC-038: owner authorized both public packages; source PHP/Node/browser tests and FTP verification passed (51191271206, 51191271331). Icon previews and canonical update manifests are part of the publication gate.

- DM-014 verification: source run 51191271206 passed PHP 7.4/8.3/8.4, JS, rendered browser and FTP byte verification. Public run 51191609655 passed anonymous ZIP/icon/manifest checks and native WordPress 1.3.17 -> 1.3.18 upgrade preserving manual CSS. Actual A Cold Winter administrator updated to 1.3.18 through WordPress, scanned 13/13 templates and saved/applied 73 rules automatically; 413 text checks, 94 insufficient contrast, 45 unknown backgrounds (not certified). About and Video titles verified light on dark; About screenshot confirms the original white logo on black and preserved hero image. Reloaded CSS preview matched frontend generated stylesheet length (9777 characters). Exact pre-reload preview differed, so do not claim byte-identical preview during the scan.

CC-038 verification: source run 51191271331 passed PHP 8.3/8.4, JS and FTP verification; standalone private candidate run 51191264060 passed. Public run 51191609655 confirmed 1.0.27 anonymous ZIP, icons, canonical manifest and real WordPress installation/plugin information. The legacy 1.0.24 channel remains pinned to avoid incompatible directory changes; canonical 1.0.26 can discover 1.0.27. Native upgrade from legacy is not claimed. A real subsequent update screen with icons requires the new updater already installed.

Public catalog blocks sorted by actual latest publication timestamps (Cookie Consent, Dark Mode, Contact Sync). Both original icons are GPL-2.0-or-later, 128 and 256 px and verified anonymously. No unrelated release changed.

- DM-015: WP Dark Mode 1.3.19 corrects the actual WordPress sanitizer interaction discovered during live one-click scan verification. Source CI and FTP run 51192621339 passed; public native upgrade and persisted scan verification required.

- DM-015 verified: source CI/FTP 51192621339 and public publication/native WordPress 1.3.18 -> 1.3.19 upgrade 51192904618 succeeded; actual WordPress AJAX persisted scan verified by independent option read and manual CSS retained. A Cold Winter upgraded natively with original 256x256 icon loaded in update screen; live scan completed 13/13, 73 rules, 413 checks, 94 low contrast and 45 unknown backgrounds, success acknowledged by verified-save endpoint. Final browser reload comparison interrupted; no claim of universal contrast. Continue improving residuals without overriding deliberate styling.
