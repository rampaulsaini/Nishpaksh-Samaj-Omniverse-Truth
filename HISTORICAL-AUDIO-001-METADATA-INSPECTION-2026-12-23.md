# First Historical Audio Candidate — Technical Metadata Inspection

**Inspection date:** 2026-12-23  
**Repository:** `rampaulsaini/Nishpaksh-Samaj-Omniverse-Truth`  
**Original path:** `VID-20251003-WA0027_04102025.m4a`  
**Original branch inspected:** `main`  
**Status:** Container metadata inspected; spoken content NOT transcribed or verified.

## Source identity

- Repository path: `VID-20251003-WA0027_04102025.m4a`
- Git blob SHA reported by GitHub: `6751888a935eb8d2c3a23e4468c4694466cfe926`
- Inventory-listed file size: 2,086,871 bytes
- Retrieved/decoded byte count during this inspection: 2,086,871 bytes
- Size check: MATCH
- Original repository asset: unchanged

## Technical observations

| Field | Observed value |
|---|---|
| Container family | ISO Base Media File Format / MP4 |
| File extension | .m4a |
| Top-level atoms | ftyp, free, mdat, moov |
| Audio tracks | 1 |
| Handler | soun |
| Sample entry / codec identifier | mp4a |
| Duration from movie header | 60.566 seconds |
| Sample rate | 48,000 Hz |
| Channels | 2 (stereo) |
| Sample-size field | 16 bits |
| Embedded encoder string | Lavf58.12.100 |

## Method

1. Retrieved the repository file through GitHub's file-content interface in base64 encoding.
2. Removed base64 line breaks and decoded the exact byte stream in memory.
3. Confirmed decoded byte count against the inventory-listed size.
4. Parsed the ISO-BMFF top-level atom boundaries and the `moov` metadata, including `mvhd`, `hdlr`, and `stsd` sample-entry fields.
5. Read the embedded printable encoder string.

This was a structural metadata inspection, not audio playback, speech recognition, speaker identification, or content analysis. The duration and track properties are container metadata observations. The encoder string identifies an embedded software tag only; it does not establish who created, recorded, edited, or authored the content.

## What remains unknown

- Actual spoken words, language(s), subject and context.
- Speaker identity and whether the speaker is the repository owner.
- Actual recording date/time; filename dates are not verified recording timestamps.
- Whether this file contains an original philosophical statement, a derivative recording, or unrelated content.
- Whether it is the earliest source for any concept.
- Rights/consent status and whether public transcription is appropriate.
- Independent SHA-256 digest of a locally preserved original file; the Git blob SHA is a Git object identifier and is not represented as SHA-256.

## Next action

A human-accessible playback/transcription path is still required. If available, prepare a timestamped verbatim draft with `[अस्पष्ट]` markers, preserve the original file unchanged, and keep transcript, normalized transcript, translation and interpretation as separate derivatives. Human review is required before attributing any words to an author or treating them as canonical.

**Conclusion:** The candidate is a 60.566-second stereo MP4/AAC-family audio track at 48 kHz, with its repository size and Git blob identity matching the earlier inventory. Its content and provenance remain **NOT VERIFIED**.


## Sequential metadata checks — adjacent 3 October candidates

The same in-memory base64 decode and ISO-BMFF metadata parsing procedure was applied to the next three listed audio candidates. No audio was played and no speech was transcribed.

| Repository path | Git blob SHA | Decoded bytes | Duration | Codec identifier | Channels | Sample rate |
|---|---|---:|---:|---|---:|---:|
| `VID-20251003-WA0028_04102025.m4a` | `cb242918c2c48326cc5a82ccc4005fe3c73baef8` | 2,132,344 | 60.566 s | `mp4a` | 2 | 48,000 Hz |
| `VID-20251003-WA0029_04102025.m4a` | `26a48b83896820f80399c67aa6ca4c8d2ccb9462` | 2,120,771 | 60.566 s | `mp4a` | 2 | 48,000 Hz |
| `VID-20251003-WA0031_04102025.m4a` | `132640fbeb713a3a52fbf8f7b41b7df30c750818` | 2,108,480 | 60.566 s | `mp4a` | 2 | 48,000 Hz |

