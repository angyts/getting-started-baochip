# Foundations: silicon, memory and I/O

These expanded study notes use illustrative examples, not verified Baochip driver APIs. See the [course index](README.md) and official references.

## 1. What is inside the chip?
A CPU is a machine that fetches instructions, decodes them and changes registers or memory. A system-on-chip adds the other machinery needed to make a useful computer. Dabao is the board that supplies power and physical connections to Baochip, not the chip itself.

```mermaid
flowchart TD
 CPU[RV32 CPU] --> BUS[Interconnect]
 BUS --> SRAM[2 MiB SRAM]
 BUS --> RRAM[4 MiB RRAM]
 BUS --> IO[Peripherals and BIO]
 BUS --> CRYPTO[Crypto hardware]
```

The 350 MHz advertised CPU clock means 350 million clock cycles per second, not necessarily 350 million C statements. A cache miss, branch or memory access may take multiple cycles. RV32IMAC describes the instruction set: integer, multiply/divide, atomics and compressed instructions.

SRAM stores bits in powered transistor circuits. RRAM stores information using resistance states that persist without power. Flash instead commonly stores charge in transistor structures and requires erase operations at block granularity. RRAM is not unlimited-endurance RAM; consult the controller documentation for write granularity, ECC and protected regions. Never experiment on boot or key storage.

A 4 MiB firmware capacity is 4,194,304 bytes; 2 MiB SRAM is 2,097,152 bytes. The kernel and other services consume part of that memory.

## 2. GPIO and MMIO
A GPIO pin is an electrical interface, not a C variable. A register write can change a transistor in an output driver. Direction controls whether the pin drives or observes; pin multiplexing selects which internal peripheral is connected.

```c
// Pseudocode: not a real Baochip API.
gpio_configure(TEST_PIN, OUTPUT);
gpio_write(TEST_PIN, 1);
```

A CPU store to a mapped peripheral address travels through an address decoder to a register. Unlike SRAM, a register may have side effects. Some bits are read-only or write-one-to-clear. Do not blindly read-modify-write status registers.

## 3. Polling, interrupts and timers
Polling is like repeatedly querying an API. Interrupts are like notifications: hardware requests attention, the CPU saves enough state to enter a handler, and software acknowledges the event. A timer can generate periodic interrupts independently of the application.

```c
// Conceptual event loop.
while (running) {
    Event event = wait_for_event();
    if (event == BUTTON_PRESS) handle_button();
}
```

Mechanical switches bounce. A single press can produce multiple transitions. Debounce by accepting a stable state after an appropriate interval. Keep interrupt handlers short and defer slow display or audio work. A volatile flag is not sufficient synchronization for every concurrent design.

## 4. DMA, FIFO and BIO
A FIFO is a queue: first in, first out. DMA moves bytes between supported endpoints without the CPU copying each byte. The CPU still configures the transfer and handles completion. A buffer must remain owned by the transfer until completion, including any necessary cache maintenance.

BIO is programmable I/O: four specialized cores can implement timing-sensitive interfaces. They are not four additional general-purpose Xous application CPUs. Verify instruction memory, FIFO, pin and shared resource constraints in the official guide.

```mermaid
flowchart LR
 USB --> Buffer[SRAM ring buffer]
 Buffer --> BIO
 BIO --> AMP[I2S amplifier]
```

At 16 kHz, signed 16-bit mono consumes 32,000 bytes per second. An 8192-byte buffer holds 256 ms. A ring buffer wraps indices modulo capacity; full and empty must be distinguishable. On underrun, output silence rather than reading stale memory.

### Lab (Mac only)
Use Python collections.deque with a maximum capacity of 8. Explicitly reject writes when full (deque's default bounded behavior discards old entries). Alternate producer and consumer operations and assert order. Then test wraparound, full, empty and cancellation.

### Review answers
- SRAM loses state without power; RRAM retains resistance states.
- GPIO writes may not reach the pad if its mux selects another function.
- Interrupts avoid constant polling when events are infrequent.
- DMA requires stable buffer ownership until completion.
