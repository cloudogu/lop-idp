# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]
### Changed
- [#23] Update helm dependencies and images:
  - ldap 2.6.15-5
  - usermgt 1.25.0-2 
    - ⚠️ this update introduces a new dependency on k8s-ces-control
    - ⚠️ using PATs and technical accounts requires enabling PATs in CAS
  - cas 8.0.5-3

## [v1.3.4] - 2026-12-03
### Security
- [#20] Fix Go CVEs by updating components:
  - ldap-mapper 1.6.2-12
  - k8s-auth-registration-operator 1.1.4

### Changed
- [#20] Update makefiles to v11.2.0 and build with Go 1.27.3

## [v1.3.3] - 2026-10-28
### Changed
- [#18] Update helm dependencies and images:
  - usermgt 1.23.1-2
  - cas 8.0.2-8
  - ldap 2.6.15-2
  - ldap-mapper 1.6.2-10
  - alpine/kubectl 1.37.1
  - busybox 1.37
  - cloudogu/dogu-additional-mounts-init 0.1.3

## [v1.3.2] - 2026-07-16
### Changed
- [#16] Update k8s-auth-registration-operator to v1.1.3

## [v1.3.1] - 2026-07-13
### Changed
- [#14] Update components:
  - Update cas to v7.3.7-3
  - Update usermgt to v1.22.1-2
  - Update k8s-auth-registration-operator to v1.1.2

## [v1.3.0] - 2026-07-08
### Added
- [#10] CES-dependency for `k8s-service-discovery` (`>=6.1.0-0`) to avoid silent 404s after upgrading to lop-idp 1.2.0. The sub-components `cas`, `usermgt`, and `ldap` now create Exposition CRs instead of Ingress resources; these are only translated into routes by k8s-service-discovery >= 6.1.0 with `exposition.discoverExpositionCR: true` set.

### Changed
- [#10] Documentation: clarified that `k8s-service-discovery` >= 6.1.0 with `exposition.discoverExpositionCR: true`, plus `k8s-exposition-crd`, must be installed/configured before upgrading to lop-idp 1.2.0 — otherwise the upgrade appears to succeed but all paths return 404.

## [v1.2.0] - 2026-06-26
### Added
- [#7] Component-Dependency for k8s-exposition-crd

### Changed
- [#7] Update components to use Exposition-CRs instead of ingress resources.
  - Update cas to v7.3.7-1
  - Update usermgt to v1.21.0-5
  - Update ldap to v2.6.13-1

## [v1.1.1] - 2026-05-12
### Fixed
- Update Images in values.yaml
- [#5] Update k8s-auth-registration-operator to v1.1.1.
  - This allows optional ports in generated CAS registered service ID patterns.

## [v1.1.0] - 2026-04-17
### Changed
- [#3] Update components with new label `k8s.cloudogu.com/backup-scope` to include necessary k8s ressources in the backup.
  - This enables lop-idp and its components to be backed up by the `k8s-backup-operator`.

## [v1.0.0] - 2026-04-15
### Added
- [#1] Initial release of `lop-idp` as an umbrella component for bundled identity provider services in the LOP.
  - Bundled deployment of `cas`, `ldap-mapper`, `ldap`, `usermgt`, and the `k8s-auth-registration-operator`.
  - Support for installations with internal LDAP, external LDAP, and migration of existing LDAP-Dogu data into the component-based setup.
