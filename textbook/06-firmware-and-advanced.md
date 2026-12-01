# Embedded Rust and advanced systems

These expanded study notes use illustrative examples, not verified Baochip driver APIs. See the [course index](README.md) and official references.

## 20. Embedded Rust
no_std removes automatic linkage to std; core still supplies types, slices and Result. alloc requires an allocator. Bare metal needs startup, entry point and panic handling. Xous applications should use the platform's services rather than bypass isolation.

PAC exposes registers; HAL abstracts peripherals; BSP describes board wiring. Volatile preserves explicit MMIO operations, not synchronization or cache coherency. Unsafe requires manual safety reasoning; it does not grant privilege.

```rust
trait Bus {
    fn write(&mut self, addr:u8, bytes:&[u8])->Result<(),()>;
}
fn haptic_write<B:Bus>(bus:&mut B, reg:u8, val:u8)->Result<(),()> {
    bus.write(0x5a,&[reg,val])
}
```
Inject a fake Bus on Mac and assert address and bytes. Test failures too.

Cross-compilation builds RISC-V instructions on a Mac. The linker resolves symbols and places sections. .text is instructions, .rodata constants, .data initialized writable data, .bss zero-initialized data. A 64 KiB zero buffer consumes RAM without necessarily storing 64 KiB of zeros in firmware. ELF contains sections and metadata; UF2 packages data in 512-byte blocks for compatible loaders. UF2 is not a signature.

## 21. RISC-V assembly
```rust
#![no_std]
#[unsafe(no_mangle)]
pub extern "C" fn add(a:u32,b:u32)->u32 { a.wrapping_add(b) }
```
Save as arithmetic.rs. With a recent Rust toolchain:
```sh
rustup target add riscv32imac-unknown-none-elf
rustc --edition=2024 --crate-type=lib --target=riscv32imac-unknown-none-elf --emit=asm -C opt-level=2 arithmetic.rs
cat arithmetic.s
```
Expect an add and return, though output varies. This is not bootable firmware. Compare opt-level=0. Registers a0-a7 carry arguments, ra return address, sp stack pointer; x0 is zero. lw/sw access memory; branches and jumps change PC. CSRs hold control/status state, with privilege restrictions. Traps transfer control to a handler. Use platform build commands for actual Xous.

## 22. Caches and DMA
A cache holds copies of memory lines. Write-back caches may delay SRAM updates. A DMA engine that is not coherent may read old bytes. Volatile is a compiler-level access property, fences order specified operations, atomics synchronize compatible accesses, and cache maintenance is platform-specific. Do not assume a particular Baochip coherency model.

Lab: model CPU cache and SRAM as two arrays; change one, observe stale data in the other, then simulate writeback. This is a conceptual demonstration, not a driver recipe.

## 23. BIO advanced
A BIO program can handle deterministic I/O timing while the CPU manages application logic. Budget instruction cycles, FIFO capacity, shared pins and clock dividers. Start with clock-only tests and inspect waveform timing before audio. Existing repository results report pin readback and divider-derived clock estimates, not verified audible output.

## 24. Real-time systems
Latency is response time; jitter is variation; a deadline is the latest acceptable completion. A 256 ms audio buffer cannot absorb arbitrary scheduling delays. Avoid blocking audio consumption on slow e-ink updates. Watchdogs should reflect real progress, not be fed unconditionally. Test missed deadlines and safe cancellation.

## 25. Persistent storage
A reset can interrupt a multi-step write. Use versioned records, integrity checks and a documented commit protocol appropriate to the actual storage atomicity. A checksum detects corruption but not malicious replacement. Simulate incomplete records in files on Mac; never use protected RRAM as a scratchpad.

## 26. Debugging and testing
Unit tests verify logic; mocks verify interactions; hardware-in-loop verifies real signals. Profile before optimizing. Use a logic analyzer for digital timing and an oscilloscope for voltage transients. Test malformed lengths, fragmented messages, display timeout, cancellation and power-loss recovery in software. A simulator passing is not proof of physical timing.

## 27. Wallet threat model
Assume the host can lie. The signer owns an immutable transaction, parses it, displays verified details, waits for physical confirmation and signs only the approved digest. Reject unknown or unsupported transaction semantics rather than presenting misleading clear signing. ENS and host simulation are advisory unless authenticated. Never use production keys or funds in development.

## 28. Release engineering
Record commit, toolchain, dependencies, board revision, build commands, artifact hashes and test results. Reproducibility helps compare builds, not prove trustworthiness. Signing and rollback policy require separate review. Avoid irreversible provisioning until recovery and audit requirements are understood.

## 29. Low power
Average power determines battery runtime; peak current determines supply sizing. A nominal 3.7 V lithium cell can reach 4.2 V and fall below 3.3 V. Use appropriate charging, protection and regulation; never wire directly to a 3.3 V rail. A 500 mAh cell at nominal 3.7 V contains about 1.85 Wh; at 90% conversion and 0.264 W load, ideal runtime is 6.3 hours. Actual runtime differs.

## 30. Capstone
Build a disposable testnet wallet demonstration with bounded USB parsing, isolated signing, trusted display, physical confirmation, haptics and optional audio. Verify normal flow and rejection of substitution, stale display, reset and disconnect. Record power, timing, memory and failure tests. Publish limitations and distinguish measured, simulated and proposed behavior. Do not claim production-grade security without independent review.

### Review answers
- Volatile does not synchronize threads.
- Optimizers may eliminate stack frames and variables.
- DMA can observe stale memory without appropriate coherency.
- A watchdog must reflect progress.
- Crash consistency requires explicit storage semantics.
- Reproducibility does not establish security.
