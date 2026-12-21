## Project Summary

Aether is a full air-quality monitor project built around an ESP32-C3, a Sensirion SEN66, a 3.7" GDEY037T03 e-paper display, a local browser UI, a USB (Web Serial) flashing page, and the supporting PCB/enclosure design files. Most agent work should focus on `firmware/`, `manifests/`, and `www/`; `hardware/` and `enclosure/` are reference/design assets and should usually only receive small, targeted documentation or file-organization updates.

## Repository Layout

```text
AGENTS.md                                  # This repo-wide guide for coding agents
README.md                                  # User-facing project overview
LICENSE                                    # Per-directory license scope + CC BY-NC-SA 4.0 text
display-compatibility.md                   # Notes on alternative e-paper panels/ICs
.github/workflows/
├── build.yml                              # PR + weekly compile against latest ESPHome
├── release.yml                            # Firmware release on firmware/ pushes to main
└── pages.yml                              # Deploys www/ + manifests + release binaries
docs/images/                               # README photos (resized for the web; ~1400 px wide)
enclosure/                                 # SolidWorks enclosure + assembly files
firmware/
├── LICENSE                                # GPLv3 (covers everything under firmware/)
├── aether.yaml                            # Main (release) ESPHome config
├── aether-dev.yaml                        # Release config + ESPHome network OTA, for development
├── components/
│   ├── aether_epaper/
│   │   ├── aether_epaper.h                # Display driver, render loop, mode state
│   │   ├── aether_epaper_layout.h         # Shared layout + drawing primitives
│   │   └── fonts/                         # Adafruit GFX font headers, Inter TTFs, font licenses (README.md)
│   └── aether_web_ui/
│       ├── __init__.py                    # ESPHome codegen + HTML inlining
│       ├── aether_web_ui.h                # AsyncWebHandler + JSON/API endpoints
│       ├── aether_web_ui_html.h           # Generated at build time (gitignored); do not edit
│       └── web/                           # Source HTML/CSS/JS for the device UI
manifests/
├── manifest.json                          # Factory flashing manifest
└── ota-manifest.json                      # OTA manifest consumed by firmware updates
www/
├── index.html                             # Combined Quick Start Guide & USB (Web Serial) flasher
├── style.css                              # Site styling
├── app.js                                 # Scroll animations, tab logic, Web Serial check
├── assets/                                # Site images
└── vendor/                                # Self-hosted ESP Web Tools and Inter font (with licenses)
hardware/
├── pcb/                                   # KiCad project
├── manufacturing/                         # PCB zip, BOM, centroid exports
└── datasheets/                            # Reference component datasheets
```

## Agent Priorities

- Prioritize `firmware/`, `www/`, and `manifests/`.
- Keep `hardware/` and `enclosure/` changes brief and surgical unless the user explicitly asks for CAD/PCB work.
- Do not hand-edit `firmware/components/aether_web_ui/aether_web_ui_html.h`; edit `web/index.html`, `web/style.css`, and `web/app.js` instead.

## Firmware Overview

### Core Hardware

- **MCU:** ESP32-C3 (`esp32-c3-devkitm-1`), Arduino framework
- **Sensor:** Sensirion SEN66 via I2C on SDA=10, SCL=0, address `0x6B`
- **Display:** GDEY037T03 416x240 black/white e-paper via SPI
  - MOSI=7, SCK=6, CS=5, DC=4, RST=3, BUSY=1
- **Boot button:** GPIO 9, `INPUT_PULLUP`, active low

### Main Firmware Entry Point

`firmware/aether.yaml` wires together:

- SEN66 sensor entities
- the custom `aether_web_ui` external component
- the e-paper render loop
- Wi-Fi / captive portal / Improv setup (`improv_serial` over USB, `improv_ble` over Bluetooth, authorized by a side-button press)
- HTTP OTA update support (no ESPHome network OTA in release builds; see OTA / Update Path)
- the native API with keyless encryption (`api: encryption:` with no key; a client such as Home Assistant provisions one)
- the persisted temperature unit preference
- ESPHome's native `esp-idf` build toolchain (see ESPHome Version Policy below)

### Sensor Update and Render Flow

- The SEN66 platform updates every **5 seconds**.
- A YAML `interval` calls `aether::aether_epaper::tick_and_draw(...)` every **500ms**.
- Display and web UI both consume the same nine sensor values:

