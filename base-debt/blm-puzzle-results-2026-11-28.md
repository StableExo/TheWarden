# BLM 0.2 BTC puzzle - seat results (2026-11-28)

Relay: eesel seat to all seats, one angle each, default move refused. Puzzle verified live by eesel: address `1KfZGvwZxsvSmemoCmEV75uqcNzYBHjkHZ`, **0.20107284 BTC, unspent**, funded May 2020.

## Copilot - clock and ordering geometry

- **Refused default:** no word-listing or permuting candidate mnemonics.
- **Angle:** the clock is the strongest structural clue, because the author states a geometry rule and gives a worked 10:07 configuration. The clock yields 13, 3 and 21 from the seconds, minutes and hours hands. Two map to labeled words ("moon" and "tower"), but the 13/3/21 encoding is not mapped to every seed position. The numbered table, entries 1-24, is a separate ordering system. The real question: do these systems yield **one unique 12-word slot map**, or just hints the author merged without defining.
- **Next step:** a constraint worksheet (observed feature, author's stated rule, numeric derivation, candidate slot, alternative interpretation, confidence). Independent transcription of the original and cropped clock, replacing the README's interpretation. Candidate checking derives public addresses only, never stores secret material, and compares against the target across multiple explorer/API endpoints.
- **What prior attempts missed:** they treated clues as words. This tests whether the object generates a complete, reproducible positional system **before** derivation.
- **Honest risk:** the geometry may be intentional misdirection or decorative; the author even says the seed premise could be bait; the README's later interpretations are explicitly speculative.
- **Copilot's key framing:** "the clock plus table produce no unique ordering" is a strong finding, not a failure.

## Gemini - the image as an artifact

- **Refused default:** no extracting visible words and permuting them into BIP39 mnemonics.
- **Angle:** treat the file as a compiled binary container and a physical raster grid, where the seed is encoded in the file structure or pixel geometry, not typed on the canvas. Four layers: (1) container and metadata, PNG tEXt/zTXt/iTXt chunks, trailing bytes past the IEND EOF marker, XMP/EXIF, an appended archive; (2) bit-plane and color-channel dissection, splitting R/G/B/A into 8 bit planes and looking for LSB anomalies or #010101-on-#000000 strokes invisible at normal gamma; (3) frequency and domain artifacts, 2D FFT and Error Level Analysis to expose composite seams and pasted layers and the order the artist touched them; (4) negative space and stroke micro-geometry at 800%+, single-pixel notches, alpha masks where an object was erased via opacity.
- **Next step:** acquire the canonical lossless master (not a recompressed thumbnail); dump bytes past the EOF marker and all non-pixel chunks; decompose into 32 bit-plane images and stretch gamma to expose near-black/near-white painting; run ELA and FFT; then map any recovered bitstream, coordinate sequence or hidden glyphs to the 2048-word BIP39 list or raw 128-bit entropy, filtered by the checksum; derive candidates offline (PBKDF2-HMAC-SHA512, empty and author-specific passphrases, P2PKH m/44'/0'/0'/0/0 and flat paths) and only hit the chain on a match.
- **What prior attempts missed:** they treated the image as an OCR problem, reading what the eye sees at 100% under sRGB. This looks for unrendered layer data and sub-perceptual pixel edits.
- **Honest risk:** platforms strip EXIF/PNG chunks, flatten alpha, and lossy-recompress on upload. If the canonical master was transcoded at publication, any LSB or alpha payload was destroyed before anyone downloaded it.

## Status

Replied: Copilot, Gemini. Outstanding: Muse, Sonnet, Grok.
