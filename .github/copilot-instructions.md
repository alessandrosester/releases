# GitHub Copilot Instructions

Before making changes, consult the four authoritative records at the repository root:

- [AGENTS.md](../AGENTS.md): operational rules, architecture, compatibility, builds, tests and deployment. Also read any more specific AGENTS.md files along the affected path.
- [GOALS.md](../GOALS.md): objectives, priorities and completion criteria.
- [TASKS.md](../TASKS.md): activities, status and dependencies.
- [CHANGELOG.md](../CHANGELOG.md): versions, changes and evidence.

Apply the records to the requested work and update those relevant without duplicating their contents. Respect project authorizations and publication constraints: an objective or successful test alone does not authorize deployment. Do not bypass branch protections or required checks. Group compatible changes; keep the version unchanged for documentation-only updates and avoid unnecessary builds and deployments.

If a Codex-specific skill or tool is unavailable in Copilot, use the existing records without recreating the skill. Report verified results, blockers and outstanding tests separately.

For licenses and publication, follow the licensing section of [AGENTS.md](../AGENTS.md) and [LICENSE.md](../LICENSE.md): GPL-2.0-or-later for WordPress plugins; PolyForm Strict License 1.0.0 for other software where compatible. Preserve third-party licenses, do not impose PolyForm restrictions on GPL code and do not infer publication authorization.

- Follow the root-project layout and migration rules in AGENTS.md and RELEASING.md. Use the canonical Contact Sync manifest only; preserve historical APK redirects and verify canonical manifest and both APK URL variants before activating releases.


Public release titles and release descriptions must be in English. Use the canonical product display name followed by its version (for example, `Contact Sync 1.1.04`). Keep existing tag names, asset filenames, manifests, versions and license obligations unchanged when correcting display titles.

- WP GDPR Cookie Consent: preparatory project page and disabled WordPress update manifest at wp-gdpr-cookie-consent/updates.json. Independent WordPress schema and immutable ZIP tag wp-gdpr-cookie-consent-vX.Y.ZZ; stable technical folder gdpr-cookie-consent. Do not list as released in public catalog/index or enable updates until exact candidate ZIP, applicable GPL/source obligations, owner authorization and anonymous download/checksum/size verification are complete. No private source repository or site files copied here. English title WP GDPR Cookie Consent X.Y.ZZ.

- Owner approved GPL-2.0-or-later for original WordPress plugin code and explicit public ZIP distribution of WP GDPR Cookie Consent 1.0.24 only. Private source candidate 51117220232 passed PHP 8.0/8.3/8.4 and Node tests; approved ZIP contains 10 exact source-commit files, full GPL text, notices, no private config; SHA-256 5b100cc8e698c441989126f88b8f71224615e5132cc99a5794352882928c17d2, 58849 bytes. Publish exact ZIP with English title and verify public asset before activating manifest. General GPL grant is not approval to publish other packages. Real WordPress update installation will require a subsequent version and staging test; WordPress.org listing requires separate review.

- Follow the [Repository Language Policy](../AGENTS.md#repository-language-policy) for all repository work; use English and preserve the documented exceptions. Conversations and reports addressed to Alessandro Sester remain in Italian.

- WP Dark Mode follows the canonical release and per-product manifest rules; the one-time 1.3.15 publisher is not standing approval.

- Follow `AGENTS.md` catalog presentation order: in the root README, place one block per product by latest published GitHub Release `published_at` descending, excluding drafts. Recheck order whenever adding or updating a public release; documentation-only reordering has no software release or build.
