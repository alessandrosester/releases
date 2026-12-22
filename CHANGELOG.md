# Changelog catalogo distribuzione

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

## 2026-12-22 — Semplificazione testi licenza (documentazione)

- Licenza corrente riportata in forma sintetica, senza date o versioni nella dichiarazione; testo integrale e diritti di terzi invariati. Nessun aggiornamento software o manifest.

## 2026-12-22 — Adeguamento licenze (documentazione)

- Policy catalogo PolyForm Strict per materiale originale e scheda specifica Contact Sync; nessuna modifica a APK, tag, asset o manifest. Nessun incremento versione, modifica runtime o nuova pubblicazione software richiesta.

## 2026-12-22 — Correzione descrizione Contact Sync nel README (documentazione)

- Aggiornata la voce catalogo di Contact Sync nel `README.md` da "pilota, distribuzione disabilitata" ad attiva su canale stable 1.1.03, in coerenza con il manifest `apps/contact-sync/updates.json` e la release pubblicata. Nessuna modifica applicativa, manifest, versione software, build o deploy.

## 2026-12-18 — Rimozione skill dal repository (documentazione)

- Rimossa la copia della skill Codex dal repository su richiesta dell'utente; mantenuti i quattro registri principali e le regole del progetto. Nessuna modifica applicativa, build o deploy.



## 2026-12-18 — Skill Codex (documentazione, versione invariata)

- Aggiunta `.agents/skills/completa-progetto/SKILL.md`, disponibile in checkout locali e Cloud; documentato il richiamo e il rispetto di scope, gate e verifiche. Nessuna modifica runtime, release o pubblicazione software.

- WP GDPR Cookie Consent: preparatory project page and disabled WordPress update manifest at wp-gdpr-cookie-consent/updates.json. Independent WordPress schema and immutable ZIP tag wp-gdpr-cookie-consent-vX.Y.ZZ; stable technical folder gdpr-cookie-consent. Do not list as released in public catalog/index or enable updates until exact candidate ZIP, applicable GPL/source obligations, owner authorization and anonymous download/checksum/size verification are complete. No private source repository or site files copied here. English title WP GDPR Cookie Consent X.Y.ZZ.

- Owner approved GPL-2.0-or-later for original WordPress plugin code and explicit public ZIP distribution of WP GDPR Cookie Consent 1.0.24 only. Private source candidate 51117220232 passed PHP 8.0/8.3/8.4 and Node tests; approved ZIP contains 10 exact source-commit files, full GPL text, notices, no private config; SHA-256 5b100cc8e698c441989126f88b8f71224615e5132cc99a5794352882928c17d2, 58849 bytes. Publish exact ZIP with English title and verify public asset before activating manifest. General GPL grant is not approval to publish other packages. Real WordPress update installation will require a subsequent version and staging test; WordPress.org listing requires separate review.

- GPL/PUB-104 complete: owner authorized ZIP distribution under GPL-2.0-or-later. Private candidate run 51117220232 succeeded (all PHP/Node tests), site FTP run 51117225728 succeeded; 20 mirror files identical. Public release run 51117850844 passed, 1.0.24 ZIP 58849 bytes SHA-256 5b100cc8e698c441989126f88b8f71224615e5132cc99a5794352882928c17d2 verified anonymously; canonical manifest enabled. No other private source or plugin package published. Real WordPress upgrade to a subsequent version and WordPress.org listing review pending. Future releases require qualifying exact ZIP and publishing to public catalog; the one-time 1.0.24 publisher is not a standing automated approval.
