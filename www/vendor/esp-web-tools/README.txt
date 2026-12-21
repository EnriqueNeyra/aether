ESP Web Tools 10.5.2 (self-hosted copy)
======================================

Package:  esp-web-tools@10.5.2 (npm), https://github.com/esphome/esp-web-tools
Authors:  ESPHome maintainers
License:  Apache-2.0 (see LICENSE)

The *.js files are the package's prebuilt web bundle, copied unmodified from
dist/web/ in the npm tarball
https://registry.npmjs.org/esp-web-tools/-/esp-web-tools-10.5.2.tgz
(integrity sha512-i5qsHv1bnrb/9gmKEN7qIaDTMOMy6OctrgFVXStrU2s79erY2Z7IKydveNk0eDhQTarfwyR4eXspOUIF6kYawg==,
checked by `npm pack`). The files import each other by relative path, so keep
their names and keep them together.

Entry point used by ../../index.html:
  <script type="module" src="vendor/esp-web-tools/install-button.js"></script>

LICENSE is the Apache License 2.0 file shipped in the npm package.

The minified bundle also contains the package's dependencies, each under its
own license per its npm metadata: Lit (BSD-3-Clause), Material Web
@material/web (Apache-2.0), esptool-js (Apache-2.0) with pako (MIT AND Zlib)
and atob-lite (MIT), @improv-wifi/serial-sdk (Apache-2.0), tslib (0BSD).
The upstream build does not keep their license comments in the .js files.

To upgrade: run `npm pack esp-web-tools@<version>`, replace the *.js files
here with everything in the tarball's package/dist/web/ (hashed chunk names
change between versions, so remove the old ones), then update this README
and the version comment in ../../index.html.
