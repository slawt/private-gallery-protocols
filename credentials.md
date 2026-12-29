# Credentials and keys

Private Gallery 1.3.0 · Key file version 1 · [Format index and byte conventions](README.md)

The key file connects the owner's credentials to the keys that open a gallery. The password and recovery key are separate ways to open the same content. A new credential can be issued without changing the keys for the media. Neither a device biometric nor an online service is needed to read an intact portable backup with its credential.

## Key file

A `.bgrkey` file is exactly 2,048 bytes. The 256-byte header, denoted by `A`, is stable across credential changes. `V` denotes the 16-byte vault identifier in that header.

| Offset | Bytes | Meaning |
| ---: | ---: | --- |
| 0 | 16 | Magic `89 42 47 52 56 41 55 4c 54 0d 0a 1a 0a 4b 59 00` |
| 16 | 2 | Major version 1 |
| 18 | 2 | Zero |
| 20 | 16 | Random identifier `V` |
| 36 | 4 | Argon2id memory in KiB, 65,536 through 262,144 |
| 40 | 4 | Argon2id passes, 3 through 10 |
| 44 | 1 | Parallelism 1 |
| 45 | 3 | Zero |
| 48 | 16 | Random password salt |
| 64 | 8 | Creation time |
| 72 | 184 | Zero |
| 256 | 8 | Revision |
| 264 | 16 | Fresh random value for this write |
| 280 | 232 | Zero |
| 512 | 768 | Eight 96-byte credential slots |
| 1280 | 256 | Two 128-byte key blocks |
| 1536 | 256 | Two 128-byte slot maps |
| 1792 | 224 | Zero |
| 2016 | 32 | SHA-256 of bytes 0–2015 |

Check the size, checksum, magic, version, parameter limits and zero fields before spending memory on password derivation. The checksum detects storage errors. The credential slots, key blocks and maps are authenticated separately. The revision and the random write value are outside `A`. Each update increments the revision, replaces the write value and recomputes the checksum. Unused entries contain random bytes. A writer uses a fresh nonce each time it seals a field.

## Credential encoding

**Password.** Use valid Unicode scalar text, at most 4,096 bytes as UTF-8 before normalization. Apply Unicode NFC and encode as UTF-8 without a terminator. Preserve case and whitespace. Reject U+0000 and lengths outside 1–1,024 encoded bytes. New passwords require at least 12 scalar values after normalization. Reading an existing file does not apply the new-password minimum.

