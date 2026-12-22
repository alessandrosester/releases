# Istruzioni GitHub Copilot

Prima di qualsiasi intervento, consulta i quattro registri autorevoli alla radice del repository:

- [AGENTS.md](../AGENTS.md): regole operative, architettura, compatibilità, build, test e deploy. Leggi anche eventuali AGENTS.md più specifici nel percorso interessato.
- [GOALS.md](../GOALS.md): obiettivi, priorità e criteri di completamento.
- [TASKS.md](../TASKS.md): attività, stato e dipendenze.
- [CHANGELOG.md](../CHANGELOG.md): versioni, modifiche ed evidenze.

Applica le istruzioni dei registri al lavoro richiesto e aggiorna quelli pertinenti senza duplicarne i contenuti. Rispetta le autorizzazioni e i vincoli di pubblicazione del progetto: un obiettivo o un test riuscito non autorizza da solo un deploy. Non aggirare protezioni dei branch o verifiche richieste. Raggruppa modifiche compatibili; per soli aggiornamenti documentali mantieni invariata la versione ed evita build e deploy non necessari.

Se una skill o uno strumento specifico di Codex non è disponibile in Copilot, procedi usando i registri esistenti, senza ricreare la skill. Segnala separatamente risultati verificati, blocchi e collaudi ancora necessari.

Per licenze e pubblicazione seguire la sezione Licenze di AGENTS.md e lo scope dei documenti collegati; non modificare licenze di terze parti né inferire autorizzazioni.

- Follow the root-project layout and migration rules in AGENTS.md and RELEASING.md. Use the canonical Contact Sync manifest only; preserve historical APK redirects and verify canonical manifest and both APK URL variants before activating releases.


Public release titles and release descriptions must be in English. Use the canonical product display name followed by its version (for example, `Contact Sync 1.1.04`). Keep existing tag names, asset filenames, manifests, versions and license obligations unchanged when correcting display titles.

- WP GDPR Cookie Consent: preparatory project page and disabled WordPress update manifest at wp-gdpr-cookie-consent/updates.json. Independent WordPress schema and immutable ZIP tag wp-gdpr-cookie-consent-vX.Y.ZZ; stable technical folder gdpr-cookie-consent. Do not list as released in public catalog/index or enable updates until exact candidate ZIP, applicable GPL/source obligations, owner authorization and anonymous download/checksum/size verification are complete. No private source repository or site files copied here. English title WP GDPR Cookie Consent X.Y.ZZ.
