# pethealth for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for pethealth 1.5.0,
packaged unmodified from the official upstream Docker image.
Official site: https://pethealth.dev
Help / documentation: https://pethealth.dev/docs/getting-started/installation/
Source repository: https://github.com/fe2131-art/tos-pethealth
Publisher: fe2131-art

## Package contents

The submitted package (`pethealth-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `pethealth-fe2131art.lang`, `pethealth-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-pethealth#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-pethealth (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package makes no external calls by default, sends no telemetry and performs no update check. Email reminders are off because no SMTP server is configured in this package; they only start if you configure an SMTP server yourself. The calendar feed is a per-user link that a signed-in user creates on purpose in My account, and calendar apps pull from this NAS; the server pushes nothing. Sign in as admin with the default password admin123; the server forces you to choose a new password before anything else can be used, so the default password never stays in service. Self-registration is off; only the admin creates further users. The connection is plain HTTP, and the upstream author states the app is not meant to be exposed to the internet and has not had a security audit, so keep port 19158 on a trusted LAN only and never expose it directly to the internet; reach it from outside through a VPN. This package is not affiliated with or endorsed by the PetHealth project.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package makes no external calls by default, sends no telemetry and performs no update check. Email reminders are off because no SMTP server is configured in this package; they only start if you configure an SMTP server yourself. The calendar feed is a per-user link that a signed-in user creates on purpose in My account, and calendar apps pull from this NAS; the server pushes nothing. Sign in as admin with the default password admin123; the server forces you to choose a new password before anything else can be used, so the default password never stays in service. Self-registration is off; only the admin creates further users. The connection is plain HTTP, and the upstream author states the app is not meant to be exposed to the internet and has not had a security audit, so keep port 19158 on a trusted LAN only and never expose it directly to the internet; reach it from outside through a VPN. This package is not affiliated with or endorsed by the PetHealth project.
