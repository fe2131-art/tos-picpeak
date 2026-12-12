# picpeak for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for picpeak v3.212.4,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/PicPeak/picpeak
Help / documentation: https://github.com/PicPeak/picpeak
Source repository: https://github.com/fe2131-art/tos-picpeak
Publisher: fe2131-art

## Package contents

The submitted package (`picpeak-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `picpeak-fe2131art.lang`, `picpeak-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-picpeak#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-picpeak (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: no external connection is made by default at startup and there is no telemetry. Optional integrations stay off until you configure them yourself in the admin settings: SMTP/IMAP mail, S3-compatible storage or backup destinations, rsync backups, webhooks, OIDC single sign-on, reCAPTCHA, Umami analytics and Stripe/Snipcart photo payments; only then are the relevant messages, photos or payment data sent to the provider you chose. Face grouping needs the separate upstream ML sidecar, which is not included. The database, photos and secret stay in the app data folder only. Root-start exemption: the upstream entrypoint must start as root to give /data to the nodejs user (uid 1001), then drops privileges with su-exec; the app itself runs as uid 1001, not root

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: no external connection is made by default at startup and there is no telemetry. Optional integrations stay off until you configure them yourself in the admin settings: SMTP/IMAP mail, S3-compatible storage or backup destinations, rsync backups, webhooks, OIDC single sign-on, reCAPTCHA, Umami analytics and Stripe/Snipcart photo payments; only then are the relevant messages, photos or payment data sent to the provider you chose. Face grouping needs the separate upstream ML sidecar, which is not included. The database, photos and secret stay in the app data folder only.
