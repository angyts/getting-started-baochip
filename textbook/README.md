# Baochip textbook

A practical course for software developers, using C/Rust analogies and BaoBAB as a running example.

Chapters 1–20 consolidate the earlier lessons; 21–30 extend the curriculum. Earlier chapters are reconstructed summaries rather than verbatim chat transcripts. Examples are educational, not verified board drivers. Do not flash or provision hardware based on illustrative addresses. Use disposable testnet keys only.

## Expanded reading material

For practical macOS commands and the distinction between host tests, Xous cross-compilation, full image builds and physical validation, see [Build and test workflows](../BUILD_AND_TEST_WORKFLOWS.md).

Read these volumes in order, or jump directly to the topic you need. The original chapter summaries below serve as a quick revision guide.

| Volume | Chapters |
|---|---|
| [Foundations](01-foundations.md) | 1–4 |
| [Operating systems](02-operating-systems.md) | 5–8 |
| [Security and silicon](03-security-and-silicon.md) | 9–12 |
| [Electronics and PCB design](04-electronics-and-pcb.md) | 13–16 |
| [Audio, displays and USB](05-peripherals.md) | 17–19 |
| [Firmware and advanced systems](06-firmware-and-advanced.md) | 20–30 |

The expanded volumes include worked examples, diagrams and review answers. They are study notes rather than a verbatim transcript; code has not been compiled or tested on Dabao.

## Contents

