# Encrypted media

Private Gallery 1.3.0 · age pairs and BGRE v3 · [Format index and byte conventions](README.md)

The current writer creates two independently encrypted files for an item. The earlier layout holds metadata and content in one file. Both use the keys described in [Credentials and keys](credentials.md). The content of an ordinary media item is the original byte stream. An [organization record](records.md) uses the same protective formats with a different kind and MIME type.

## Names and selection

A portable item identifier has 1–64 ASCII letters, digits, underscores or hyphens. Keep its case and reject ambiguous case-only collisions. A pair consists of `<id>.age` for the content and `<id>.meta.age` for metadata. The older name is `<id>.bgr`. A preserved `<id>.bgr.old` is outside the normal list of items.

During conversion, the original `.bgr` can coexist with a pair. Prefer the original while it opens and verifies. If it is damaged, use the matching pair only after both halves verify in full. A pair with a missing half is incomplete. Preserve the originals. Report conflicts, damage or incomplete items without speculating about individual authentication failures.

## age profile

Each new file uses binary [age v1](https://github.com/C2SP/C2SP/blob/main/age.md), without ASCII armor. The writer uses one `mlkem768x25519` stanza and generates a fresh random 16-byte age file key for each file. The 32-byte identity seed from the key file is used directly as an X-Wing private seed. A text identity uses Bech32 with prefix `AGE-SECRET-KEY-PQ-` in upper case, followed by separator `1`, data and checksum. A recipient uses lower-case `age1pq`, separator `1` and the encoded 1,216-byte public key with checksum. These age encodings permit long strings.

| Parameter | Value |
| --- | --- |
| HPKE mode | Base, one message, sequence number zero, [RFC 9180](https://www.rfc-editor.org/rfc/rfc9180) |
| Key encapsulation | [X-Wing](https://datatracker.ietf.org/doc/draft-connolly-cfrg-xwing-kem/) combining ML-KEM-768 and X25519, [IANA identifier](https://www.iana.org/assignments/hpke/hpke.xhtml) `0x647a` |
| Key derivation | HKDF-SHA-256, `0x0001` |
| Authenticated encryption | ChaCha20-Poly1305, `0x0003` |
| HPKE info | `age-encryption.org/mlkem768x25519` |
| HPKE AAD | Empty |
| Stanza | Type `mlkem768x25519`, one argument encoding the 1,120-byte encapsulation, 32-byte body containing the sealed file key |

The age specification defines the exact ASCII framing, unpadded Base64 and line breaks. For this writer the header occupies 1,627 bytes including the final line feed. Parse the header rather than assuming a fixed size for all age inputs. Validate the HMAC-SHA-256 over the age header through the three footer dashes, using `HKDF(file key, empty, "header")`. A 16-byte random payload nonce follows the header. The payload key is `HKDF(file key, payload nonce, "payload")`.

Each payload chunk holds up to 65,536 plaintext bytes and a 16-byte ChaCha20-Poly1305 tag. The per-chunk nonce is the 11-byte big-endian, zero-based counter and one final byte, 1 for the last chunk and 0 otherwise. The AAD is empty. A zero-length file has one authenticated empty final chunk. A full last chunk uses the final flag.

For `B` bytes after the header and payload nonce, the count `n` is `ceil(B / 65552)`. Reject fewer than 16 bytes, or a final chunk of 16 bytes or less when there are multiple chunks. Verify the final chunk and its flag before accepting the length `B − 16 × n`. Authenticate each requested chunk before releasing it. A complete read requires verification of every chunk. These same age rules apply to the single files used for [local records](records.md) and [restore points](backups.md).

## Pair metadata and binding

The metadata file decrypts to one UTF-8 JSON object, at most 266,240 bytes, without a byte order mark. The sealed metadata file is limited to 1 MiB. Hex digests are 64 lower-case characters.

| Field | Meaning |
| --- | --- |
| `v` | Positive integer 1. Preserve and report a higher version as unsupported. |
| `item` | The item metadata described below, at most 262,144 bytes |
| `media.head` | SHA-256 of the content file's exact age header followed by its 16-byte payload nonce |
| `media.sha256` | SHA-256 of the complete content plaintext |
| `was.file` | For conversion, SHA-256 of the entire former BGRE file |
| `was.date` | For conversion, the former file's nonnegative timestamp, below 2⁶³ |
| `was.item` | Optional former fingerprint, 1–256 printable ASCII characters from 0x21 to 0x7e excluding double quote and backslash |

The `was` object is present for a converted file. The writer copies the old metadata bytes into `item`. In this application the old fingerprint is the lower-case hex of `H(v3 header ‖ H(original plaintext v3 metadata bytes))`. The fingerprint of a pair is the SHA-256 of the complete encrypted metadata file. Neither fingerprint replaces verification of the content.

Use unique keys and literal unescaped key names in the outer, `media` and `was` objects. Use literal hex and fingerprint values. Recognize unknown extra fields without letting them override required fields. Bound JSON nesting in `item` to 32 levels. Open and validate the complete metadata file, verify the media header and final chunk, compare `media.head` and `item.size`, then compare `media.sha256` on a complete read. A listing that reads just metadata has yet to perform the full check.

## Item metadata

In both layouts the item metadata is a UTF-8 JSON object. The required `size` is the nonnegative integer length of the underlying plaintext. The usual optional fields are `name`, `mime`, `capturedAt`, `takenAt`, `kind` and `thumb`. Usual defaults are `capture`, `application/octet-stream`, zero, unknown, `import` and no thumbnail, respectively. The thumbnail can contain Base64-encoded JPEG data. Other fields can include version, duration, dimensions, rotation, camera, burst and evidence information. Treat embedded names as display data and never as trusted paths.

A kind of `gallery-organization` or MIME type `application/vnd.lightpath.private-gallery.organization` identifies an application record. Check its inner envelope before interpreting its payload. Older BGRE v3 files can also store app-local records. For example, the kind `pg-offline-links` marks local links to items in a backup. These records are separate from ordinary photos and videos. See [Other uses of the envelope](records.md#other-uses-of-the-envelope).

## BGRE version 3

This layout uses a 116-byte header, followed by sealed metadata and then sealed segments. `P` is the vault's 32-byte X25519 public key. A writer generates a fresh ephemeral X25519 key pair with public value `E`, a random 32-byte file key `F`, a random wrap nonce and a random segment prefix for each file.

| Offset | Bytes | Meaning |
| ---: | ---: | --- |
| 0 | 4 | ASCII `BGRE` |
| 4 | 1 | Version 3 |
| 5 | 3 | Reserved, written as zero |
| 8 | 32 | `E` |
| 40 | 12 | Wrap nonce |
| 52 | 48 | Wrapped `F`, including tag |
| 100 | 4 | Plaintext segment size `S`, 4,096–16,777,216, default 1,048,576 |
| 104 | 7 | Segment nonce prefix |
| 111 | 1 | Reserved, written as zero |
| 112 | 4 | Sealed metadata length `L`, 16–262,160 |
| 116 | `L` | Sealed item metadata |
| `116 + L` | Remaining | Sealed content segments |

The writer computes X25519 with its ephemeral private scalar and `P`. The reader computes it with the vault's private scalar and `E`. Reject an all-zero shared value. Use `HKDF(shared value, E ‖ P, "bgr-file/v3/wrap")` as the AES-GCM key for `F`, with the wrap nonce and header bytes 0–39 as AAD.

Derive two independent AES-GCM keys. Each operation below authenticates **all 116 header bytes** as AAD.

| Field | Key | Nonce |
| --- | --- | --- |
| Metadata | `HKDF(F, 32 zero bytes, "bgr-file/v3/meta")` | 12 zero bytes, one use under this file-specific key |
| Content segment `i` | `HKDF(F, 32 zero bytes, "bgr-file/v3/data")` | 7-byte prefix, `u32(i)`, then byte 1 for the last segment or 0 otherwise |

Let `B` be the total file size minus 116 and `L`. Let `n = ceil(B / (S + 16))`. The segment count must be 1 through 2³²−1. Reject `B` below 16, a final segment shorter than its tag, length overflow or a mismatch between the v3 metadata field `size` and `B − 16 × n`. All segments except the last occupy `S + 16` bytes. Count from zero and derive the final flag from the sealed length. Empty content has a single 16-byte final segment. Legacy readers also admit an authenticated empty final segment after full segments. Verify all segments for a complete item.

## Permission

LightPath Apps, LLC permits anyone to use, copy, translate and redistribute this specification and to develop, use and distribute independent implementations, including commercial software, without a fee or prior approval. This permission is perpetual and irrevocable for this version of the specification. It covers only rights we control and excludes the source code of Private Gallery, VaultKit and our other software, as well as our names and logos. We provide this specification “AS IS” without warranties of any kind, express or implied.
