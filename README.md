# Lyd Atomic ARM

Experimental Fedora Atomic image for ARM64 single-board computers, initially targeting the Raspberry Pi Zero 2 W.

The goal is a minimal living-room appliance with Plasma Bigscreen and FCast Receiver, borrowing the HTPC service model from [Lyd KDE Atomic](https://github.com/lydiaperspective/lyd-kde-atomic) without workstation extras such as Samba/NFS sharing, printing, virtualization, gaming, or desktop productivity applications.

> **Hardware note:** Raspberry Pi Zero 2 W has 512 MiB RAM. Plasma Bigscreen plus a media receiver is an ambitious fit and is not expected to be a smooth experience. This project is experimental until a real device boots and memory, software video playback, Wi-Fi, Bluetooth, HDMI and suspend/resume have been tested. Fedora does not currently support hardware-accelerated media decode on the Zero 2 W. A lightweight kiosk session may be a better fallback if Bigscreen proves too heavy.

## Target

- Raspberry Pi Zero 2 W (64-bit ARM Cortex-A53 / aarch64)
- Fedora bootc / Atomic update and rollback model
- Minimal package set
- Plasma Bigscreen session where supported by the ARM64 package set
- FCast Receiver
- Wi-Fi and Bluetooth support
- HDMI/display and Raspberry Pi firmware/kernel support
- No Samba/NFS server, Cockpit, KVM, printing, scanner, Steam, or workstation extras

## Status

Fedora lists the Zero 2 W as supported, and FCast Receiver publishes an aarch64 build. However, this custom bootc image is not yet validated on physical hardware. Raspberry Pi boot provisioning, Plasma Bigscreen package availability, and actual playback performance still need testing. Fedora documents hardware-accelerated media decode as unsupported on the Zero 2 W.

## Build direction

The intended build is an ARM64-only Fedora bootc image, not a copy of the x86_64 Kinoite HTPC image. The Zero 2 W's 512 MiB memory budget makes a full KDE workstation base inappropriate. Keep the base minimal and add only the display/session stack and required receiver runtime.

The image build must target `linux/arm64`. Do not publish an x86_64 image under a Raspberry Pi tag.

## Related project

The existing [Lyd KDE Atomic HTPC](https://github.com/lydiaperspective/lyd-kde-atomic) provides the feature reference: Plasma Bigscreen, Wi-Fi/Bluetooth/controller support, media integration, FCast receiver integration, and atomic update behavior. This ARM project intentionally omits its general workstation and network-sharing layers.

## Validation checklist

- [ ] Build ARM64 OCI image
- [ ] Confirm Raspberry Pi Zero 2 W boot firmware and kernel compatibility
- [ ] Boot from microSD
- [ ] Confirm Wi-Fi and Bluetooth
- [ ] Confirm HDMI output and audio
- [ ] Confirm hardware-accelerated video decode
- [ ] Confirm Plasma Bigscreen usability within 512 MiB RAM
- [ ] Confirm FCast Receiver runs natively on aarch64
- [ ] Confirm bootc update and rollback
