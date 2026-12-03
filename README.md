<p align="center">
  <img src="docs/assets/readme-banner.svg" alt="Generated banner showing the repository name sts32-33-dis" width="480">
</p>

# sts32-33-dis

no_std Rust driver for the STS32 and STS33 digital sensors over I2C, with STM32F3 example programs.

## Install

A Rust toolchain with the thumbv7em-none-eabihf target is required (the target is set as the default build target). The crate is not published; use it as a path or git dependency, and install probe-rs to flash the examples.

## Usage

The library exposes a driver type with measurement repeatability and measurements-per-second settings. Two examples run on an STM32F303 board with probe-rs: a periodic hello program and a periodic data acquisition program that reads the sensor over I2C. Run one with `cargo run --example <name>`.

## Scope

Included: the driver crate, two example programs, a chip description file for the STM32F3 series that probe-rs reads, a cargo runner configuration and a license file.

Not included: documentation, tests, a README, other sensor families or other boards.

## Development

Rust 2021 edition, no_std and no_main. Dependencies are bitfield-struct and embedded-hal 0.2 for the library, plus the stm32f3xx-hal, cortex-m, defmt and panic-probe crates for the examples. Logging uses defmt over RTT. The cargo runner calls probe-rs with the chip STM32F303VCTx and the local chip description. A linker wrapper is present only as a commented-out option.

## License

See the LICENSE file in the repository root.
