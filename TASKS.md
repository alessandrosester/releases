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

| MIG-01 | P0 | In progress (APK 1.1.04 pending) | Root Contact Sync catalog and compatibility manifest, rename and anonymous endpoint verification; update publisher and app with new/legacy URL support. No old path deletion. |

- MIG-01: Rename and browser checks of both manifest endpoints completed; anonymous full APK size and SHA-256 verified for both URLs by successful GitHub Actions run 51103200704; real-device upgrade and 1.1.04 release pipeline remain pending.

- TITLE-EN: Enforce English public release title and description conventions; correct existing titles only, without modifying release assets or tags.

- TITLE-EN complete: title-only workflow 51107958523 succeeded; 1.1.01–1.1.03 renamed and the empty 1.1.00 draft preserved. Tag/asset/draft checks passed. Verify English title on each catalog update.

- MIG-01 / TITLE-EN: public verification run 51108488620 passed both anonymous manifest and APK size/SHA-256 checks and English title. The 1.1.04 candidate failed standing scope due to npm version drift; corrective source run 51107958502 is pending. Keep 1.1.03 active and both manifest paths intact until qualified publication.

- MIG-01: 1.1.04 publication and both manifest/APK endpoint integrity checks completed in source run 51107958502; matching versionCode/minimumVersionCode 10104 and SHA-256 verified. Keep legacy path; physical Pixel upgrade remains pending. LIC-AUDIT completed for this release only.
