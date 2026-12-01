# Building Lyd Atomic ARM

## Scope

This project is an experimental ARM64 bootc image, initially intended for Raspberry Pi Zero 2 W. It is intentionally separate from the x86_64 Kinoite workstation/HTPC image chain.

The Zero 2 W has only 512 MiB RAM. The image therefore avoids the full workstation stack, Samba/NFS, Cockpit, printing, virtualization, Steam, and general-purpose desktop applications. Plasma Bigscreen and FCast are retained as the requested living-room experience, but may still exceed the device's practical memory and graphics limits.

## Image

- Recipe: `recipes/lyd-atomic-arm.yml`
- Registry target: `ghcr.io/lydiaperspective/lyd-atomic-arm:latest`
- Build architecture: `linux/arm64`
- Base: Fedora bootc 45

The GitHub Actions workflow validates the recipe and builds/publishes the ARM64 OCI image on pushes to `main` and manual dispatch. Pull requests run validation only.

## Important boot limitation

An ARM64 OCI image is not, by itself, a Raspberry Pi SD-card image. The Pi needs a compatible firmware/bootloader, kernel, device tree, and a bootc-compatible disk layout. This repository does not yet generate a flashable image or claim that the generic Fedora bootc base boots on the Zero 2 W.

Before a first hardware release, add and test a Raspberry Pi-specific disk-image/boot provisioning stage. Do not flash the OCI image directly to a microSD card.

## Hardware validation

Test on a physical Zero 2 W before publishing a usable release:

1. Confirm the Fedora ARM64 kernel and Pi Zero 2 W device-tree/firmware combination.
2. Confirm HDMI output, Wi-Fi, Bluetooth, and audio.
3. Validate software video playback and CPU load; Fedora currently documents hardware-accelerated media decode as unsupported on the Zero 2 W.
4. Measure idle and playback memory use. 512 MiB is a severe constraint for a modern Plasma session.
5. Confirm FCast Receiver is available and functional on aarch64.
6. Verify bootc update and rollback on the provisioned disk image.

If Plasma Bigscreen or FCast cannot run acceptably, the next step should be a minimal kiosk/receiver frontend rather than layering in the rest of the HTPC desktop.
