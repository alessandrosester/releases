# AGENTS.md
- Canonical central public distribution repository for all approved software projects; source repositories retain independently chosen visibility. Do not copy private source/history/credentials/logs or real user data here.
- Use root updates.json as index and <slug>/updates.json per project by default. Register only explicitly authorized public-facing applications; disabled entries must have release:null. Do not enumerate private projects without permission.
- Use X.Y.ZZ software versioning, after 1.0.99 -> 1.1.00. Software changes increment version and align app metadata; catalog/documentation-only changes do not increment the software.
- Release tags <slug>-vX.Y.ZZ; asset names unique per app/version. Version code monotonically increases. Validate matching package/app ID, verified signer, SHA-256, byte length, approved distribution binary, licenses, privacy/security qualification and successful CI/device verification.
- Stage a draft, then only publish after explicit approval and verify actual public asset digest/size. Commit the canonical and any required compatibility manifests last, in one atomic compare-and-swap commit on main. Maintain the public project README download and history links in the same commit. Never change mandatory policy of other projects. Never reuse tags or replace existing approved APK assets. No automatic publication of debug, diagnostic, private or unqualified APKs. Do not publish a release or enable a manifest solely because a build passed.
- Client must verify download origin, digest, size, package identity, version and signer; preserve recovery/access to data. Default no telemetry, no client tokens, no server backend. Do not invent installation counts from downloads.
- Use least privilege for CI, restrict publishing to approved maintainers, no credential in source, mobile app or public metadata. Future projects adopt manifest contract by default where applicable, but no unrequested product code/visibility changes.

## Continuità tramite Codex

- Mantieni i quattro registri alla radice (`AGENTS.md`, `GOALS.md`, `TASKS.md`, `CHANGELOG.md`). La skill personale Codex, se disponibile, è opzionale e non sostituisce le istruzioni del repository. In Cloud usa `/goal` con gli obiettivi e le attività approvate; rispettare sempre i gate del progetto. Nessun incremento software, build o deploy per modifiche solo documentali.

### Licenze e proprietà intellettuale
- Per il software personale di esclusiva titolarità di Alessandro Sester adottare PolyForm Strict 1.0.0, se compatibile con le licenze applicabili; seguire lo scope e le eccezioni in LICENSE.md. Non estendere il copyright alle opere altrui né revocare diritti già concessi. Repository sorgente privato salvo autorizzazione esplicita; distribuzione pubblica solo tramite canali approvati.
- Prima della release: inventario SBOM delle dipendenze risolte e del pacchetto effettivo (incluse transitive, native, asset, modelli e font); preservare licenze, attribuzioni, eventuali obblighi copyleft e offerta del sorgente; verificare diritti di redistribuzione e termini dei servizi. Bloccare nuovi rilasci in presenza di incompatibilità o evidenze mancanti secondo i gate vigenti; registrare esito e autorizzazioni, non inferire approvazione da un audit parziale.
- Includere testo integrale della licenza applicabile, avvisi terze parti e informativa IT/EN nel README, nei pacchetti e nella sezione Informazioni ove applicabile. Firma e offuscamento se compatibili, test e verifica integrità. Nessuna modifica alle release immutabili o ai manifest senza un nuovo ciclo autorizzato. Sole modifiche documentali: versione invariata.

## Repository migration
Contact Sync 1.1.04 prefers the canonical manifest; the owner confirmed the Pixel upgrade and confirmed there are no other installed clients. The duplicated legacy manifest/license is retired. Preserve the old repository name redirect for historical APK links; never recreate app-releases. Verify the canonical manifest and both anonymous APK URL variants. See RELEASING.md.


Public release titles and release descriptions must be in English. Use the canonical product display name followed by its version (for example, `Contact Sync 1.1.04`). Keep existing tag names, asset filenames, manifests, versions and license obligations unchanged when correcting display titles.

- WP GDPR Cookie Consent: preparatory project page and disabled WordPress update manifest at wp-gdpr-cookie-consent/updates.json. Independent WordPress schema and immutable ZIP tag wp-gdpr-cookie-consent-vX.Y.ZZ; stable technical folder gdpr-cookie-consent. Do not list as released in public catalog/index or enable updates until exact candidate ZIP, applicable GPL/source obligations, owner authorization and anonymous download/checksum/size verification are complete. No private source repository or site files copied here. English title WP GDPR Cookie Consent X.Y.ZZ.
