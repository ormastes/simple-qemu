<p align="center"><img src="https://raw.githubusercontent.com/ormastes/simple/release/1.0.0/assets/brand/simple-iceman.svg" width="72" alt="Simple"></p>

# simple-qemu

QEMU-based test material for [Simple](https://github.com/ormastes/simple) operating-system work: a unified QEMU runner example and recorded results of the OS QEMU spec suites.

Part of the Simple ecosystem: [simple](https://github.com/ormastes/simple) (language and compiler) and [simply](https://github.com/ormastes/simply).

## Contents

- `unified_runner.spl` is an example that uses the `std.qemu` library (`QemuArch`, `QemuConfig`, `QemuInstance`) for remote debugging over a GDB stub, bare-metal test runs and multi-architecture support. It expects QEMU to be installed and the test ELFs whose paths are hardcoded in the script (for example `test/remote/fixtures/hello_rv32.elf`, relative to the working directory); these ELFs are not shipped with either repository.
- `qemu/os/` holds one `summary.txt` per spec (pass/fail/skipped counts and duration) from runs in the main Simple repository, grouped by area: `boot`, `cross`, `interrupts`, `io`, `ipc`, `memory`, `scheduler`, `stress`, `usermode`. Architectures covered include x86_64, arm64, riscv32 and riscv64.

The specs themselves live in the main Simple repository under `test/03_system/os/qemu/`; this repository stores their results only.

## Quick start

From a checkout of the main Simple repository with QEMU installed:

```sh
simple run /path/to/simple-qemu/unified_runner.spl
```

## Status

No package manifest or license file is present yet.
