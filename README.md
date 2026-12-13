<div align="center">

# xzg_btproxy_esphome

**ESPHome Bluetooth proxy for ESP-IDF: turn an ESP32 into a remote Bluetooth adapter for Home Assistant (NimBLE).**

<a href="https://github.com/xyzroe/xzg_btproxy_esphome/releases"><img src="https://img.shields.io/github/v/release/xyzroe/xzg_btproxy_esphome" alt="GitHub version"></img></a>
<a href="https://github.com/xyzroe/xzg_btproxy_esphome/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/xyzroe/xzg_btproxy_esphome/ci.yml?label=ci" alt="CI"></img></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-yellow" alt="License"></img></a>
<a href="https://github.com/espressif/esp-idf"><img src="https://img.shields.io/badge/ESP--IDF-%E2%89%A5%206.1-red" alt="ESP-IDF"></img></a>
<a href="#-supported-hardware"><img src="https://img.shields.io/badge/targets-ESP32%20%7C%20ESP32--S3-blue" alt="Targets"></img></a>
<a href="https://github.com/xyzroe/xzg_btproxy_esphome/issues"><img src="https://img.shields.io/github/issues/xyzroe/xzg_btproxy_esphome" alt="GitHub Issues"></img></a>
<a href="https://github.com/xyzroe/xzg_btproxy_esphome/commits/main"><img src="https://img.shields.io/github/last-commit/xyzroe/xzg_btproxy_esphome" alt="Last commit"></img></a>
<a href="https://github.com/xyzroe/xzg_btproxy_esphome/stargazers"><img src="https://img.shields.io/github/stars/xyzroe/xzg_btproxy_esphome?style=flat" alt="Stars"></img></a>

</div>

## 📖 About