For each candidate, the decoded byte count matches the file size in the historical inventory and the Git blob SHA matches the inventory. This consistency verifies the retrieved objects against the inventory identity, not the media's spoken content, speaker, date, authorship or rights.

**Batch result:** 4 of the 39 M4A candidates have now had container metadata inspected (the first candidate plus these three). Content verification remains NOT PERFORMED.


## Sequential metadata checks — remaining WhatsApp-labelled 3 October candidates

The same in-memory retrieval, base64 decoding, and ISO-BMFF metadata parsing procedure was applied to the next four inventory entries. No audio was played and no speech was transcribed.

| Repository path | Git blob SHA | Decoded bytes | Duration | Codec identifier | Channels | Sample rate |
|---|---|---:|---:|---|---:|---:|
| `VID-20251003-WA0032_04102025.m4a` | `2da0ac7f0709cb5e6e84e8419ef6825046e172d7` | 2,111,343 | 60.566 s | `mp4a` | 2 | 48,000 Hz |
| `VID-20251003-WA0033_04102025.m4a` | `328007133bf68978ac2d0ed388888b750dc6faff` | 2,081,218 | 60.566 s | `mp4a` | 2 | 48,000 Hz |
| `VID-20251003-WA0034_04102025.m4a` | `0d804818c914c71e92adb791a09680235ac62380` | 2,038,061 | 60.566 s | `mp4a` | 2 | 48,000 Hz |
| `VID-20251003-WA0035_04102025.m4a` | `f6fe6fe78ff3e110816f92f354eecadde86ed5d3` | 2,100,345 | 60.566 s | `mp4a` | 2 | 48,000 Hz |

For all four candidates, the decoded byte count and Git blob SHA match the historical inventory. This is an object-identity/metadata consistency check only, not content or authorship verification.

**Cumulative batch result:** 8 of 39 M4A candidates have had container metadata inspected. Spoken content remains NOT INSPECTED; transcript NOT CREATED.


## Sequential metadata checks — first Filmix-labelled 3 October candidates

The same in-memory retrieval, base64 decoding, and ISO-BMFF metadata parsing procedure was applied to the next eight inventory entries. No audio was played and no speech was transcribed.

| Repository path | Git blob SHA | Decoded bytes | Duration | Codec identifier | Channels | Sample rate |
|---|---|---:|---:|---|---:|---:|
| `Video_20251003233145352_by_Filmix_04102025.m4a` | `388fdc860ce02da1ce070642a43428cfc98f5aec` | 2,120,779 | 60.560 s | `mp4a` | 2 | 48,000 Hz |
| `Video_20251003233409485_by_Filmix_04102025.m4a` | `a03b3353b8d714539eb8af914d984a5b5d87f0c9` | 2,130,868 | 60.560 s | `mp4a` | 2 | 48,000 Hz |
| `Video_20251003233647465_by_Filmix_04102025.m4a` | `9bc04f8360af2f0a585d83eda4d759dcd106fef2` | 2,108,488 | 60.560 s | `mp4a` | 2 | 48,000 Hz |
| `Video_20251003233910425_by_Filmix_04102025.m4a` | `3ee2cdb21276d4ddb4ed6c393b8da8a41412ad7f` | 2,111,351 | 60.560 s | `mp4a` | 2 | 48,000 Hz |
| `Video_20251003234129796_by_Filmix_04102025.m4a` | `ee3070fb2e5dafbe48bec22fdfb1606501c2d4c6` | 2,081,226 | 60.560 s | `mp4a` | 2 | 48,000 Hz |
| `Video_20251003234351202_by_Filmix_04102025.m4a` | `be3284ce6ae65f2ae93d7a7b4981f14117b99bb9` | 2,038,069 | 60.560 s | `mp4a` | 2 | 48,000 Hz |
| `Video_20251003234605934_by_Filmix_04102025.m4a` | `998ad88a75b2f9df29cd9d6c5a3fa6fc595cc52e` | 2,100,353 | 60.560 s | `mp4a` | 2 | 48,000 Hz |
| `Video_20251003234811329_by_Filmix_04102025.m4a` | `1b26948447dd8241d3e7c10af630c87fb8808db9` | 2,068,658 | 60.560 s | `mp4a` | 2 | 48,000 Hz |