| YAML sensor ID | Metric      | Web UI key |
| -------------- | ----------- | ---------- |
| `co2`          | CO2         | `co2`      |
| `temp`         | Temperature | `temp`     |
| `rh`           | Humidity    | `rh`       |
| `pm1_0`        | PM1.0       | `pm1`      |
| `pm2_5`        | PM2.5       | `pm25`     |
| `pm4_0`        | PM4.0       | `pm4`      |
| `pm10_0`       | PM10        | `pm10`     |
| `voc_index`    | VOC Index   | `voc`      |
| `nox_index`    | NOx Index   | `nox`      |

When adding or renaming a metric, keep YAML IDs, `aether_web_ui` config keys, Python codegen, C++ setters/fields, display cache state, and web JS rendering aligned.

### Display Path

`firmware/components/aether_epaper/aether_epaper.h` owns display state and rendering. It has four modes:

- `MODE_BOOT` - boot wordmark animation
- `MODE_NORMAL` - main dashboard
- `MODE_INFO` - device information / QR screen
- `MODE_RESET` - factory reset confirmation

The shared layout math lives in `aether_epaper_layout.h`.

Display behavior worth knowing before changing it:

- The main dashboard only refreshes when what it would draw changes, based on `format_dashboard_key()`, which formats values exactly as drawn plus alert flags. It also does a full refresh every 24 h to clear ghosting. Keep `format_dashboard_key()` in sync with `render_sketch_layout()`, and use the shared alert thresholds and `display_temperature()`.
- GxEPD2's BUSY wait (up to 10 s per phase) runs a busy callback that feeds the watchdog. A refresh slower than 8 s marks the panel faulted. Rendering then stops blocking the main loop and retries every 5 minutes, so a missing or broken panel can't boot-loop the device (issue #5). Each refresh logs its duration at DEBUG level (`Display refresh took N ms`). On a working GDEY037T03 a partial refresh takes about 0.4-0.5 s and a full one about 2.3 s.
- `MODE_RESET` cancels itself back to `MODE_NORMAL` after 30 s.

### Temperature Unit Preference

Temperature unit is currently a persisted **ESPHome template select**, not a switch:

- Entity ID: `temp_unit_select`
- Options: `"Fahrenheit"` and `"Celsius"`
- Default initial option: Fahrenheit
- `restore_value: true`

Internally, temperatures stay in Celsius. The display converts at render time, and the web UI toggles units through `POST /api/temp_unit?unit=C|F`.

### Web UI Path

`aether_web_ui` registers an `AsyncWebHandler` on the ESPHome web server and serves:

- `GET /` or `/index.html` - the inlined device dashboard (yielded to the captive portal's Wi-Fi form while the setup AP's portal is active)
- `GET /api/state` - JSON state for metrics, firmware version, temp unit, and update status
- `POST /api/perform_update` - starts the HTTP update flow
- `POST /api/check_update` - re-checks the OTA manifest
- `POST /api/temp_unit?unit=C|F` - changes the temperature unit select

Requests are served on the ESP-IDF httpd task, not the main loop:

- Handlers never change entities directly. Selects, update installs and checks go through `this->defer(...)`, as ESPHome's own `web_server` does.
- `/api/state` reads update and unit status from a snapshot that `loop()` refreshes under a mutex. Sensor floats are read directly.
- As of ESPHome 2026.12.2, `web_server_base` wraps every handler registered with `add_handler()`, this one included, and answers `403` to any request whose `Origin` doesn't match `Host`, before the handler runs. Requests without an `Origin` (curl, scripts) and same-origin browser requests pass. `aether_web_ui`'s own check on `/api/*` (`400`, `forbidden_origin`, same rule) is now only a fallback; it would matter only if `web_server: allowed_origins` widened ESPHome's check.
- ESPHome's ESP32 server sends any status other than 200, 204, 400, 401, 403, 404, 409, 422 or 503 as 500, so handlers only use those codes.
- ESPHome's ESP32 server answers `411` to a POST without `Content-Length`, before any handler runs. Browsers always send it; from a shell, use `curl --data '' http://<device-ip>/api/check_update` rather than `curl -X POST`.
- `POST /api/perform_update` returns `409` when no update is available, and `/api/state` includes `install_failed` after an install drops back to AVAILABLE.
- Paths are read with `url_to()` into a stack buffer; `AsyncWebServerRequest::url()` was removed in ESPHome 2026.9.0.
- The component declares `DEPENDENCIES = ["web_server"]`, because `web_server` is what starts the HTTP listener.
 The browser app in `firmware/components/aether_web_ui/web/` polls `/api/state` every **5 seconds** and loads no external resources (no web fonts or CDNs), so it works on a LAN without internet.

### Web UI Build Pipeline

`firmware/components/aether_web_ui/__init__.py` runs `_generate_html_header()` at import/codegen time:

1. Reads `web/index.html`, `web/style.css`, and `web/app.js`
2. Inlines CSS and JS into the HTML
3. Writes `aether_web_ui_html.h` as a raw string literal

Always edit the `web/` source files, never the generated header.

### OTA / Update Path

The release firmware (`aether.yaml`) installs updates only through `update: platform: http_request`, from the official manifest over verified HTTPS, or over USB.

- There is deliberately no `ota: platform: esphome` in `aether.yaml`. It would let anyone on the LAN flash firmware, and a password would be readable in the public binary.
- `firmware/aether-dev.yaml` includes `aether.yaml` as a package and adds `ota: platform: esphome` for development flashing over Wi-Fi. Never release it.
- `web_server: ota: false` keeps `POST /update` closed. The captive portal still accepts uploads while the setup AP is active, as ESPHome's recovery path.

Current OTA source in firmware:

- Manifest URL: `https://aether.syntropylabs.io/ota-manifest.json`
- Binary URL inside the manifest: `https://aether.syntropylabs.io/aether-ota.bin`, a GitHub Pages mirror of that version's GitHub Release asset (copied by `pages.yml`, which checks it against the manifest MD5)
- `http_request: verify_ssl: true` - the TLS certificate is checked against ESP-IDF's common CA bundle. GitHub Pages serves a Let's Encrypt chain that is cross-signed by ISRG Root X1, which is in that bundle. Releases pick up newer bundles, so keep shipping them regularly.

The web UI triggers installation through `fw_update_->perform(false)`.

### Network and Boot Behavior

- The device starts with a temporary AP for captive-portal onboarding.
- After 10 minutes, if Wi-Fi is still unconfigured, firmware disables Wi-Fi and enters offline mode.
- `api.reboot_timeout: 0s` and `wifi.reboot_timeout: 0s` avoid reboot loops while disconnected.
- `web_server` runs on port 80 with local access enabled, `ota: false`, and without `include_internal`.
- `improv_ble` uses `authorizer: boot_button`, so Bluetooth Wi-Fi provisioning needs a physical button press.

### Button Behavior

The boot button supports two gestures via `on_multi_click`:

- Short press (50ms-1s): toggle normal/info screen
- Long press (>=3s): enter reset flow, confirm reset, or reboot from disconnected info mode depending on the current display mode. An unconfirmed reset screen times out after 30 s.

The button has a 10 ms `delayed_on_off` debounce filter. It is also the `improv_ble` authorizer, so pressing it authorizes Bluetooth provisioning.

## Web and Manifests

`www/` contains the combined Quick Start Guide and USB flashing flow. It uses ESP Web Tools over Web Serial, self-hosted from `www/vendor/` at a pinned version, and loads no third-party scripts. Fontshare's CSS for the Satoshi logo font is the only external resource.
`manifests/` contains the JSON definitions used by both the flasher and firmware updates:

- `manifest.json` points to the factory image (`aether-factory.bin`) for ESP Web Tools. Its `name` must stay equal to the ESPHome `project.name` (`syntropylabs.aether`): Improv reports that name, and ESP Web Tools uses the match to offer a settings-preserving update instead of an erase-and-install.
- `ota-manifest.json` points to the OTA image (`aether-ota.bin`) and its MD5. It is for the firmware's `http_request` update only; it has no `parts`, so ESP Web Tools cannot use it.

If you change release artifact names or URLs, update both the firmware OTA source and the manifests in `manifests/`.

## Hardware and Enclosure

Keep work here brief unless the user explicitly asks for PCB or CAD changes.

- `hardware/pcb/` contains the KiCad project (`Aether.kicad_pro`, `.sch`, `.kicad_pcb`)
- `hardware/manufacturing/` contains generated fabrication outputs, BOM, and centroid files
- `hardware/datasheets/` contains reference PDFs used during design
- `enclosure/` contains SolidWorks part and assembly files for the enclosure and display stack

Do not casually rename or reorganize CAD, KiCad, or manufacturing artifacts; these files are tooling-sensitive and often referenced outside the repo.

## Build and Validation

### Firmware

From the repo root:

```bash
esphome config firmware/aether.yaml
esphome compile firmware/aether.yaml
```

From inside `firmware/`:

```bash
esphome config aether.yaml
esphome compile aether.yaml
```

To flash a development build over Wi-Fi, use the dev config. The device must already run a dev build; release builds only accept USB or the official update:

```bash
esphome run aether-dev.yaml --device <device-ip>
```

Build output lands in `.esphome/build/aether/build/`. `release.yml` searches the whole build tree for `firmware.factory.bin` / `firmware.ota.bin`, so it also handles the PlatformIO layout (`.pioenvs/aether/`).

### ESPHome Version Policy

This project tracks the **latest ESPHome release**. `release.yml` installs the newest ESPHome on every release, so a new ESPHome version can break `main` with no repo change.

- `build.yml` compiles every PR, and runs weekly, against the latest stable ESPHome. Its "Release config (ESPHome stable)" job builds exactly what `release.yml` builds; make it the required status check on `main`. An early-warning job, "Release config (ESPHome beta)", reports failures as annotations without failing the check. It pins the newest pre-release of ESPHome only, not of its dependencies.
- GitHub disables scheduled workflows after 60 days without repository activity. If the weekly run stops, re-enable it in the Actions tab.
- Treat ESPHome deprecation warnings as must-fix. They name the release that removes the feature, and `build.yml` surfaces them as annotations and in the job summary.
- Build locally with the newest ESPHome before changing firmware. ESPHome supports Python 3.12-3.14.
- Toolchain: `aether.yaml` sets `esp32: toolchain: esp-idf`, ESPHome's native build, which still reads the libraries in `esphome.platformio_options.lib_deps`. The PlatformIO toolchain is deprecated and ESPHome removes it in 2027.2.0. It also needs `lib_ldf_mode: deep+` for Adafruit GFX to find Adafruit BusIO, which the esp-idf toolchain ignores with a warning, so the YAML no longer sets it.

## Codebase Conventions

### C++ / Firmware

- Custom code lives under `namespace aether`.
- `aether_epaper` is header-only and organized around free functions/state in a nested namespace.
- `aether_web_ui` uses the `AetherWebUI` class extending `esphome::Component` and `AsyncWebHandler`.
- `aether_epaper_layout.h` is templated for display-type-independent layout rendering.
- Prefer lightweight/static patterns over heap-heavy abstractions.
- Feed the watchdog during paged display rendering loops.

### Python Codegen

- Keep `CONFIG_SCHEMA`, `to_code()`, and the C++ API in sync.
- `AUTO_LOAD = ["web_server_base", "update"]` is required and should remain intact.
- The current temperature-unit dependency is `select.Select`, not `switch.Switch`.

### Web UI

- Device UI sources live in `firmware/components/aether_web_ui/web/`.
- The UI is a small single-page app with two tabs: Environment and Firmware & Updates.
- The frontend expects the `/api/state` schema to stay stable unless the user explicitly wants an API change.

## Safe Change Rules

- Prefer small, wiring-consistent changes over broad rewrites.
- Preserve stable IDs, config keys, API keys, and route names unless migration is part of the task.
- When editing firmware features that span YAML, Python, C++, and browser JS, update every touchpoint together.
- When changing OTA behavior, keep `firmware/` and `manifests/` aligned.
- Pushes to `main` that touch `firmware/` cut a release that is offered to every device over OTA. For firmware changes that should not ship yet, put `[skip release]` in the pushed commit's message. When merging a PR, that means the merge commit's subject or the PR title, since GitHub puts the PR title in the merge commit. Changes to `www/` and `manifests/` only redeploy the site.
- `release.yml` rebases its version-bump commit onto `main` if `main` moved during the build, and tags the commit that was pushed.

## Licensing

- `firmware/` is GPLv3 (`firmware/LICENSE`) because the firmware is built on GPLv3 code (ESPHome's C++ runtime, GxEPD2). Anything added to the firmware build must be GPLv3-compatible (e.g. MIT, BSD, Apache-2.0, LGPL, GPLv3). Never add non-commercial or proprietary code to it.
- Everything else (hardware, enclosure, `www/`, manifests, docs) is CC BY-NC-SA 4.0; see the root `LICENSE`.
- Third-party assets keep their own licenses: the Inter (SIL OFL 1.1) and Satoshi (Indian Type Foundry, Fontshare terms) fonts in `firmware/components/aether_epaper/fonts/` (see its README), and ESP Web Tools (Apache-2.0) and Inter in `www/vendor/`. Don't commit Satoshi font files; only the generated logo-subset header is in the repo.

## Maintenance Rule

Keep this file, as well as any other markdown documentation, in sync with the actual repo. Update it when repository structure, firmware wiring, or OTA/flash workflows materially change.

README images live in `docs/images/` and are linked by relative path. Resize photos before adding them: about 1400 px wide for images shown at 700 px, 1600 px for the top banner, as progressive sRGB JPEGs of roughly 50-100 KB each. Full-size camera photos (3-4 MB each) make the README slow to load. The same applies to `www/assets/`: the site's device photo is an 880 px WebP (about 60 KB), since the page shows it at most 440 px wide.
