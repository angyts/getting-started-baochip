# Sound, movement, displays and USB

These expanded study notes use illustrative examples, not verified Baochip driver APIs. See the [course index](README.md) and official references.

## 17. Audio and haptics
ADC converts voltage to numbers; DAC converts numbers to analogue output. PWM switches between levels with variable duty cycle. At 3.3 V and 25% duty the ideal average is 0.825 V, not a constant pin voltage.

PCM stores successive signed samples. At 16 kHz mono 16-bit, one second takes 32,000 bytes. Sampling must exceed twice the highest retained frequency; filtering prevents aliasing. I2S uses BCLK, word select and data. Two 32-bit slots at 16 kHz require 1.024 MHz BCLK. Standard I2S delays the MSB one clock after word-select transition.

```python
import math, struct, wave
with wave.open("tone.wav", "wb") as f:
    f.setparams((1, 2, 16000, 0, "NONE", "not compressed"))
    f.writeframes(b"".join(struct.pack("<h", int(2000*math.sin(2*math.pi*440*i/16000))) for i in range(16000)))
```
Play on Mac with low volume using afplay tone.wav. MAX98357A is a digital-input Class-D amplifier; connect the speaker between OUT+ and OUT-, never either output to ground. ERM motors rotate an eccentric mass; LRAs oscillate near resonance. Verify the actual actuator before configuring DRV2605L. GPIO cannot directly power a motor.

## 18. E-ink graphics
A framebuffer is an image in memory. Electrophoresis moves charged pigments; bistability retains the image without continuous drive. SPI transfer and physical refresh are separate. Partial refresh can accumulate ghosting; supported modes depend on panel revision.

```c
#include <stdint.h>
#include <stdbool.h>
#define W 250
#define H 122
#define STRIDE ((W+7)/8)
uint8_t fb[STRIDE*H];
void pixel(int x,int y,bool black) {
    if(x<0 || x>=W || y<0 || y>=H) return;
    uint8_t mask=0x80>>(x%8);
    if(black) fb[y*STRIDE+x/8] |= mask;
    else fb[y*STRIDE+x/8] &= (uint8_t)~mask;
}
```
This illustrative layout uses 3904 bytes. Actual orientation and polarity may differ. A font glyph is a small bitmap or rasterized outline. Game state should be separate from the framebuffer. Dirty regions can reduce data transfer; physical refresh may still dominate. Double buffering prevents changing bytes during transfer. Always wait for completion before reusing a buffer.

Measure render time, SPI transfer time and BUSY duration separately. A display timeout must prevent wallet approval; an unplugged e-ink screen can show stale transaction data.

## 19. USB
USB-C is the connector; USB 2.0 High Speed is a 480 Mbps signaling mode. D+/D- form a differential pair. The host detects, resets, enumerates, reads descriptors, assigns an address and configures interfaces. IN means device to host; OUT means host to device. Control configures, bulk transfers reliably without guaranteed latency, interrupt transfers are scheduled, isochronous prioritizes timing.

CDC ACM exposes a virtual serial port; HID uses reports; custom bulk offers direct transfer control. None authenticates the host. Inspect macOS with system_profiler SPUSBDataType and ls /dev/cu.*.

```python
import struct
def encode(cmd, payload):
    if len(payload)>8192: raise ValueError("too large")
    return struct.pack("<BI", cmd, len(payload))+payload
def decode(data):
    if len(data)<5: raise ValueError("short header")
    cmd,n=struct.unpack("<BI",data[:5])
    if n>8192 or len(data)!=5+n: raise ValueError("bad length")
    return cmd,data[5:]
assert decode(encode(1,b"PING"))==(1,b"PING")
```
This is a complete-message decoder, not a streaming parser. Real code must handle fragmented/coalesced reads, bounded buffers, timeouts, unknown commands and state transitions. Bind approval to the exact reviewed digest. Host-generated audio and simulation results are untrusted.

### Review answers
- I2S carries PCM to the amplifier.
- Updating SRAM does not move pigment until refresh.
- USB CRC detects accidental errors, not malicious requests.
