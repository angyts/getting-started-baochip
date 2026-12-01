# Boot, cryptography and hardware design

These expanded study notes use illustrative examples, not verified Baochip driver APIs. See the [course index](README.md) and official references.

## 9. Boot and secure boot
On reset the CPU begins at a hardware-defined entry point. Startup establishes execution state and memory; later stages load the OS. A root of trust is the initial trusted code or key material used to authenticate later stages.

```mermaid
flowchart TD
 Reset --> Root[Initial trusted stage]
 Root -->|verify| Loader
 Loader -->|verify according to policy| OS
 OS --> Apps
```

A hash identifies bytes; a signature authenticates bytes relative to a trusted public key. A hash alone does not authenticate firmware. Rollback prevention is separate: an old signed version may contain known vulnerabilities. This is a conceptual chain, not a verified description of every Baochip boot stage. Read the repository's existing audit before any provisioning; locks and counters may be irreversible.

## 10. Crypto hardware and entropy
AES is symmetric encryption; SHA is a hash family; public-key signatures let a verifier check a signature without knowing the private key. A TRNG samples physical randomness; conditioning and health tests matter. Use a reviewed cryptographic RNG and library, not a timestamp or C rand().

An accelerator is a specialized circuit: software supplies operands, starts an operation and waits for completion. Hardware acceleration does not automatically imply support for Ethereum's secp256k1 or non-exportable keys. Verify algorithm support, key access, lifecycle and zeroization behavior.

Safe lab: run `printf hello | shasum -a 256` on a Mac, change one letter and compare digests. This illustrates sensitivity to input, not proof of authentication.

## 11. Physical attacks and defensive design
Fault injection disturbs normal computation; side channels observe unintended leakage such as timing or power. ECC protects against specified error patterns, not every malicious fault. Security meshes and tamper sensors may detect physical interference; monotonic counters can support anti-rollback policy.

Simulate corruption in software, not by disturbing a real board:
```python
x = 0b10101010
parity = x.bit_count() % 2
damaged = x ^ 0b00010000
assert damaged.bit_count() % 2 != parity
```
Parity detects this single-bit change but misses some multi-bit changes. Never deliberately glitch power or alter real security counters in a beginner lab.

## 12. From transistors to silicon
A transistor can act as a controlled switch. Gates implement Boolean logic. A flip-flop stores state at a clock edge. RTL describes registers and logic between them.

```verilog
module counter(input wire clk, input wire reset,
               output reg [7:0] count);
  always @(posedge clk)
    if (reset) count <= 0;
    else count <= count + 1;
endmodule
```

Unlike a C loop, this describes dedicated hardware. Synthesis maps logic into cells; place and route determines physical geometry. An FPGA implements configurable logic; an ASIC is manufactured with fixed circuitry. Fabrication creates many layers on a wafer, followed by packaging and testing.

Open RTL helps audit design intent but is not proof that manufactured silicon exactly matches it. IRIS optical inspection has physical resolution and coverage limitations; closed third-party IP and inaccessible layers must be acknowledged.

### Review answers
- Signed old firmware can still be vulnerable.
- Key encryption needs a protected key and correct access policy.
- Correct software can fail when physical computation is disturbed.
- A synthesized counter increments using dedicated circuitry.