An ESP-IDF component (NimBLE) that turns an ESP32 into an [ESPHome Bluetooth proxy](https://esphome.io/components/bluetooth_proxy.html).
Home Assistant connects over the ESPHome native API (TCP :6053, optional Noise encryption) and uses the ESP32 as a remote Bluetooth adapter.

The component has **no UI, no storage and no network-stack policy**: your application fills a config struct
(from NVS, Kconfig, a web page, ...) and calls one function.

## ⭐ Features

- 📡 Raw advertisement forwarding with RSSI filter, de-duplication, rate limit, MAC allow/deny lists and batching
- 🔗 Active GATT connections: services, read, write, notify, pair / unpair / clear cache (Just Works bonding)
- 🔄 Scanner mode (passive/active) switchable from Home Assistant
- 📊 Diagnostic entities: scanning switch, advert rate, dropped adverts, connections, uptime, free heap, clients
- 🔐 Optional Noise encryption (`encryption: key`, base64 32-byte PSK)
- 🔎 Optional mDNS `_esphomelib._tcp` advertisement for auto-discovery
- 🛡️ Optional connection filter callback (IP allow lists, ...)

## 🧩 Supported hardware

- ESP-IDF >= 6.1 (see `idf_component.yml`)
- Targets: `esp32`, `esp32s3` (other targets: untested)
- NimBLE enabled (`CONFIG_BT_NIMBLE_ENABLED=y`)
- Dependency `espressif/mdns` (pulled automatically)
- RAM: about 40 KB heap for the API server + Bluetooth stack; the rest is shared with your application
- Implements ESPHome native API `XZG_BTPROXY_API_VERSION` (see header); it has to be raised when Home Assistant raises its minimum

## 🚀 Quick start

Use the component as a git dependency in the `idf_component.yml` of your main component (it is not published to the ESP Component Registry):

```yaml
dependencies:
  xyzroe/xzg_btproxy_esphome:
    git: https://github.com/xyzroe/xzg_btproxy_esphome.git
    version: v0.1.0   # tag, branch or commit
```

Enable NimBLE in `sdkconfig.defaults` (see [`examples/basic/sdkconfig.defaults`](examples/basic/sdkconfig.defaults)):

```text
CONFIG_BT_ENABLED=y
CONFIG_BT_NIMBLE_ENABLED=y
CONFIG_BT_NIMBLE_ROLE_OBSERVER=y
CONFIG_BT_NIMBLE_ROLE_CENTRAL=y
CONFIG_BT_NIMBLE_MAX_CONNECTIONS=3
```

```c
#include "xzg_btproxy_esphome.h"

// after the network stack is up (Wi-Fi/Ethernet netif initialised)
xzg_btproxy_config_t cfg = XZG_BTPROXY_CONFIG_DEFAULT();
cfg.node_name = "living-room-proxy";
cfg.rssi_min = -95;
ESP_ERROR_CHECK(xzg_btproxy_start(&cfg));

// after mdns_init(): lets Home Assistant discover the proxy
xzg_btproxy_mdns_register();
```

A complete Wi-Fi application is in [`examples/basic`](examples/basic).

## 🏗️ Architecture

```mermaid
flowchart LR
  HA[Home Assistant] <-->|ESPHome native API, TCP :6053, optional Noise| API[API server task]
  API --> F[Filter / batching]
  API <--> G[GATT client]
  F --- N[NimBLE host]
  G --- N
  APP[Your application] -->|xzg_btproxy_start + config| API
```

Your application owns Wi-Fi/Ethernet, settings and UI; the component owns the API server, advertisement filtering and GATT bridging.
Pure-C protocol, framing, filter and Noise code is separated from the NimBLE glue so it can be tested on the host.

## ⚙️ Configuration

| Option | Default | Description |
|---|---|---|
| `XZG_BTPROXY` | y | Build the component (needs `BT_NIMBLE_ENABLED`; selects mbedTLS ChaCha20-Poly1305) |
| `XZG_BTPROXY_MAX_CLIENTS` | 2 | Maximum simultaneous API clients (1-4, about 4.5 KB RAM each) |
| `XZG_BTPROXY_TX_QUEUE` | 3072 | Per-client transmit queue size in bytes (1024-16384) |
| `XZG_BTPROXY_TASK_STACK` | 7168 | API task stack in bytes (4096-16384); Noise adds about 2 KB automatically |
| `XZG_BTPROXY_TASK_PRIORITY` | 4 | API task priority (1-20) |
| `XZG_BTPROXY_MDNS` | y | mDNS advertisement support (needs `espressif/mdns`) |

## 🔌 Integration API

- `xzg_btproxy_start(const xzg_btproxy_config_t *)`: start the proxy; fill the config from `XZG_BTPROXY_CONFIG_DEFAULT()`
- `xzg_btproxy_mdns_register()`: advertise `_esphomelib._tcp` (call after `mdns_init()` and after start)
- `xzg_btproxy_get_status()`, `xzg_btproxy_get_devices()`: data for your own UI
- `cfg.accept_cb`: connection filter callback (IP allow lists, ...)
- `xzg_btproxy_release_memory()`: if the feature is off, call it early in `app_main()` to give about 100 KB of Bluetooth controller DRAM back to the heap (until the next reboot)

All options are documented in [`include/xzg_btproxy_esphome.h`](include/xzg_btproxy_esphome.h).

## 🧪 Tests

- `host_test/`: protocol buffers, framing, messages, filter, Noise (against a `noiseprotocol` client), API server with a fake GATT backend. Needs a C compiler; the server and Noise tests need OpenSSL (`SSL=/path` overrides `/opt/local`). See [`host_test/README.md`](host_test/README.md).
- `py_test/`: end-to-end checks against a real device or the host server with `aioesphomeapi`/`bleak`, see [`py_test/README.md`](py_test/README.md).

### ⚠️ Known limitations

- Noise on ESP32 needs mbedTLS ChaCha20-Poly1305 (selected by Kconfig); verified on hardware with aioesphomeapi.
- Pairing is untested on real peripherals.

## 🤝 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Changes are listed in [CHANGELOG.md](CHANGELOG.md); security issues: [SECURITY.md](SECURITY.md).

## 📄 License

[MIT](LICENSE)

## 💖 Support

If you find this project useful and want to support further development, you can sponsor or donate to the author:

<p align="center">
  <a href="https://github.com/sponsors/xyzroe" title="GitHub Sponsors"><img alt="GitHub Sponsors" src="https://img.shields.io/github/sponsors/xyzroe" style="margin:6px;"/></a>
  <a href="https://www.buymeacoffee.com/xyzroe" title="Buy Me a Coffee"><img alt="Buy Me a Coffee" src="https://img.shields.io/badge/Buy%20me%20a%20coffee-%23FFDD00.svg?logo=buy-me-a-coffee&logoColor=black" style="margin:6px;"/></a>
  <a href="https://www.paypal.com/paypalme/xyzroe" title="PayPal Me"><img alt="PayPal" src="https://img.shields.io/badge/PayPal-Donate-blue.svg?logo=paypal" style="margin:6px;"/></a>
  <a href="https://nowpayments.io/donation/xyzroe" title="Crypto donation via NOWPayments"><img alt="NOWPayments" src="https://img.shields.io/badge/Crypto-NOWPayments-purple.svg?logo=bitcoin" style="margin:6px;"/></a>
</p>

## 🤖 Made with AI

This component was designed, written and tested with AI agents running on [OpenClaw](https://github.com/openclaw/openclaw).
Models: Claude Sonnet 5.5 (`claude-sonnet-5-5`, Anthropic) as the main model and subagent workhorse. Maintained by [xyzroe](https://github.com/xyzroe); provided as is, use at your own risk.
