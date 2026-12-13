# suivi-bourse for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for suivi-bourse 5.4.1,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/pbrissaud/suivi-bourse
Help / documentation: https://github.com/pbrissaud/suivi-bourse
Source repository: https://github.com/fe2131-art/tos-suivi-bourse
Publisher: fe2131-art

## Package contents

The submitted package (`suivi-bourse-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `suivi-bourse-fe2131art.lang`, `suivi-bourse-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-suivi-bourse#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-suivi-bourse (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: price, history, search and exchange-rate requests go to Yahoo Finance naming the securities and currency pairs you follow (amounts and quantities are not sent), with open-market symbols polled about every two minutes by default; the server also asks api.github.com at most every six hours whether a newer release is out, which can be turned off with Report new versions on the System page; importing a tax-model preset downloads it from the documentation site and importing a theme fetches it from tweakcn.com. The optional AI agent stays disabled until you enter your own provider key, and only then are your questions and the figures it reads sent to that provider; notification channels (ntfy, e-mail, webhook, Apprise) send only if you configure them. OpenTelemetry export is disabled in this package and no other telemetry is sent. A new installation has no access code, so anyone who can reach port 19063 can read and change the portfolio until you set the code in Settings, then Security; never expose the port directly to the internet.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: price, history, search and exchange-rate requests go to Yahoo Finance naming the securities and currency pairs you follow (amounts and quantities are not sent), with open-market symbols polled about every two minutes by default; the server also asks api.github.com at most every six hours whether a newer release is out, which can be turned off with Report new versions on the System page; importing a tax-model preset downloads it from the documentation site and importing a theme fetches it from tweakcn.com. The optional AI agent stays disabled until you enter your own provider key, and only then are your questions and the figures it reads sent to that provider; notification channels (ntfy, e-mail, webhook, Apprise) send only if you configure them. OpenTelemetry export is disabled in this package and no other telemetry is sent. A new installation has no access code, so anyone who can reach port 19063 can read and change the portfolio until you set the code in Settings, then Security; never expose the port directly to the internet.
