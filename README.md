# App Releases

Official distribution catalog for software by Alessandro Sester. This repository contains only approved distribution artifacts and public update metadata. Development repositories remain independently public or private; registration is not authorization to distribute source code or binaries.

## Catalog

- [updates.json](updates.json): index of registered applications.
- [Contact Sync](apps/contact-sync/updates.json): active, stable channel 1.1.03.

Every application uses its own `apps/<slug>/updates.json` (schema version 1), independent version and prefixed release tags. No global latest release lookup. No credentials, source archives from private repositories, real-user data, models without redistribution rights, diagnostic artifacts or unpublished build logs. Counts are GitHub asset downloads, not active installations.

See [release procedure](RELEASING.md) and [schema](schema/updates.schema.json).

Original description: # app-releases
Official software releases and updates

## Licensing / Licenze

[Catalog license](LICENSE.md) · [Third-party notices](THIRD-PARTY-NOTICES.md) · [Contact Sync license / licenza](apps/contact-sync/LICENSE.md). Product-specific terms prevail for each artifact.
