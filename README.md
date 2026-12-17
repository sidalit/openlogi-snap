<div align="center">

# OpenLogi

**Configure Logitech mice and keyboards.**

[![openlogi](https://snapcraft.io/openlogi/badge.svg)](https://snapcraft.io/openlogi)
[![Base: core26](https://img.shields.io/badge/Base-core26-2C8C3C?logo=canonical&logoColor=white)](https://snapcraft.io/core26)
![Confinement: strict](https://img.shields.io/badge/Confinement-strict-2C8C3C)
[![Maintainer: sidaliteir](https://img.shields.io/badge/Maintainer-sidaliteir-2C8C3C?logo=snapcraft&logoColor=white)](https://snapcraft.io/publisher/sidaliteir)
![Architectures: amd64 and arm64](https://img.shields.io/badge/Architectures-amd64%20%7C%20arm64-2C8C3C?logo=linux&logoColor=white)

[Getting Started](#getting-started) · [Configure](#configure) · [Limitations](#limitations) · [Build](#build) · [Support](#support) · [License](#license)

Unofficial snap packaging for [OpenLogi](https://github.com/AprilNEA/OpenLogi), a desktop application and CLI for Logitech HID++ devices.

</div>

---

## Getting Started

This experimental snap needs a gadget that provides a `hidraw` slot for your device. Stock Ubuntu Desktop does not provide that slot.

On a compatible system, connect the device slot and enable discovery:

```bash
sudo snap connect openlogi:hidraw <gadget>:<slot>
sudo snap connect openlogi:hardware-observe
```

Launch OpenLogi from your application menu or use `openlogi.cli`. Button remapping requires `raw-input`, `uinput` and the upstream device permissions. See the [Linux setup guide](https://github.com/AprilNEA/OpenLogi/blob/v0.9.0/docs/INSTALL-linux.md).

## Configure

There are no `snap set` options.

## Limitations

- Device access needs a gadget `hidraw` slot, which stock Ubuntu Desktop does not provide.
- Start at Login is unavailable. The desktop app starts its helper when launched.

## Build

```bash
git clone https://github.com/sidalit/openlogi-snap.git
cd openlogi-snap
sudo snap install snapcraft --classic
snapcraft pack
```

## Support

- **Installation or snap issues:** [open a packaging issue](https://github.com/sidalit/openlogi-snap/issues).
- **Application bugs:** [report them upstream](https://github.com/AprilNEA/OpenLogi/issues).

## License

Snap packaging: [MIT](https://github.com/sidalit/openlogi-snap/blob/main/LICENSE).
