# Attività catalogo distribuzione

| ID | Priorità | Stato | Attività / evidenza | Dipendenze |
|---|---|---|---|---|
| DOC-SKILL | P2 | Completata | Registri documentali inizializzati; skill repository successivamente rimossa su richiesta. Nessun aggiornamento software. | — |

Nessuna nuova pubblicazione autorizzata da questo registro. Aggiungere solo attività esplicitamente approvate; applicare tutte le verifiche di AGENTS.md.

## Adeguamento licenze

| ID | Priorità | Stato | Attività / dipendenze |
|---|---|---|---|
| LIC-DOC | P1 | COMPLETATA (documenti) | Policy catalogo PolyForm Strict per materiale originale e scheda specifica Contact Sync; nessuna modifica a APK, tag, asset o manifest. |
| LIC-POLICY | P1 | COMPLETATA (documenti) | Distinzione GPL/PolyForm nel catalogo, LICENSE.md, AGENTS.md e istruzioni Copilot; licenze dei prodotti, avvisi terze parti, link, artefatti, tag, manifest e versioni invariati. | — |
| LIC-AUDIT | P1 | DA FARE | Verificare licenza e avvisi per ogni nuova release, includendo il testo nel pacchetto e negli allegati. Dipende dai pacchetti effettivi e dalla verifica delle licenze; nessuna approvazione implicita. |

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
