# Baochip / Xous build and test workflows

> Practical guide based on the Dabao / Baochip-1x A0 development session on macOS, Xous source checkout at commit `bcfdca40486cc7e0cecfb76fed20cd2b84d5a2e9`, and the observed toolchain configuration on 5 December 2026. Commands and feature flags are checkout-specific: re-check them when changing Xous revisions, board variants, or package features. This is a development workflow, not a firmware security certification.

## The key distinction

A successful host test, a successful Xous cross-compile, and a successful physical hardware test prove different things. Do not substitute one for another.

| Level | What runs | What it proves | What it does not prove |
|---|---|---|---|
| 1. Host unit tests | Native macOS process | Portable logic, state machines, parsers, policy helpers and mock interactions behave as tested | Baochip register code compiles, target ABI is correct, or physical signals work |
| 2. Xous cross-compilation | RISC-V Xous target | Target-specific Rust code, dependencies, generated Baochip registers and feature-gated modules compile for the selected target | Firmware packaging, booting, wiring, timings or peripheral behaviour |
| 3. Full Xous image build | `cargo xtask` Dabao build | The selected services/apps/kernel/loader integrate and package into firmware artifacts | The images boot or hardware works |
| 4. Hardware-in-the-loop | Real Dabao board | Measured board behaviour for the exact test performed: GPIO, BUSY, display refresh, audio, etc. | General correctness or security outside the tested cases |

A unit-test suite with 55 passing tests is valuable, but it is Level 1 evidence only. A `cargo check` is Level 2 evidence. Neither is a physical test.

## 1. Repository and revision first

From the Xous checkout:

```sh
cd ~/Documents/Code/xous-core
git rev-parse HEAD
git status --short
```

Record the commit, branch or detached-HEAD state, dirty files, board revision, and the exact command used. Do not reset, clean, switch branches, or overwrite a dirty checkout just to make a build pass. Preserve uncommitted and untracked experiments before changing shared HAL code.

For a hardware-related change, record:
- Xous commit/tag.
- Baochip board and silicon stepping.
- Host OS and architecture.
- Rust/toolchain version and Xous target.
- Package and feature flags.
- Build/test command and exit status.
- Whether the result is host-only, cross-compiled, image-built, simulated, or physically measured.

## 2. Xous toolchain setup on macOS

Xous uses a custom target/toolchain setup. The Xous repository provides an `xtask` command:

```sh
cd ~/Documents/Code/xous-core
cargo xtask install-toolkit
```

This command checks/synchronizes the Xous toolchain and related source packages. In the 5 December 2026 session it reported:

```text
No change needed in .cargo/config.toml
No change to the target locale language of en
...
```

It also compared the checkout's Xous API crates with Cargo registry copies. That output did not indicate a source-code change was needed.

### Do not rely on `rustup target list --installed` alone

In the observed macOS session, this command listed:

```text
riscv32imac-unknown-none-elf
x86_64-apple-darwin
```

Yet the custom Xous target libraries were present in the active Rust sysroot:

```text
$ rustc --print sysroot
/Users/<user>/.rustup/toolchains/stable-x86_64-apple-darwin
```

And this directory existed and contained Rust libraries:

```sh
SYSROOT="$(rustc --print sysroot)"
ls "$SYSROOT/lib/rustlib/riscv32imac-unknown-xous-elf/lib/"
```

The lesson is: the generic rustup target listing was not a sufficient diagnostic for this custom Xous setup. Check the Xous `xtask` setup and the actual target sysroot path. Do not blindly run `rustup target add riscv32imac-unknown-xous-elf`; use the repository's supported toolkit command for the pinned checkout.

The repository's `.cargo/config.toml` also matters. In the observed checkout it included global `crossbeam_no_atomic_64` configuration and target-specific curve25519 backend cfgs for Xous and generic `unknown-none`. Do not copy target flags from another Xous revision without checking the local file.

## 3. Host tests: use for portable logic

Example from the BaoBaB Welcome application:

```sh
cd ~/Documents/Code/BaoBAB
cargo test -p baobab-welcome
```

This runs native tests for portable modules, including framebuffer geometry, display state transitions, mock e-paper controller transport, GPIO lease policy and mock SoftSPI behaviour.

Observed 5 December 2026 result after adding the GPIO lease policy:

```text
running 55 tests
...
test result: ok. 55 passed; 0 failed; 0 ignored
```

This validates those host-executable tests only. The SoftSPI tests use a mock I/O adapter; they do not toggle the physical Baochip pins.

### Why a native HAL test may fail before reaching the changed code

The following command was attempted on macOS:

```sh
cargo test -p bao1x-hal --features board-dabao
```

It failed while compiling `utralib`, with thousands of errors resembling:

```text
cannot find type `Register` in the crate root
cannot find `Field` in the crate root
```

The inspected `utralib/src/lib.rs` contains:

```rust
pub mod generated;
#[cfg(not(any(windows, unix)))]
pub use generated::*;
```

On macOS, `unix` is true, so the generated module is not re-exported at the crate root. Bao1x generated definitions refer to `crate::Register` and `crate::Field`. This native-host build configuration therefore failed inside generated register code, before it could validate the changed HAL implementation.

Do not edit thousands of generated register definitions to silence this host-only failure. Use a suitable host-testable pure helper for logic tests, and cross-compile the real HAL for the Xous target.

## 4. Cross-compile the Baochip HAL for Xous

The observed target is:

```text
riscv32imac-unknown-xous-elf
```

For the checked-out Baochip Dabao HAL, the following command succeeded:

```sh
cd ~/Documents/Code/xous-core

cargo check \
  -p bao1x-hal \
  --features "board-dabao security" \
  --target riscv32imac-unknown-xous-elf
```

