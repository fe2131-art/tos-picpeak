# picpeak for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for picpeak v3.212.4-1,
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

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-picpeak#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-picpeak (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: no external connection at startup, no telemetry. Integrations stay off until configured: SMTP/IMAP mail, S3 storage/backups, rsync backups, webhooks, OIDC SSO, reCAPTCHA, Umami/Rybbit analytics, Stripe/Snipcart payments; only then is data sent to your chosen provider. Face grouping needs the separate ML sidecar, not included. Data stays in the app data folder only. Admin dashboard checks GitHub releases hourly (UPDATE_CHECK_ENABLED=false turns it off).

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: no external connection at startup, no telemetry. Integrations stay off until configured: SMTP/IMAP mail, S3 storage/backups, rsync backups, webhooks, OIDC SSO, reCAPTCHA, Umami/Rybbit analytics, Stripe/Snipcart payments; only then is data sent to your chosen provider. Face grouping needs the separate ML sidecar, not included. Data stays in the app data folder only. Admin dashboard checks GitHub releases hourly (UPDATE_CHECK_ENABLED=false turns it off).
