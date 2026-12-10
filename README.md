# fuxa for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for fuxa 1.3.6,
packaged unmodified from the official upstream Docker image.
Official site: https://frangoteam.org/
Help / documentation: https://github.com/frangoteam/FUXA/wiki
Publisher: fe2131-art

## Package contents

The submitted package (`fuxa-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `fuxa-fe2131art.lang`, `fuxa-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: by default this package sends no data to third-party APIs and no analytics or telemetry is sent; industrial protocol connections (Modbus, OPC UA, Siemens S7, MQTT) go only to devices the administrator configures. Root-start exemption: the image declares no User (root is its own default) and the entrypoint must create the generated credentials and data files in the TOS data folder, which may be root-owned; running as the image's node user could not write there. Root affects only file ownership inside the mounted data folder.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: by default this package sends no data to third-party APIs and no analytics or telemetry is sent; industrial protocol connections (Modbus, OPC UA, Siemens S7, MQTT) go only to devices the administrator configures.
