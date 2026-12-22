# Obiettivi catalogo distribuzione

| ID | Priorità | Obiettivo | Criteri |
|---|---|---|---|
| G-01 | P0 | Distribuire esclusivamente release autorizzate e qualificate | Identità, firma, hash SHA-256, dimensioni e manifest verificati; approvazione effettiva. |
| G-02 | P0 | Integrità e riservatezza | Nessun segreto, materiale privato o dato personale; nessuna modifica a release o policy fuori scope. |

Le regole operative sono in AGENTS.md. Questi obiettivi permanenti non autorizzano nuove pubblicazioni.

## LIC-G — Licenze e tutela del software
Priorità P1. Rendere esplicita la distinzione GPL-2.0-or-later per plugin WordPress e PolyForm Strict License 1.0.0 per altri software ove compatibile; README e LICENSE.md coerenti con le licenze specifiche dei prodotti, preservando diritti di terzi. Criteri operativi in AGENTS.md; non costituisce autorizzazione a pubblicare.

- G-03 (P0): Catalog projects at root, English public README and per-project documentation; use the canonical manifest, preserve historical APK download redirects, and retain compatibility paths only while installed clients need them. No unapproved products or source publication.


Public release titles and release descriptions must be in English. Use the canonical product display name followed by its version (for example, `Contact Sync 1.1.04`). Keep existing tag names, asset filenames, manifests, versions and license obligations unchanged when correcting display titles.

- WP GDPR Cookie Consent: preparatory project page and disabled WordPress update manifest at wp-gdpr-cookie-consent/updates.json. Independent WordPress schema and immutable ZIP tag wp-gdpr-cookie-consent-vX.Y.ZZ; stable technical folder gdpr-cookie-consent. Do not list as released in public catalog/index or enable updates until exact candidate ZIP, applicable GPL/source obligations, owner authorization and anonymous download/checksum/size verification are complete. No private source repository or site files copied here. English title WP GDPR Cookie Consent X.Y.ZZ.

- Owner approved GPL-2.0-or-later for original WordPress plugin code and explicit public ZIP distribution of WP GDPR Cookie Consent 1.0.24 only. Private source candidate 51117220232 passed PHP 8.0/8.3/8.4 and Node tests; approved ZIP contains 10 exact source-commit files, full GPL text, notices, no private config; SHA-256 5b100cc8e698c441989126f88b8f71224615e5132cc99a5794352882928c17d2, 58849 bytes. Publish exact ZIP with English title and verify public asset before activating manifest. General GPL grant is not approval to publish other packages. Real WordPress update installation will require a subsequent version and staging test; WordPress.org listing requires separate review.

## Repository language (LANG-G)

Maintain English repository content and progressively migrate existing documentation under the Repository Language Policy in AGENTS.md. Acceptance: new or revised repository content is in English unless a documented exception applies; behavior, localization, identifiers, licenses and third-party material remain intact.