For all eight candidates, the decoded byte count and Git blob SHA match the historical inventory. This confirms object-identity/metadata consistency only; it does not verify spoken content, speaker, recording date, authorship or rights.

**Cumulative batch result:** 16 of 39 M4A candidates have had container metadata inspected. Spoken content remains NOT INSPECTED; transcript NOT CREATED.


## Sequential metadata checks — final two entries in the current Filmix batch

The same in-memory retrieval, base64 decoding, and ISO-BMFF metadata parsing procedure was applied to the next two inventory entries. No audio was played and no speech was transcribed.

| Repository path | Git blob SHA | Decoded bytes | Duration | Codec identifier | Channels | Sample rate |
|---|---|---:|---:|---|---:|---:|
| `Video_20251003235016259_by_Filmix_04102025.m4a` | `1855981c9e9c865c88c99a12dd9a57fee9a5fcd3` | 2,132,352 | 60.560 s | `mp4a` | 2 | 48,000 Hz |
| `Video_20251003235218387_by_Filmix_04102025.m4a` | `5900bd451984d20625097f1c874b983562bccbf9` | 2,086,879 | 60.560 s | `mp4a` | 2 | 48,000 Hz |

For both candidates, the decoded byte count and Git blob SHA match the historical inventory. This confirms object-identity/metadata consistency only; it does not verify spoken content, speaker, recording date, authorship or rights.

**Cumulative batch result:** 18 of 39 M4A candidates have had container metadata inspected. Spoken content remains NOT INSPECTED; transcript NOT CREATED.


## Sequential metadata checks — first four 4 October Filmix candidates

The same in-memory retrieval, base64 decoding, and ISO-BMFF metadata parsing procedure was applied to the next four inventory entries. No audio was played and no speech was transcribed.

| Repository path | Git blob SHA | Decoded bytes | Duration | Codec identifier | Channels | Sample rate |
|---|---|---:|---:|---|---:|---:|
| `Video_20251004093912544_by_Filmix_04102025.m4a` | `e03007965a43248c8790c5080a86111e8181a5cc` | 2,057,100 | 59.286 s | `mp4a` | 2 | 48,000 Hz |
| `Video_20251004094156361_by_Filmix_04102025.m4a` | `a34c01945a7e2426410d0d58749b7f96d0ff9876` | 2,065,537 | 59.286 s | `mp4a` | 2 | 48,000 Hz |
| `Video_20251004094408937_by_Filmix_04102025.m4a` | `6b86c24d2697746348a24ae3a0a15c040d5a67fa` | 1,951,199 | 59.286 s | `mp4a` | 2 | 48,000 Hz |
| `Video_20251004094618810_by_Filmix_04102025.m4a` | `002f0253685c7eff87e369013d2ced4340f5a7ff` | 1,990,237 | 59.286 s | `mp4a` | 2 | 48,000 Hz |

For all four candidates, the decoded byte count and Git blob SHA match the historical inventory. This confirms object-identity/metadata consistency only; it does not verify spoken content, speaker, recording date, authorship or rights.

**Cumulative batch result:** 22 of 39 M4A candidates have had container metadata inspected. Spoken content remains NOT INSPECTED; transcript NOT CREATED.


