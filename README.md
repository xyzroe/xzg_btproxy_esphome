# ESPHome Bluetooth proxy for ESP-IDF

<div align="center">
<a href="https://github.com/xyzroe/xzg_btproxy_esphome/releases"><img src="https://img.shields.io/github/release/xyzroe/xzg_btproxy_esphome.svg" alt="GitHub version"></img></a>
<a href="https://github.com/xyzroe/xzg_btproxy_esphome/actions/workflows/build.yml"><img src="https://img.shields.io/github/actions/workflow/status/xyzroe/xzg_btproxy_esphome/build.yml" alt="Build"></img></a>
<a href="https://github.com/xyzroe/xzg_btproxy_esphome/issues"><img src="https://img.shields.io/github/issues/xyzroe/xzg_btproxy_esphome" alt="GitHub Issues"></img></a>
<a href="LICENSE"><img src="https://img.shields.io/github/license/xyzroe/xzg_btproxy_esphome.svg" alt="License"></img></a>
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

## 🚀 Quick start

```sh
# idf_component.yml of your main component:
#   dependencies:
#     xyzroe/xzg_btproxy_esphome:
#       git: https://github.com/xyzroe/xzg_btproxy_esphome.git
#       version: v0.1.0
```

Enable NimBLE in `sdkconfig.defaults` (see [`examples/basic/sdkconfig.defaults`](examples/basic/sdkconfig.defaults)):

```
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

If the feature is switched off in your application, call `xzg_btproxy_release_memory()` early in
`app_main()`: it gives about 100 KB of Bluetooth controller DRAM back to the heap (until the next reboot).

Status for your own UI: `xzg_btproxy_get_status()`, `xzg_btproxy_get_devices()`.
Connection filter (IP allow lists, ...): `cfg.accept_cb`. All options are documented in [`include/xzg_btproxy_esphome.h`](include/xzg_btproxy_esphome.h).

## ⚙️ Kconfig

| Option | Default | Description |
|---|---|---|
| `XZG_BTPROXY` | y | Build the component (needs `BT_NIMBLE_ENABLED`; selects mbedTLS ChaCha20-Poly1305) |
| `XZG_BTPROXY_MAX_CLIENTS` | 2 | Maximum simultaneous API clients (1-4, about 4.5 KB RAM each) |
| `XZG_BTPROXY_TX_QUEUE` | 3072 | Per-client transmit queue size in bytes (1024-16384) |
| `XZG_BTPROXY_TASK_STACK` | 7168 | API task stack in bytes (4096-16384); Noise adds about 2 KB automatically |
| `XZG_BTPROXY_TASK_PRIORITY` | 4 | API task priority (1-20) |
| `XZG_BTPROXY_MDNS` | y | mDNS advertisement support (needs `espressif/mdns`) |

## 🧩 Compatibility

- ESP-IDF >= 6.1 (see `idf_component.yml`)
- Targets: `esp32`, `esp32s3` (other targets: untested)
- NimBLE enabled (`CONFIG_BT_NIMBLE_ENABLED=y`)
- Dependency `espressif/mdns` (pulled automatically)
- RAM: about 40 KB heap for the API server + Bluetooth stack; the rest is shared with your application
- Implements ESPHome native API `XZG_BTPROXY_API_VERSION` (see header); it has to be raised when Home Assistant raises its minimum

## 🧪 Tests

- `host_test/`: protocol buffers, framing, messages, filter, Noise (against a `noiseprotocol` client), API server with a fake GATT backend. Needs a C compiler; the server and Noise tests need OpenSSL (`SSL=/path` overrides `/opt/local`). See [`host_test/README.md`](host_test/README.md).
- `py_test/`: end-to-end checks against a real device or the host server with `aioesphomeapi`/`bleak`, see [`py_test/README.md`](py_test/README.md).

## ⚠️ Known limitations

- Noise on ESP32 needs mbedTLS ChaCha20-Poly1305 (selected by Kconfig); verified on hardware with aioesphomeapi.
- Pairing is untested on real peripherals.

## 🤝 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Changes are listed in [CHANGELOG.md](CHANGELOG.md).

## 📄 License

[MIT](LICENSE)
