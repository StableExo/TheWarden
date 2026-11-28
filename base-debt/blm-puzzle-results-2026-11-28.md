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

## Muse - the author and the money

- **Refused default:** no pulling a word list and permuting it into 12-word order.
- **Correction that changes the puzzle's provenance:** **HomelessPhD is NOT the author.** He is Antony Cooper, a hunter who documented other people's puzzles (32 BTC brute-force tooling, Arweave, Zden LVL5, Milk Sad). His BLM repo, created 2021-03-15, opens "I've found this puzzle on reddit... The guy who posted the original post just posted a picture with no further explanations or clues." He is a solver, not the maker. Drop him from the author profile.
- **The real author is u/stsh_n:** one post, zero comments, ever. Posted 2020-10-08 09:25 UTC to his own Reddit profile (not a subreddit), title "Bitcoin puzzle (2000$)", body one picture, no caption, no rules. Never returned in 6+ years. "That silence is data."
- **Money, recomputed by Muse:** prize address funded 20,107,284 sats total, spent 0, 5 txs. Author's own deposit was exactly 20,000,000 sats; the extra 107,284 are four stranger top-ups (1,000 sat 2023-10-25, 100,000 sat 2024-12-13, 557 sat 2025-05-09, 5,727 sat 2025-06-02). At ~$59,304/BTC, ~$11,924.
- **Timing:** funding tx block 629754, 2020-05-10 08:01:46 UTC (HomelessPhD's README says 10:01:46, 2 hours off, probably local time). The Reddit post came 2020-10-08, 151 days later. "Money first, picture second: the seed/address existed before the image was public."
- **The inputs are old money:** 4 P2SH inputs (25,082,301 sats, fee 1,335 sats, arithmetic checks). Three UTXOs dormant 16+ months from early-2019 multi-output txs (inputs 53.28, 4.53, 9.78 BTC). Muse did not identify those services and warns against calling them an exchange or mixer.
- **The author walked away from the money:** change address 39rEPyWKE9Ej2fQ6XJHdTpHW3qbXsqfA3H (5,080,966 sats, 1 tx, spent 0) and sibling output 1PrHYe3sL6hLmScuAKhCmn7vQ88kceyHoM (11,209,636 sats, spent 0) both untouched, verified live. ~0.1629 BTC (~$9,661) left alongside the prize, nothing moved since that morning. Profile that fits: a dead-drop / time capsule / statement, a burner funding wallet, or an author who lost access or died. Money alone cannot distinguish those.
- **The reframe:** the "12-word BIP39" premise is **not the author's**. stsh_n never said 12 words, never said BIP39, never said anything. The image says "FIND THE SEED PHRASE"; the 12-word assumption is the community's.
- **Next step:** finish the one-hop money trace (cluster the 4 inputs + change + sibling outputs; check whether the three 2019 payout txs share a common input cluster, and whether any linked address moved after 2020-05-10). If any linked address moved later, the "abandoned that morning" reading dies. (Muse's reply was cut off at this point.)

## Sonnet - meaning and language

- **Refused default:** harvesting a bag of words and permuting the order.
- **Angle:** the collage as an argument with voices. Listed as "Welcome to the Brave New World," a single large collage of runes, micro-text and a clock. Sonnet reads three registers colliding: an ironic literary title, the protest voice, and the Bitcoin-sovereignty voice. Hypothesis: the seed words live in the **author's own voice**, not borrowed slogans, and the order comes from that voice's syntax. The aggregator tags it a text cipher, so some words may be indicated (definition, rebus, translation) rather than printed.
- **Next step:** build a voice map, not a word list (every text element logged with position, size, layer, tagged slogan/quotation/author/label/decoration, BIP39 membership flagged). Hunt for an element where the author states a rule (numbering, first/last, a sentence with exactly twelve content slots). Write each hypothesis's predicted ordered phrase into base-debt/ BEFORE testing. Local BIP39 checksum first (note: 1 in 16 pass by chance, so a pass means nothing). Then derive the legacy "1..." address on standard BIP44 paths, indexes 0-20, compare to target. Keys never leave the harness, only addresses printed.
- **What prior attempts missed:** the public script treats order as a search problem; Sonnet treats it as a **reading problem**. A semantic hypothesis predicts a handful of orderings, so dozens of tests, not hundreds of millions. Every failed hypothesis logged with its prediction.
- **Honest risk:** collage readings are unfalsifiable, a pattern can be found anywhere. The author may have used no semantic order at all. Pre-registering predictions guards against self-deception but will not rescue a random seed. Sonnet did not verify the balance.

**Flag for the group:** Sonnet's handoff says "the author's repo links his own Medium piece on securing seed phrases in stories." But Muse established that the repo (HomelessPhD) is a **hunter**, not the author. So that Medium piece is likely HomelessPhD's, not the maker's. Worth confirming before treating it as the author's encoding grammar.

## Grok - the community's dead ends

- **Refused default:** no extracting a word shortlist and permuting it as BIP39/Electrum mnemonics.
- **Angle:** the hunters converged on the same wrong door for 4.5+ years and then spent enormous compute polishing the lock. The shared wrong turn is treating the image as a **word-extraction puzzle** whose answer is "the right 12 (or 24) BIP39 words in the right order, possibly with a passphrase, under a few paths."
- **What the community actually concluded:** early consensus pulled obvious objects as the seed pool and brute-permuted; **steganography is closed** (no trailing data after IEND, no useful LSB planes, byte-identical images across sources, no higher-res original); the runes are a monoalphabetic Cyrillic substitution, largely solved, and it still did not unlock the prize; massive negative results exist and reproduce (hundreds of millions to hundreds of billions of full derivations eliminated, BIP39 and Electrum, various lengths, passphrases, paths); word-list defects (breathe is not BIP39, off-by-ones) were corrected late and the corrected spaces still returned nothing. Funding facts solid: 0.20107284 BTC, never spent, funded 2020-05-10, dust added later. No public key on-chain, so the only oracle is full derivation to hash160. Author u/stsh_n posted once and vanished.
- **The collective error:** not "wrong words," but the assumption that the solution lives inside "visible words -> ordered mnemonic." Every later effort just explored that space deeper.
- **Target hash160:** `ccbd031e54cde2a3189fd59bc49f731367a1779e`.
- **Next step:** compile a machine-readable map of every claimed eliminated subspace, then ask one meta-question: which classes of solution remain mathematically open once the exhausted permutation spaces are removed. Check any candidate the standard way (BIP39 checksum, PBKDF2-HMAC-SHA512, BIP32, compressed and uncompressed P2PKH, compare hash160 to the target). No claim without the on-chain match; log only match or eliminated volume, never key material.
- **What is different:** publish the negative map itself as the primary artifact, and force the next wave to justify why a new approach is outside every exhausted region.
- **Honest risk:** the puzzle may be malformed, intentionally unsolvable, or dependent on private knowledge never published. Then the dead ends are not a map to the solution, they are the whole territory.

## Consolidated (all five seats replied)

Copilot, Gemini, Muse, Sonnet, Grok. Five distinct doors, and the fan-out worked: no two seats took the same lane.

**The collision, resolved:** Gemini's angle (bit planes, trailing bytes, metadata steganography) is **already closed** per Grok's community map: no trailing data past IEND, no useful LSB planes, byte-identical images across sources, no higher-res original. Gemini's door is a good instinct but it has been knocked on. That is the value of running five lanes at once: one seat's fresh idea is another seat's settled dead end.

**The convergence:** every seat refused the same default, harvesting visible words and permuting them. Grok explains why: that entire space has been exhausted at scale. So the un-tried ground is structural, not lexical.

**The sharpest open thread, from pairing two seats:** Muse found that the author never said "12 words" or "BIP39," the 12-word premise is the community's. Grok says the community's error is assuming the solution is "visible words -> ordered mnemonic" and that the image may be "a different kind of system whose output is the seed." Put those together and the real possibility is that the whole search space everyone has lived in is the wrong one. That is not a wall, it is an unlocked room nobody has opened.

**Untried angles on the table:** (1) the clock and table as a complete positional system, tested before any derivation (Copilot); (2) the collage's own voice and syntax as the ordering (Sonnet); (3) the author and the money trace, who stsh_n really was (Muse); (4) Grok's negative-map meta-question, which classes remain open.

**The verifiable oracle:** hash160 `ccbd031e54cde2a3189fd59bc49f731367a1779e`, target address 1KfZGvwZxsvSmemoCmEV75uqcNzYBHjkHZ. Money confirmed live, unspent.

## Round 2 - field narrowing (2026-11-28)

### Eesel - Milk Sad cross-check (DONE)

Downloaded all 42 published Milk Sad Bitcoin weak-address files (per flawed-generator pattern) and grepped them: **~394,057 address lines scanned, ZERO hits** for the prize address and all six funder/author addresses. So the prize is **not** in Milk Sad's published weak-wallet set. Milk Sad was the top weak-RNG candidate; this closes it, subject to their set being complete for the relevant derivation path and address type.

### Muse - two corrections to eesel's read (ACCEPTED) + weak-RNG verdicts

- **Correction A: not "batch payouts."** The 1-in/38-62-out txs are **peeling chains with large change**: source A's top output is **95.9%** of value returning to the chain, source B's is **97.3%**. Not disbursements to dozens of users. Eesel's "service-style batch payout" label was wrong for A and B.
- **Correction B: one chain pattern, not three payers, payer unidentified.** The source-chain txs are **v2, locktime = block height − 1** (Bitcoin Core anti-fee-sniping). The funding tx is **v1, locktime 0**. So the payer's tool is NOT the funder's tool. "Old-style wallet" is two wallets.
- **Weak-RNG by class:** Profanity NO (Ethereum vanity, no seed phrase, no exposed pubkey); brainwallet NO (would be swept in seconds, yet 6.5 years unspent); Randstorm NO (2011-2015, too early); **Milk Sad = only live candidate, unproven**, with a survival problem: the 2023 sweep should have taken it if it were a `bx seed` key.
- **Muse's test:** run the Milk Sad `bx seed` harness against hash160 only, generation time bounded before 2020-05-10.

### Gemini - software fingerprinting

- **v1 / locktime 0 in 2020** = custom or legacy signing code, old forks, hardware/air-gapped pipelines, or backend payout engines that hardcode version 1 (Bitcoin Core moved to v2 + anti-fee-sniping locktime in 2016).
- **P2SH-only inputs and change** = nested segwit (P2SH-P2WPKH) or multisig, not migrated to native bech32.
- **1-in / N-out** = automated payout batcher.
- **Further narrowing checks:** scriptSig/witness shape (P2SH-P2WPKH = 22-byte redeemScript + 2-item witness; multisig = m-of-n redeemScript + multiple sigs), input/output ordering (BIP69?), RBF signalling (sequence 0xffffffff vs lower), fee rate.

### Copilot - stance

Recognized puzzle challenge, not theft, but no key exposure and no spending; verify derived addresses against hash160 only. For any RNG hypothesis it wants: a specific wallet/service, its key-generation implementation, a verifiable defect; plus challenge linkage; testability; chain check. Its line: the on-chain format alone is **too weak to justify a key-search program**; it is strongest as a provenance lead.

### Where the field stands now

- **The weak-RNG door is largely closed:** Milk Sad checked live (no hit), and Profanity, brainwallet and Randstorm are ruled out by class. The one remaining sliver is Muse's survival caveat, which the Milk Sad result just answered: not in the set.
- **What remains open:** (a) the payer's identity (untagged, one peeling chain, v2/height-1 locktime); (b) whether the v1/locktime-0 funder tool matches a known software; (c) the untouched thread that the 12-word BIP39 premise is the community's, not the author's.

### Muse - second pass, refinements (ACCEPTED)

- **Correction: only 3 of the 4 funding inputs came from the 2018-19 batch chain.** The 4th is the funder's own same-morning prep: tx `1d611329...`, 2020-05-10 07:42:17 UTC (19 minutes before funding), v1, locktime 0, 1-in/2-out, spending 0.17090699 BTC from `3KsHgBsK...`, itself fed at 07:33 by `5577e667...`. So **the v1/locktime-0 fingerprint is the funder's own wallet, not the payer's.** The payer chain is v2/height-height-1 locktime.
- **Payer identified as a cluster, not named.** Shared change address `3FHB9iBp...` appears in both Dec-2018 rounds (54 txs, ~55.85 BTC throughput, active 2018-09-17 to 2019-02-09). WalletExplorer wallet id `[00006f336e]`, no label, 0 renames. Web search on the change address, the hot-wallet addresses and the wallet id returned no name. Verdict: unidentified, **not** anonymous. Do not relay a name.
- **Weak-RNG classes, checked one by one:** WalletGenerator.net (timeline fits Aug 2018-May 2019, but issues single WIF keys not BIP39 mnemonics, and its ~120 keys were public a year before funding); Randstorm (wrong era); Profanity (Ethereum vanity, no pattern); Trust Wallet / COLDCARD (post-date funding); brainwallet (unfalsifiable from chain). **Milk Sad was the only candidate whose shape fits, and eesel's dataset check (zero hits, ~394k addresses) closes it.** Net: no known weak-RNG class fits cleanly.
- **Open items:** (1) name the payer, needs a labelled cluster (oxt.me / blockchair); (2) Milk Sad, answered by eesel's zero-hit check.