Why both features were needed in this checkout:

- `board-dabao` selects the Dabao board configuration and enables `utralib/bao1x`.
- `security` enables the HAL's `hardening` and `sigcheck` modules. Without it, the compiler reported unresolved `crate::hardening` and `crate::sigcheck` references in the Bao1x HAL source.

The successful run compiled/checked `utralib`, `bao1x-api`, Baochip cryptography dependencies, and `bao1x-hal`, then finished successfully.

Observed warnings:
- `masked_bank_value` was reported as unused in the non-test target. In this patch it was a pure helper used only by unit tests, while the production masked write used the equivalent expression inline. This is a code-cleanliness warning, not a failed cross-compile; the helper can be gated with `#[cfg(test)]` or the test can be refactored.
- Cargo also reported existing unused dependencies `either` and `linked_list_allocator`. These did not fail the check and should not be removed as part of an unrelated hardware patch.

A successful `cargo check` is not a full firmware build: it does not link and package all services/apps/loader/kernel into UF2 images.

## 5. Full Dabao Xous image build

For a complete image build, use the repository's `xtask` configuration rather than trying to manually reproduce all package features:

```sh
cd ~/Documents/Code/xous-core
cargo xtask dabao dabao-console
```

This is the command recorded in the main bring-up notebook. It selects the Dabao image configuration and the console app. Inspect the output and the exact checkout's `xtask` implementation if packaging fails.

The notebook records a packaging-path issue for a particular Xous revision involving the generated `SVD_PATH` file. That workaround is revision-specific; inspect the generated manifest and the current `xtask` source before applying it. Do not blindly create symlinks or copy generated manifests from another build.

A complete image build should produce the appropriate `loader.uf2`, `xous.uf2`, and `apps.uf2` artifacts in the configured target release directory. Verify filenames, sizes and SHA-256 hashes before any update procedure. Building images does not imply that they have been flashed.

## 6. Hardware-in-the-loop testing

Only test physical hardware after the relevant target code builds and a recovery path is ready.

For an e-paper transport, separate the evidence:
1. GPIO setup and idle levels.
2. SCK mode, bit order and measured frequency.
3. CS and DC framing.
4. RESET pulse and controller initialization.
5. BUSY assertion and release with bounded timeout.
6. Full refresh.
7. Regional refresh and required post-activation rewrite.
8. Bidirectional data-pin turnaround and controller RAM readback.
9. Failure cleanup and recovery.

A mock transport test proves the driver's requested sequence, not the voltage waveform or panel response. Use the documented wiring plan and measured known-good baseline. Do not infer a successful physical test from a successful compile.

For audio, haptics, buttons, RNG or cryptographic self-tests, likewise distinguish:
- software API returned success;
- register or pin readback;
- externally measured waveform/output;
- end-to-end functional test.

Do not expose secret material in diagnostic logs. For cryptographic self-tests, use known-answer tests and report pass/fail metadata, not private keys or raw entropy.

## 7. How to interpret common errors

| Symptom | Likely meaning | Correct next step |
|---|---|---|
| `Register` / `Field` missing in `utralib` on macOS host build | Host cfg prevents generated register re-exports; not necessarily a source regression | Cross-check with the Xous target; don't edit generated files |
| `crate::hardening` or `crate::sigcheck` missing | Required HAL `security` feature not enabled for this command | Check package feature definitions; use the correct board + security feature set |
| Custom Xous target absent from `rustup target list` | The generic list may not describe the repository-managed custom target setup | Run `cargo xtask install-toolkit`, inspect `rustc --print sysroot` and the target lib directory |
| `cargo check` passes but firmware packaging fails | Type-checking succeeded; a later linker/packaging/artifact step failed | Inspect the first actual packaging error and `xtask` for the pinned revision |
| Host mock passes but physical peripheral fails | The mock did not model the electrical, timing, wiring or silicon behaviour | Measure the physical signal and verify pin mux, power, BUSY/IRQ and controller state |

Always diagnose the **first meaningful compiler error**, not the final summary line after thousands of cascading errors.

## 8. Suggested developer checklist

Before calling a hardware feature complete:

- [ ] Record Xous commit, board revision and toolchain.
- [ ] Run relevant native unit tests.
- [ ] Run the package's Xous-target `cargo check` with the actual board/security features.
- [ ] Run the full `cargo xtask` image build when integration changes affect firmware packaging.
- [ ] Inspect warnings and distinguish new warnings from existing dependency warnings.
- [ ] Verify artifact hashes and preserve a known-good firmware recovery set before flashing.
- [ ] Run the physical test with documented wiring and measured signals.
- [ ] Record exactly what was tested and what remains unverified.

## 9. Session record: 5 December 2026

The following is a reproducible record from the current Dabao development session, not a claim that every Xous revision uses identical flags:

| Check | Command | Result |
|---|---|---|
| BaoBaB application tests | `cargo test -p baobab-welcome` | 55 passed, 0 failed |
| Native HAL test attempt | `cargo test -p bao1x-hal --features board-dabao` | Failed in host `utralib` generated register exports before reaching HAL tests |
| Xous toolkit check | `cargo xtask install-toolkit` | Completed; no config/locale change needed; custom target libraries present |
| Baochip HAL target check | `cargo check -p bao1x-hal --features "board-dabao security" --target riscv32imac-unknown-xous-elf` | Finished successfully with warnings |
| Physical e-paper test from this command | — | Not performed |

The successful cross-check is the important correction: **we had the custom Xous target available; the first failed command was a native-host build with an unsuitable feature/platform combination, not proof that the Xous toolchain was missing.**
