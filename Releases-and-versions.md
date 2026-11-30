# Releases and versions

Figures on this page are as of 0.10.0.

## Where versions come from

- Each change that alters what a running instance does carries a changeset. The release process turns changesets into a version bump and `apps/web/CHANGELOG.md`. All workspace packages share one version.
- Semantic versioning. A major version means an administrator must act. A minor version adds features and migrations that need nothing from you. A patch fixes bugs.
- A release is a tag `vX.Y.Z`. Only a tag publishes. Nothing publishes on a push to `main`.
- Maintainers decide when to release. See the roles in GOVERNANCE.md.

## What a tag publishes

- Container images for amd64 and arm64: `ghcr.io/open-okr/open-okr:<version>`. They are signed with cosign and come with an SPDX software bill of materials.
- The Helm chart at `oci://ghcr.io/open-okr/charts/openokr`.
- Floating tags `latest`, `X.Y` and `X`. A tag with a hyphen, such as `v0.4.0-rc.1`, is a prerelease and moves none of them.
- A GitHub release.

Pin an exact version in production.

## History

Releases so far: 0.1.0, 0.1.1, 0.1.2, 0.2.0, 0.3.0, 0.3.1, 0.4.0, 0.5.0, 0.6.0, 0.7.0, 0.8.0, 0.8.1, 0.9.0, 0.9.1 and 0.10.0. Version 0.1.2 is from 1 October 2026 and 0.10.0 is from 30 November 2026.

0.10.0 adds ten interface languages (Arabic reads right to left, and the translations are not yet reviewed by native speakers), limits KPI sharing and guest KPI visibility to shared KPIs, and adds an OKRI.io browser importer. Its migrations are additive. Compose and Helm run its data change on their own.

## Full details

- [apps/web/CHANGELOG.md](https://github.com/open-okr/open-okr/blob/main/apps/web/CHANGELOG.md)
- [docs/runbooks/upgrade.md](https://github.com/open-okr/open-okr/blob/main/docs/runbooks/upgrade.md)
- [docs/runbooks/release.md](https://github.com/open-okr/open-okr/blob/main/docs/runbooks/release.md)
- [.changeset/README.md](https://github.com/open-okr/open-okr/blob/main/.changeset/README.md)
- [GOVERNANCE.md](https://github.com/open-okr/open-okr/blob/main/GOVERNANCE.md)
