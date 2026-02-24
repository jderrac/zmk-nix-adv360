# ZMK Firmware for Kinesis Advantage360 Pro

This repository builds ZMK firmware for the Kinesis Advantage360 Pro keyboard using Nix.

## Overview

This project combines:
- [zmk-nix](https://github.com/lilyinstarlight/zmk-nix) by [@lilyinstarlight](https://github.com/lilyinstarlight) - Nix flake for building ZMK firmware
- [Adv360-Pro-ZMK](https://github.com/KinesisCorporation/Adv360-Pro-ZMK) configuration from Kinesis Corporation

The `boards` directory is a symbolic link to `config/boards`, allowing the zmk-nix flake to automatically discover the board definitions.

## Building

To build the firmware:

```bash
nix build
```

The compiled firmware will be available in the `result` directory after a successful build.

## Notes

- The firmware version macro was not ported from the original Adv360-Pro-ZMK configuration and is currently fixed at v1.0.0

## Requirements

- Nix with flakes enabled

## License

See the original projects for licensing information:
- [zmk-nix](https://github.com/lilyinstarlight/zmk-nix)
- [Adv360-Pro-ZMK](https://github.com/KinesisCorporation/Adv360-Pro-ZMK)

