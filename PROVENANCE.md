# Provenance

`M0LTE.Pocsag` is a POCSAG paging codec extracted from the
[pdn-soundmodem](https://github.com/packet-net/pdn-soundmodem) packet-radio modem. It is
implemented **spec-first** from the published protocol — CCIR Radiopaging Code No. 1
(ITU-R M.584-2) — with GPL implementations read only as cross-checks. **No code was
transcribed** from any of them, so the package is permissively relicensable and is shipped
**AGPL-3.0-or-later by choice** (matching the `M0LTE.*` family) rather than by any copyleft
obligation.

## Spec-first

The layout comes from the specification's own structure, and is confirmed by reproducing
the two published protocol constants bit-for-bit from their own data bits:

- 576-bit reversal preamble; batches of a frame-sync codeword + 16 codewords (8 frames × 2).
- Frame-sync `0x7CD215D8` and idle `0x7A89C197` codewords.
- BCH(31,21): generator `g(x) = x¹⁰+x⁹+x⁸+x⁶+x⁵+x³+1`, 21 data bits (bits 31..11), 10 check
  bits (bits 10..1) and an even overall parity bit (bit 0) — minimum distance 6, so ≤2-bit
  errors are corrected and all 3-bit errors are detected and rejected.
- Address split: the 18 high address bits in the codeword, the 3 low bits selecting the
  batch frame the address codeword occupies.
- LSB-first numeric BCD and 7-bit ASCII content packing.

Encoding the top 21 bits of the published frame-sync and idle constants reproduces both
words exactly — the discriminating check that pins the generator polynomial, check-bit
placement and parity against the spec.

| File | Provenance |
| --- | --- |
| `PocsagCodeword.cs` | The BCH(31,21) + even-parity codeword, from the spec structure. The syndrome-keyed ≤2-bit error table is this project's own construction. |
| `PocsagEncoder.cs` | Transmitter: preamble, batching, frame placement, content packing and 0.55·baud NRZ pulse-shaping — from the spec. Framing conventions the spec leaves loose (18-codeword preamble, numeric `0xC` space-nibble padding, alphanumeric zero-bit padding, function-bit conventions) follow the DAPNET transmitters and were verified against multimon-ng decodes. |
| `PocsagDecoder.cs` | Receiver: envelope-slicer front end, sync hunt in both polarities, BCH-corrected deframing. The audio chain (envelope-midpoint slicer + shared DPLL) is this project's own; the batch state machine and drop-sync-on-uncorrectable policy match multimon-ng's decode conventions. |
| `PocsagMessage.cs` | The transmit page model (numeric/alphanumeric/tone, RIC, function). |
| `PocsagPage.cs` | The received page model and the numeric/ASCII content readings. |
| `BitDpll.cs` | The symbol-clock recovery DPLL — this project's own implementation, in the Dire Wolf style (phase accumulator nudged toward zero on each observed transition). Bundled `internal`. |

## Cross-checks (read, not copied)

The following GPL implementations were **read during development** to confirm the
conventions the spec leaves loose; **no code was transcribed** from any of them:

- **multimon-ng** (GPL, Sailer/Önal) `pocsag.c` / `bch.c` — decode conventions: the numeric
  display charset, polarity ('0' = high frequency = positive baseband), the batch state
  machine, and the drop-sync-on-uncorrectable policy.
- **MMDVMHost** (GPL, G4KLX) `POCSAGControl.cpp` — transmit conventions: 18-codeword
  preamble, numeric `0xC` space padding, alphanumeric zero-bit padding, function bits.
- **DAPNET UniPager** (GPL) `generator.rs` — likewise for the transmit conventions. (Note:
  UniPager's BCH division runs one step past the data bits and does **not** reproduce the
  sync word; the spec / multimon-ng / MMDVMHost layout is what is implemented here.)

Validated live against **multimon-ng 1.3.0** — every page of a mixed transmission decodes
exactly at all three standard rates (see `PocsagMultimonTests`, which skips when
multimon-ng is not installed).

## Dependencies

- **`M0LTE.Dsp`** (AGPL-3.0-or-later) — the FIR filter / filter-design primitives the
  encoder and decoder audio chains use.