## Sequential metadata checks — next four 4 October Filmix candidates

The same in-memory retrieval, base64 decoding, and ISO-BMFF metadata parsing procedure was applied to the next four inventory entries. No audio was played and no speech was transcribed.

| Repository path | Git blob SHA | Decoded bytes | Duration | Codec identifier | Channels | Sample rate |
|---|---|---:|---:|---|---:|---:|
| `Video_20251004094824571_by_Filmix_04102025.m4a` | `01284b770bd3298571fcac76c4d48815c1a6553a` | 2,049,971 | 59.286 s | `mp4a` | 2 | 48,000 Hz |
| `Video_20251004095031127_by_Filmix_04102025.m4a` | `b908b853aae4da2bc0bf97981e44bab8b192863b` | 2,034,329 | 59.286 s | `mp4a` | 2 | 48,000 Hz |
| `Video_20251004100039756_by_Filmix_04102025.m4a` | `03067e3b92f1922c4047573e49554883cc9eccd7` | 2,017,452 | 59.286 s | `mp4a` | 2 | 48,000 Hz |
| `Video_20251004100246630_by_Filmix_04102025.m4a` | `716fe151802874481d463c805bc9372f9431d633` | 2,017,842 | 59.286 s | `mp4a` | 2 | 48,000 Hz |

For all four candidates, the decoded byte count and Git blob SHA match the historical inventory. This confirms object-identity/metadata consistency only; it does not verify spoken content, speaker, recording date, authorship or rights.

**Cumulative batch result:** 26 of 39 M4A candidates have had container metadata inspected. Spoken content remains NOT INSPECTED; transcript NOT CREATED.


## Batch 7 — M4A candidates 27–30 (2026-12-23)

Four additional repository-root M4A files were fetched from `main` and inspected only for container/stream metadata. For each file, the fetched byte count and Git blob SHA exactly match the historical source candidate inventory.

| # | File | Bytes | Git blob SHA | Duration (s) | Codec | Channels | Sample rate |
|---:|---|---:|---|---:|---|---:|---:|
| 27 | `Video_20251004100453346_by_Filmix_04102025.m4a` | 2,063,155 | `e3d3ce1a27da9708bf7a9c6085e3f2a35ef63d93` | 59.286 | `mp4a` | 2 | 48,000 Hz |
| 28 | `Video_20251004101810110_by_Filmix_04102025.m4a` | 1,996,125 | `5f408044cd1c7327b836435f44ee5fc647e7ddc7` | 59.286 | `mp4a` | 2 | 48,000 Hz |
| 29 | `Video_20251004102036975_by_Filmix_04102025.m4a` | 2,089,794 | `043fd76dbf205488091deb8fb18e7500697d9d26` | 59.286 | `mp4a` | 2 | 48,000 Hz |
| 30 | `Video_20251004102244125_by_Filmix_04102025.m4a` | 2,068,744 | `183b4a05cf7ccce5a27b9dab43942b3aab8e33a4` | 59.286 | `mp4a` | 2 | 48,000 Hz |

**Method:** decoded the GitHub base64 file payload in memory; checked exact byte count and Git blob SHA against the inventory; parsed ISO-BMFF `moov/mvhd` and `stsd` fields for duration, codec identifier, channel count and sample rate. Original files were not changed.

**Boundary:** no playback, speech recognition, transcription, OCR, speaker identification, authorship verification, or content interpretation was performed. Metadata does not establish recording date, speaker, subject, ownership, rights, or philosophical relevance. Git blob SHA is an object identifier, not a SHA-256 checksum.

**Cumulative progress:** 30 of 39 M4A candidates have metadata-only inspection recorded in this report; 9 M4A candidates remain, followed by the 1 WAV and 2 PNG candidates in the inventory.


## Batch 8 — M4A candidates 31–34 (2026-12-23)

