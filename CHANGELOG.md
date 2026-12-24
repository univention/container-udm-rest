# Changelog

## [0.47.5](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/compare/v0.47.4...v0.47.5) (2026-12-24)


### Bug Fixes

* **deps:** Update Base Image ([e876d93](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/commit/e876d93ccd2e1a496af4013c7bcf2f3221f52cc9)), closes [#0](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/issues/0)

## [0.47.4](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/compare/v0.47.3...v0.47.4) (2026-12-18)


### Bug Fixes

* **deps:** Update Base Image ([02efa22](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/commit/02efa221197876a6115507f2c5feb4fa378fcfed)), closes [#0](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/issues/0)

## [0.47.3](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/compare/v0.47.2...v0.47.3) (2026-12-17)


### Bug Fixes

* **deps:** Update Base Image ([d72a7f0](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/commit/d72a7f07b431dd2fb5eb7bf16e70c106ce118871)), closes [#0](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/issues/0)

## [0.47.2](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/compare/v0.47.1...v0.47.2) (2026-12-03)


### Bug Fixes

* **deps:** Update Base Image ([3c96ad0](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/commit/3c96ad0bc68bf9914b3a077dd04242e22071e02f)), closes [#0](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/issues/0)

## [0.47.1](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/compare/v0.47.0...v0.47.1) (2026-11-30)


### Bug Fixes

* **docker:** Install the OAUTHBEARER SASL plugin as a package ([442cbdc](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/commit/442cbdcfe7f183372cc9075cbaec4ba890a5423e)), closes [univention/dev/nubus-for-k8s/udm-rest-api#23](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/issues/23)

## [0.47.0](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/compare/v0.46.15...v0.47.0) (2026-11-26)


### Features

* **helm:** enable the telemetry sender by default ([820186b](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/commit/820186beb6fafb8861b12d6a020fae6f480181a1)), closes [univention/dev/internal/team-nubus#1622](https://git.knut.univention.de/univention/dev/internal/team-nubus/issues/1622)

## [0.46.15](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/compare/v0.46.14...v0.46.15) (2026-11-26)


### Bug Fixes

* **deps:** Update gitregistry.knut.univention.de/univention/dev/projects/ucs-base-image/ucs-base Docker tag to v5.2.7-build.20261126 ([c34ba86](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/commit/c34ba8653ff5687f33ad0b6646980327765f7c0f)), closes [#0](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/issues/0)

## [0.46.14](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/compare/v0.46.13...v0.46.14) (2026-11-20)


### Bug Fixes

* **deps:** Update Base Image ([9eab9a2](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/commit/9eab9a2c269b6bb8b3cebd4a2ea0978e34538177)), closes [#0](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/issues/0)

## [0.46.13](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/compare/v0.46.12...v0.46.13) (2026-11-20)


### Bug Fixes

* **helm:** reschedule a failed telemetry run once, not six times ([8af542b](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/commit/8af542bbd2f1843cac82379fa1a0781340326fcb)), closes [univention/dev/internal/team-nubus#1619](https://git.knut.univention.de/univention/dev/internal/team-nubus/issues/1619)

## [0.46.12](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/compare/v0.46.11...v0.46.12) (2026-11-16)


### Bug Fixes

* **helm:** give each Job and CronJob pod its own name label ([7cc9ee7](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/commit/7cc9ee7776e261bc88f6b8e61f30436640b57449)), closes [univention/dev/internal/team-nubus#1687](https://git.knut.univention.de/univention/dev/internal/team-nubus/issues/1687)
* **helm:** render additionalLabels on the Job pods ([a1ee138](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/commit/a1ee1386e638360f560fc0475cab3334bf627492)), closes [univention/dev/internal/team-nubus#1687](https://git.knut.univention.de/univention/dev/internal/team-nubus/issues/1687)

## [0.46.11](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/compare/v0.46.10...v0.46.11) (2026-11-14)


### Bug Fixes

* **deps:** Update Base Image ([4a79799](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/commit/4a7979984afa8c8e68e889bb85808f46b540407b)), closes [#0](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/issues/0)

## [0.46.10](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/compare/v0.46.9...v0.46.10) (2026-10-26)


### Bug Fixes

* **deps:** Update Base Image ([15ce693](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/commit/15ce693f1ffa0b0732215c08eee9890a8ad80dd9)), closes [#0](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/issues/0)

## [0.46.9](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/compare/v0.46.8...v0.46.9) (2026-10-26)


### Bug Fixes

* **deps:** Update Base Image ([75ac840](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/commit/75ac8401b9fa4041215208689952bd731e967d19)), closes [#0](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/issues/0)
* **docker:** copy unversioned liboauthbearer.so ([9d89e99](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/commit/9d89e99ae91ebb742852fcbf096ecf0fd660a872)), closes [#0](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/issues/0)

## [0.46.8](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/compare/v0.46.7...v0.46.8) (2026-10-12)


### Bug Fixes

* **dockerfile:** Fix detection of python packages in SBOMs ([4cc60f4](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/commit/4cc60f4301b48f5f2a83864357750e289dad9127)), closes [#22](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/issues/22)
* **dockerfile:** Fix detection of python packages in SBOMs ([d21ce55](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/commit/d21ce559ad0e0f96914f6907a7d115c67c55de35)), closes [#22](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/issues/22)
* **dockerfile:** Fix detection of python packages in SBOMs ([ab34b6a](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/commit/ab34b6a6c966ee6364cf051a35a550ffae921f73)), closes [#22](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/issues/22)

## [0.46.7](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/compare/v0.46.6...v0.46.7) (2026-09-25)


### Bug Fixes

* **deps:** Update Base Image ([80b0aad](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/commit/80b0aad88f72e2778328a993a6ba62c01584006a)), closes [#0](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/issues/0)

## [0.46.6](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/compare/v0.46.5...v0.46.6) (2026-09-25)


### Bug Fixes

* **tests:** drop the ldap/* keys the ldap-server image now owns ([5f82467](https://git.knut.univention.de/univention/dev/nubus-for-k8s/udm-rest-api/commit/5f824671c275fd8e66d2f53f9e16eb3f395c1586)), closes [univention/dev/internal/team-nubus#1677](https://git.knut.univention.de/univention/dev/internal/team-nubus/issues/1677)
