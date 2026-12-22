# Attività catalogo distribuzione

| ID | Priorità | Stato | Attività / evidenza | Dipendenze |
|---|---|---|---|---|
| DOC-SKILL | P2 | Completata | Registri documentali inizializzati; skill repository successivamente rimossa su richiesta. Nessun aggiornamento software. | — |

Nessuna nuova pubblicazione autorizzata da questo registro. Aggiungere solo attività esplicitamente approvate; applicare tutte le verifiche di AGENTS.md.

## Adeguamento licenze

| ID | Priorità | Stato | Attività / dipendenze |
|---|---|---|---|
| LIC-DOC | P1 | COMPLETATA (documenti) | Policy catalogo PolyForm Strict per materiale originale e scheda specifica Contact Sync; nessuna modifica a APK, tag, asset o manifest. |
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
