# Historical evidence and checksum scope

Qualification date: 2026-12-02. This note does not change the January observation date.

`checksums.sha256` is preserved byte for byte. All eight entries match the Git blobs
at commit `01bdcdb7ab43c8d8c377abd74e4065b779063e95`, which first added this manifest.
Comparison against all eight commits available through `e15942dc3f5a5e307168e4caf3c763550ec553fd`
found that complete match at the initial commit. At the latter revision, five entries
still matched; README.md, methodology.md and observations/README.md had changed.
The old manifest therefore identifies those historical bytes, not the current files;
it is not a signature or proof of capture authenticity.

`2026-01-20-transcripts.txt` contains only a 71-byte placeholder. It does not contain
the responses of the five named systems. Its bytes are also preserved. The available
Git history contains no fuller version of this file. No original transcript is
claimed to be recovered, and no response has been generated to fill the gap.

Read the observation as a reported account, with causal hypotheses and alternatives,
not as an independently reproducible cross-model experiment or a statistically
measured reduction in response length. The monograph's historical discussion of this
limitation remains unchanged.

A new documentary checksum inventory is available under `../2026-12-02/`.