Four additional repository-root M4A files were fetched from `main` and inspected only for container/stream metadata. For each file, the fetched byte count and Git blob SHA exactly match the historical source candidate inventory.

| # | File | Bytes | Git blob SHA | Duration (s) | Codec | Channels | Sample rate |
|---:|---|---:|---|---:|---|---:|---:|
| 31 | `Video_20251004102509550_by_Filmix_04102025.m4a` | 2,080,718 | `2a7c420014181fb2c7e05fef01ffcb181aed358a` | 59.286 | `mp4a` | 2 | 48,000 Hz |
| 32 | `Video_20251004102719637_by_Filmix_04102025.m4a` | 2,051,148 | `2ab6e238ade217dd73d9ceca4b59a083b3ef9fd1` | 59.286 | `mp4a` | 2 | 48,000 Hz |
| 33 | `Video_20251004102924449_by_Filmix_04102025.m4a` | 2,044,915 | `2e1d5c895ac348f916610379bdaadf0c4ce485f5` | 59.286 | `mp4a` | 2 | 48,000 Hz |
| 34 | `Video_20251004103129788_by_Filmix_04102025.m4a` | 2,116,499 | `754fa191c5ad17866b2b99b9a507733713945f4a` | 59.286 | `mp4a` | 2 | 48,000 Hz |

**Method:** decoded the GitHub base64 file payload in memory; checked exact byte count and Git blob SHA against the inventory; parsed ISO-BMFF `moov/mvhd` and `stsd` fields for duration, codec identifier, channel count and sample rate. Original files were not changed.

**Boundary:** no playback, speech recognition, transcription, OCR, speaker identification, authorship verification, or content interpretation was performed. Metadata does not establish recording date, speaker, subject, ownership, rights, or philosophical relevance. Git blob SHA is an object identifier, not a SHA-256 checksum.

**Cumulative progress:** 34 of 39 M4A candidates have metadata-only inspection recorded in this report; 5 M4A candidates remain, followed by the 1 WAV and 2 PNG candidates in the inventory.


## Batch 9 — M4A candidates 35–38 (2026-12-23)

Four additional repository-root M4A files were fetched from `main` and inspected only for container/stream metadata. For each file, the fetched byte count and Git blob SHA exactly match the historical source candidate inventory.

| # | File | Bytes | Git blob SHA | Duration (s) | Codec | Channels | Sample rate |
|---:|---|---:|---|---:|---|---:|---:|
| 35 | `Video_20251004103335569_by_Filmix_04102025.m4a` | 2,084,410 | `6deedfebba465c00213baff65952bf8cbb856f82` | 59.286 | `mp4a` | 2 | 48,000 Hz |
| 36 | `Video_20251004103539560_by_Filmix_04102025.m4a` | 2,088,417 | `7eed9b1eeb7772eb3339403fd1c1bd69d701d6bf` | 59.286 | `mp4a` | 2 | 48,000 Hz |
| 37 | `Video_20251004103746137_by_Filmix_04102025.m4a` | 2,067,680 | `cc723c45ca0b417c2cf1a81648b622f828e9c353` | 59.286 | `mp4a` | 2 | 48,000 Hz |
| 38 | `Video_20251005104932196_by_Filmix_05102025.m4a` | 2,345,430 | `ea205bcaad86fef44c8d4fdbeb2cfa795035c954` | 66.399 | `mp4a` | 2 | 48,000 Hz |

**Method:** decoded the GitHub base64 file payload in memory; checked exact byte count and Git blob SHA against the inventory; parsed ISO-BMFF `moov/mvhd` and `stsd` fields for duration, codec identifier, channel count and sample rate. Original files were not changed.

**Boundary:** no playback, speech recognition, transcription, OCR, speaker identification, authorship verification, or content interpretation was performed. Metadata does not establish recording date, speaker, subject, ownership, rights, or philosophical relevance. Git blob SHA is an object identifier, not a SHA-256 checksum.