The credential secret `X` is the 32-byte result of [Argon2id](https://www.rfc-editor.org/rfc/rfc9106), version 0x13, using the password bytes, the 16-byte password salt and the admitted file parameters. There is no extra secret or associated data. New files use 65,536 KiB, three passes and one lane. A credential is derived once for the whole key file.

**Recovery key.** This credential supplies its own random 32-byte `X` directly. For presentation, append the first two bytes of `H("bgr-recovery-v1" ‖ X)`. Read those 272 bits most significant bit first and append three zero bits. Map each group of five bits to a character of `0123456789ABCDEFGHJKMNPQRSTVWXYZ`. The canonical form has `BGRR-` and eleven groups of five characters separated by ASCII hyphens.

For portable input, use that spelling. Readers accept ASCII spaces, hyphens and lower-case letters and map O to 0 and I or L to 1. Check the prefix, count, alphabet, three zero pad bits and checksum. The presentation checksum detects typing errors. The slot tag authenticates the credential's use.

## Credential slots

Treat the entire decrypted contents of slots, key blocks and maps as secret key material, including bytes a viewer ignores. Keep these values out of logs, exports and diagnostics. Discard temporary copies as soon as they are no longer needed.

Slot `i` begins at `512 + 96 × i`, for `i` from 0 through 7. It holds a random 12-byte nonce, 48 ciphertext bytes, a 16-byte AES-GCM tag and 20 bytes of random filler. The key is `HKDF(X, V, "bgr-vault/v1/slot" ‖ u8(i))`. The AAD is `A ‖ u8(i)`. The index is a single binary byte.

The authenticated plaintext is a one-byte type, 15 zero bytes and a 32-byte value. A backup reader accepts type 1 with the zero field intact. The final 32 bytes are then the master key `M`. All other type values and their contents are app data, not needed for reading. Ignore them.

Check all eight slots for the supplied credential. Multiple accepted matches are inconsistent. Use a single neutral failure message when a credential does not open the backup. Do not display slot indices, occupancy or the results of individual checks. Leave the input intact.

## Key blocks and slot maps

The 32-byte master key `M` is random. The following keys are derived from `M` and `V`. Block and map indices are independent. The AAD is the complete 256-byte header `A` for each, with no index. Every field below uses AES-GCM with its own nonce.

| Field | Start | Key | Contents, in order |
| --- | --- | --- | --- |
| Key block `j` | `1280 + 128 × j` | `HKDF(M, V, "bgr-vault/v1/block")` | 12-byte nonce, 80 ciphertext bytes, 16-byte tag, 20 random filler bytes |
| Slot map `j` | `1536 + 128 × j` | `HKDF(M, V, "bgr-vault/v1/slot-map")` | 12-byte nonce, 16 ciphertext bytes, 16-byte tag, 84 random filler bytes |

For each row `j` is 0 or 1. Check both key blocks. One block should authenticate for the opening credential. The block plaintext has the following layout.

| Offset | Bytes | Meaning |
| ---: | ---: | --- |
| 0 | 1 | App data, not needed for reading |
| 1 | 15 | Zero |
| 16 | 32 | Clamped X25519 private scalar for BGRE v3 |
| 48 | 32 | App data, not needed for reading |

Both encrypted slot maps have the framing and authentication given above. Their first eight plaintext bytes are app data, not needed for reading. The remaining eight plaintext bytes are zero. A viewer should ignore app-only contents, avoid displaying them and leave them unchanged. Use the same neutral failure message if the credential does not yield a usable block.

## Key management

One key file can protect independent sets of gallery keys. Each set uses its own random master key and X25519 private material. A protected block may carry a reference to another set in the form of its master key. When present, that key opens its own block and map using the derivations above. The same slot and block protection applies across credential types.

To change an ordinary credential, the writer seals the existing master key in a slot under a key derived from the new credential. It updates the authenticated map when slot assignments change. This leaves the media keys intact. Earlier backups still require a credential valid when they were made.

An authenticated maintenance credential can instead authorize replacement of key records. The writer can retain an existing key set or generate fresh keys, replace retired entries with random bytes and seal the retained or new material in the same slot, block and map formats. This can permanently remove access to data in the working copy. A backup reader must leave the original records intact and never apply this operation.

## Keys for media and records

The X25519 public key used for [BGRE v3](media.md) is the [RFC 7748](https://www.rfc-editor.org/rfc/rfc7748) base-point multiplication of the private scalar with base point 9. The other two key domains depend directly on the opened master key.

| Purpose | Derivation |
| --- | --- |
| Hybrid age identity | `HKDF(M, V, "bgr-vault/v1/age-pq-identity")` supplies a 32-byte X-Wing identity seed |
| [Record authentication](records.md) | `HKDF(M, V, "vaultkit-record/v1/auth")` supplies a 32-byte HMAC key |

Treat the seed, master key, recovery key and private scalar as secrets. A backup reader needs no network service or device key to perform those derivations.

## Device-local unlock

These bindings are separate from the two portable key-file copies in a backup. Both applications validate the recovered master key against the key-file structure.

**Apple.** An optional non-synchronizing Keychain item is bound to the current biometric enrollment and to a device with a passcode. Its 81-byte value consists of byte 1, `V`, the 32-byte SHA-256 of the complete enrolled key file and `M`. Enrollment uses the device-only, passcode-set access class and current biometric set. The app verifies the version, identifier and key-file digest before accepting the returned secret.

**Android.** An authentication-bound Android Keystore AES-256 key wraps `M` using GCM, the provider's IV, no additional data and a 128-bit tag. The local state stores the IV, wrapped bytes and a separate 16-byte identifier derived from the first 16 bytes of `HKDF(M, V, "bgr-vault/v1/bio-tag")`. The app uses the identifier to relate enrollment to the open gallery. It is distinct from the GCM tag. A local pin can compare the SHA-256 of the legacy public key with the enrolled value. Older installations can supply the public key itself for that comparison.

## Permission

LightPath Apps, LLC permits anyone to use, copy, translate and redistribute this specification and to develop, use and distribute independent implementations, including commercial software, without a fee or prior approval. This permission is perpetual and irrevocable for this version of the specification. It covers only rights we control and excludes the source code of Private Gallery, VaultKit and our other software, as well as our names and logos. We provide this specification “AS IS” without warranties of any kind, express or implied.