- [01. Understanding the SoC](#01-understanding-the-soc)
- [02. GPIO and memory-mapped IO](#02-gpio-and-memory-mapped-io)
- [03. Interrupts, polling and timers](#03-interrupts-polling-and-timers)
- [04. DMA, buffers, FIFOs and BIO](#04-dma-buffers-fifos-and-bio)
- [05. CPU registers, stacks, heaps and pointers](#05-cpu-registers-stacks-heaps-and-pointers)
- [06. Privilege levels and system calls](#06-privilege-levels-and-system-calls)
- [07. Virtual memory and MMU](#07-virtual-memory-and-mmu)
- [08. Processes, threads and scheduling](#08-processes-threads-and-scheduling)
- [09. Boot and secure boot](#09-boot-and-secure-boot)
- [10. Cryptography and key storage](#10-cryptography-and-key-storage)
- [11. Physical security](#11-physical-security)
- [12. Digital logic, RTL and silicon](#12-digital-logic-rtl-and-silicon)
- [13. Internal buses and clock domains](#13-internal-buses-and-clock-domains)
- [14. Digital signals and external buses](#14-digital-signals-and-external-buses)
- [15. Power electronics](#15-power-electronics)
- [16. PCB design](#16-pcb-design)
- [17. Audio and haptics](#17-audio-and-haptics)
- [18. Displays and rendering](#18-displays-and-rendering)
- [19. USB and secure host communication](#19-usb-and-secure-host-communication)
- [20. Embedded Rust and firmware](#20-embedded-rust-and-firmware)
- [21. RISC-V assembly and debugging](#21-risc-v-assembly-and-debugging)
- [22. Caches, ordering and DMA coherency](#22-caches-ordering-and-dma-coherency)
- [23. BIO programming in depth](#23-bio-programming-in-depth)
- [24. Real-time systems and watchdogs](#24-real-time-systems-and-watchdogs)
- [25. Persistent storage and crash consistency](#25-persistent-storage-and-crash-consistency)
- [26. Debugging, profiling and testing](#26-debugging-profiling-and-testing)
- [27. Wallet architecture and threat modelling](#27-wallet-architecture-and-threat-modelling)
- [28. Release engineering and reproducibility](#28-release-engineering-and-reproducibility)
- [29. Low-power design and battery systems](#29-low-power-design-and-battery-systems)
- [30. Capstone: a reproducible BaoBAB](#30-capstone-a-reproducible-baobab)

## 01. Understanding the SoC

CPU executes instructions; SRAM is volatile working memory; RRAM retains data. Baochip advertises RV32IMAC at 350 MHz, 2 MiB SRAM and 4 MiB RRAM. A SoC combines processors, memory and peripherals.

### Practical exercise

Compare a C local array with a persistent file. Neither a pointer nor a file name tells you the physical storage technology.

### Review question

Why does SRAM lose data when power is removed?

---

## 02. GPIO and memory-mapped IO

A peripheral register is a hardware interface reached through an address. GPIO direction, output and input are distinct. Pin mux selects the peripheral connected to a pad.

### Practical exercise

`gpio_write(pin, 1);` may become a store instruction. Never use an invented register address on hardware.

### Review question

Why can a correct GPIO write fail when the pin is assigned to SPI?

---

## 03. Interrupts, polling and timers

Polling repeatedly checks a condition; an interrupt requests CPU attention. Timers count clock ticks and can trigger events. Mechanical buttons bounce.

### Practical exercise

Compare `while (!ready()) {}` with an event callback. Keep interrupt handlers short; defer expensive work.

### Review question

Why is polling wasteful when a button is rarely pressed?

---

## 04. DMA, buffers, FIFOs and BIO

DMA moves data without CPU instructions for every byte. FIFO preserves arrival order; ring buffers reuse storage. Baochip BIO has four programmable I/O cores, not four additional general-purpose Xous CPUs. Shared resources and access permissions matter.

### Practical exercise

At 16 kHz mono 16-bit PCM, 8192 bytes hold 256 ms. Test producer/consumer wraparound and underrun on a Mac.

### Review question

Why must a DMA buffer remain valid until transfer completion?

---

## 05. CPU registers, stacks, heaps and pointers

Registers hold immediate CPU state. The stack supports calls and locals; the heap supports dynamic allocation. Pointers identify addresses, not necessarily physical addresses.

### Practical exercise

Trace `int add(int a,int b){return a+b;}` through argument registers, ALU and return value. Not every call needs a stack frame.

### Review question

Why is returning a pointer to an expired local variable unsafe?

---

## 06. Privilege levels and system calls

RISC-V machine, supervisor and user modes restrict operations. A system call traps into privileged code. Xous is a Rust microkernel with services and IPC.

### Practical exercise

Compare a syscall with an API request that crosses a trust boundary. The kernel validates arguments and permissions.

### Review question

Does Rust unsafe grant machine-mode privileges? No.

---

## 07. Virtual memory and MMU

Page tables map virtual pages to physical pages and permissions. The MMU performs translation; a TLB caches translations. Two processes can use the same virtual pointer while reaching different physical memory.

### Practical exercise

Draw process A virtual 0x1000 -> physical page A and process B virtual 0x1000 -> physical page B. Shared mappings are deliberate exceptions.

### Review question

Why can an invalid pointer trigger a page fault?

---

## 08. Processes, threads and scheduling

Processes provide address-space isolation; threads are execution contexts. Scheduling and context switching multiplex CPU time. Mutexes coordinate shared access; races occur when ordering changes outcomes.

### Practical exercise

Model `counter++` as read, add, write; interleave two threads to demonstrate a lost update.

### Review question

Why does a mutex need to protect the entire read-modify-write operation?

---

## 09. Boot and secure boot

Reset begins at a hardware-defined entry. Boot stages initialise memory and load or authenticate later stages. Hashes identify bytes; signatures authenticate them relative to a trusted key. Rollback protection needs separate policy.

### Practical exercise

Compare signed firmware to a signed Git release, but with a hardware-rooted trust policy. Do not change provisioning or irreversible locks for practice.

### Review question

Why can a correctly signed old firmware still be dangerous?

---

## 10. Cryptography and key storage

TRNGs obtain entropy from physical processes; conditioning and health checks matter. AES encrypts symmetrically, SHA hashes, public-key signatures prove possession of a signing key. Hardware accelerators perform supported operations; do not assume secp256k1 acceleration or non-exportability.

### Practical exercise

Generate disposable test keys using reviewed libraries. Never log seeds or implement production crypto yourself.

### Review question

Why does encrypting a key not help if its encryption key is exposed?

---

## 11. Physical security

Glitches and fault injection disturb hardware; side channels observe leakage. ECC detects/corrects specified error patterns. Meshes and sensors can detect interference; monotonic counters can support rollback prevention.

### Practical exercise

Simulate a bit flip with `data ^= 0x10;` and compare parity before and after. Never deliberately disturb supply voltage or advance real security counters.

### Review question

Why does memory safety not guarantee resistance to physical faults?

---

## 12. Digital logic, RTL and silicon

Transistors form gates; flip-flops store bits. RTL describes clocked state and combinational logic. Synthesis creates a netlist; place and route creates physical layout. FPGAs are configurable; ASIC logic is manufactured. IRIS enables limited physical inspection, not proof of every transistor or firmware byte.

### Practical exercise

Half adder: `sum=a^b; carry=a&b;`. Verilog counter: `always @(posedge clk) count <= count + 1;`. Simulate with Icarus Verilog or Verilator.

### Review question

Why does a synthesized counter not need a CPU?

---

## 13. Internal buses and clock domains

AXI, AHB and APB are AMBA interconnect protocols with different complexity. Address decoders route MMIO. SVD describes registers; Xous UTRA provides named access. Clock dividers, gating and synchronizers manage timing. Some Baochip third-party interconnect IP is closed.

### Practical exercise

Trace a driver call through UTRA, SVD and available RTL. Check clock enable, reset, mux and ownership before blaming wiring.

### Review question

Why can a peripheral fail even with the correct register address?

---

## 14. Digital signals and external buses

Logic thresholds are voltage ranges. Floating inputs need a defined bias. Push-pull drives high or low; open drain pulls low or releases. I2C uses pull-ups; SPI uses clock, data and chip select. ACK indicates reception, not full functionality.

### Practical exercise

With power disconnected check continuity; powered use DC voltage mode to check supply and idle bus. DRV2605L uses 7-bit address 0x5A. Do not connect opposing outputs or apply unverified voltages.

### Review question

What pulls released I2C SDA high?

---

## 15. Power electronics

V=IR and P=VI. LDO loss is approximately (Vin-Vout)*I; buck converters switch energy more efficiently. Capacitors buffer transient charge; ground is a reference and return path. Brownouts can reset the CPU.

### Practical exercise

Sequence haptics, display and audio to reduce overlap; verify each rail and startup surge. Measure voltage across supply, never place an ammeter across power. Capacitor droop approximates I*t/C.

### Review question

Why is a 3 A supply not automatically forcing 3 A through a device?

---

## 16. PCB design

Schematics define connectivity; footprints define physical pads; nets become copper traces. Vias connect layers; ground planes provide return paths. ERC and DRC check rules, not functional correctness. Gerbers and drills describe fabrication; BOM and placement files support assembly.

### Practical exercise

Start with a joystick breakout or removable Dabao carrier in KiCad. Verify dimensions, pinouts and clearances before ordering. Bring up one peripheral at a time.

### Review question

How can unrelated traces cross without shorting?

---

## 17. Audio and haptics

ADC samples analogue signals; DAC produces analogue outputs. PWM varies duty cycle. PCM is an array of samples; I2S carries audio using bit clock, word select and data. MAX98357A is a digital-input Class-D amplifier. ERM rotates an eccentric mass; LRA oscillates near resonance.

### Practical exercise

16 kHz x 16 bits mono = 32,000 bytes/s. Two 32-bit I2S slots require 1.024 MHz BCLK at 16 kHz. Speaker connects across OUT+ and OUT-, not ground. Verify actuator type and power ratings.

### Review question

Why is host-generated spoken transaction data not trusted review?

---

## 18. Displays and rendering

A framebuffer stores pixels; bitmaps pack monochrome pixels into bits. E-ink moves charged pigments and retains images without power. Controller refresh and SPI transfer are separate; partial refresh may accumulate ghosting. Fonts rasterize glyphs.

### Practical exercise

For illustrative 250x122 row-aligned monochrome display: stride=32, size=3904 bytes. Pixel index=y*stride+x/8; mask=0x80>>(x%8). Measure rendering, transfer and BUSY separately.

### Review question

Why must signing remain disabled if trusted display refresh fails?

---

## 19. USB and secure host communication

USB-C is a connector specification; USB 2.0 HS signals at 480 Mbps. Differential D+/D- signals carry data. Host enumerates descriptors, configurations, interfaces and endpoints. IN/OUT are host-relative. CDC ACM, HID and bulk interfaces are transport options.

### Practical exercise

Run `system_profiler SPUSBDataType` and `ls /dev/cu.*` on macOS. Frame messages with bounded lengths and explicit byte order. Bind physical approval to immutable signing digest; reject replacement, reset and disconnect.

### Review question

Why does encrypted USB not make a compromised host trustworthy?

---

## 20. Embedded Rust and firmware

no_std uses core without automatically linking std; alloc needs an allocator. PAC describes registers, HAL abstracts hardware, BSP describes board wiring. Volatile preserves MMIO access; unsafe requires programmer-established safety. Linker scripts place sections; ELF contains metadata, UF2 packages update blocks.

### Practical exercise

Compile a no_std library for riscv32imac-unknown-none-elf with rustc --emit=asm. This is not a bootable image. Use Xous-specific build instructions for real firmware. Mock I2C in host tests.

### Review question

Why is volatile not a mutex or privilege escalation?

---

## 21. RISC-V assembly and debugging

RV32 load/store architecture uses registers x0-x31. `lw` loads, `sw` stores, `add` computes, branches change PC. ABI uses a0-a7 for arguments, ra for return, sp for stack. CSRs expose privileged state; traps handle exceptions and interrupts.

### Practical exercise

Compile an addition function and inspect assembly; compare debug and optimized output. Inspect ELF with rust-objdump. Do not assume exact compiler output or CSR accessibility.

### Review question

Why might optimized code omit a local variable or stack frame?

---

## 22. Caches, ordering and DMA coherency

Caches reduce memory latency. Cache lines, write buffers and ordering affect device visibility. Atomics and fences have different roles from volatile. Noncoherent DMA may require platform-specific cache maintenance.

### Practical exercise

Draw CPU cache -> SRAM -> DMA. Simulate stale data using two arrays. Verify actual Baochip cache and DMA rules before applying maintenance operations.

### Review question

Why can a DMA engine see old data even after a CPU write?

---

## 23. BIO programming in depth

BIO programs implement timing-sensitive I/O using programmable cores and shared hardware resources. Instruction memory, FIFO flow, pin ownership and timing constraints must be checked against the actual RTL and documentation.

### Practical exercise

Use the official BIO simulator; begin with clock-only tests, then inspect waveforms. The repository records pin readback and divider-derived I2S frequencies, not measured audio success.

### Review question

Why is a reported clock frequency not proof of valid I2S waveforms?

---

## 24. Real-time systems and watchdogs

Latency is time to respond; jitter is variation; deadlines constrain completion. Watchdogs detect failure to make progress. Priority inversion and blocking can affect responsiveness.

### Practical exercise

Model an audio consumer with a fixed deadline and a slow e-ink refresh. Use bounded queues, timeout and cancellation tests.

### Review question

Why should a watchdog not be fed unconditionally by a stuck task?

---

## 25. Persistent storage and crash consistency

Nonvolatile storage has endurance and write granularity limits. Journaling, versioned records and checksums help detect incomplete updates. Authentication is separate from corruption detection.

### Practical exercise

Simulate interrupted writes to two versioned records in files on a Mac. Never experiment with protected RRAM regions or real security counters.

### Review question

How can a reset between two writes leave an inconsistent state?

---

## 26. Debugging, profiling and testing

Unit tests validate logic; integration tests validate interfaces; hardware-in-loop tests validate real behaviour. Logs, disassembly, logic analysers and oscilloscopes reveal different layers. Fuzz parsers with bounded inputs.

### Practical exercise

Inject fake display timeout and malformed USB packets; assert no signature is produced. Measure timing instead of guessing.

### Review question

Why does a passing simulator test not prove physical hardware timing?

---

## 27. Wallet architecture and threat modelling

Define assets, adversaries and trust boundaries. Treat host simulation, ENS and audio as untrusted unless independently authenticated. Parse transaction bytes on device, display verified fields, bind approval to digest and protect keys.

### Practical exercise

Use disposable testnet keys and fictional transactions. Test substitution, stale display, reset, replay and cancellation. Never use real funds during development.

### Review question

What must be true before the signer releases a signature?

---

## 28. Release engineering and reproducibility

Pin toolchains and dependencies, record source revisions, build artifacts and hashes. Reproducibility helps compare outputs but does not establish safety. Signed releases and rollback policy are separate.

### Practical exercise

Record build commands, board revision, firmware hash and test results; compare two clean builds. Do not provision irreversible security settings without a recovery plan.

### Review question

Why is a reproducible malicious build still malicious?

---

## 29. Low-power design and battery systems

Sleep modes reduce activity; wake sources restore execution. Battery energy is measured in Wh; charging and protection require suitable circuitry. E-ink retains static images.

### Practical exercise

Estimate runtime from measured average power, not peak alone. Design battery power path with qualified charging/protection and verify voltage range.

### Review question

Why is a nominal 3.7 V cell not a regulated 3.3 V supply?

---

## 30. Capstone: a reproducible BaoBAB

Combine a bounded USB parser, isolated signer, trusted display, physical confirmation, haptics and optional audio. Use staged integration and documented limitations.

### Practical exercise

Demonstrate a disposable testnet transaction, reject a substituted transaction, record power and display timing, publish source and test evidence. Do not claim production wallet security without independent review.

### Review question

Which claims are demonstrated, simulated, or still unverified?

## References

- [Baochip Coder's Guide](https://baochip.github.io/baochip-1x/)
- [Baochip RTL](https://github.com/baochip/baochip-1x)
- [BIO simulator](https://github.com/baochip/bio-sim)
- [Xous](https://github.com/betrusted-io/xous-core)
- [Embedded Rust Book](https://docs.rust-embedded.org/book/)
- [RISC-V specifications](https://riscv.org/technical/specifications/)
- [USB specifications](https://www.usb.org/documents)
- [KiCad](https://www.kicad.org/)

These are reference entry points, not a claim that every board-specific statement has been independently audited.