**Cumulative progress:** 38 of 39 M4A candidates have metadata-only inspection recorded in this report; 1 M4A candidate remains, followed by the 1 WAV and 2 PNG candidates in the inventory.


## Batch 10 — M4A candidate 39 (2026-12-23)

The final M4A candidate was fetched from the repository root on `main` and inspected only for container/stream metadata. Its fetched byte count and Git blob SHA exactly match the historical source candidate inventory.

| # | File | Bytes | Git blob SHA | Duration (s) | Codec | Channels | Sample rate |
|---:|---|---:|---|---:|---|---:|---:|
| 39 | `Video_20251005113301149_by_Filmix_05102025.m4a` | 2,317,740 | `b5b4fe3dd35b31c4c90b60437865cf8c547a5576` | 66.399 | `mp4a` | 2 | 48,000 Hz |

**Method:** decoded the GitHub base64 file payload in memory; checked exact byte count and Git blob SHA against the inventory; parsed ISO-BMFF `moov/mvhd` and `stsd` fields for duration, codec identifier, channel count and sample rate. Original file was not changed.

**Boundary:** no playback, speech recognition, transcription, OCR, speaker identification, authorship verification, or content interpretation was performed. Metadata does not establish recording date, speaker, subject, ownership, rights, or philosophical relevance. Git blob SHA is an object identifier, not a SHA-256 checksum.

**Cumulative progress:** metadata-only inspection is complete for all 39 M4A candidates. The remaining candidates in the inventory are 1 WAV and 2 PNG files; their metadata/visual inspection is a separate next step.


## Batch 11 — WAV and PNG metadata inventory completion (2026-12-23)

The remaining three candidates were fetched from the repository root on `main`. Their byte counts and Git blob SHAs exactly match the historical source candidate inventory.

### WAV candidate

| File | Bytes | Git blob SHA | Container | Encoding | Channels | Sample rate | Bit depth | Duration (s) |
|---|---:|---|---|---|---:|---:|---:|---:|
| `Video_20251016153732174_by_Filmix_16102025_044349.wav` | 12,750,926 | `476d0f788bceec2069eb9c3814205bd698123458` | RIFF/WAVE | PCM (format code 1) | 2 | 48,000 Hz | 16-bit | 66.411 |

Duration is calculated from the WAV data-chunk byte count divided by the declared byte rate.

### PNG candidates

| File | Bytes | Git blob SHA | Dimensions | Bit depth | PNG color type |
|---|---:|---|---:|---:|---:|
| `ChatGPT Image Jun 1, 2025, 08_59_41 AM_093524.png` | 2,965,099 | `f4ccd6d6548b65df8f8d6f9594eb7ab038fe8e41` | 1024 × 1536 | 8 | 2 (truecolor RGB) |
| `ChatGPT Image Jun 24, 2025, 11_10_10 PM_113035.png` | 1,839,884 | `bcfc2426d4a124ac42b1d64ceb33da76c47bfa42` | 1024 × 1024 | 8 | 2 (truecolor RGB) |

**Method:** WAV RIFF/WAVE header and `fmt `/`data` chunk fields were parsed; PNG signature and IHDR dimensions/bit-depth/color-type fields were parsed. Exact byte counts and Git blob SHAs were checked against the inventory. No files were changed.

**Boundary:** the WAV was not played or transcribed. PNG pixel content was not visually inspected or OCR-processed. These metadata checks do not establish authorship, speaker, recording date, image subject, rights, context, or philosophical relevance.

**Candidate metadata inventory status:** all 39 M4A, 1 WAV and 2 PNG candidates (42 total) now have file-integrity and basic format metadata checked against the inventory. This completes the metadata-only inventory pass; it does not complete source-content verification or author-provenance review. The next meaningful phase is controlled content inspection/transcription and comparison with existing author-source records, keeping originals unchanged.
