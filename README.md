# Private Gallery file formats

These specifications describe the formats implemented in Private Gallery 1.3.0 (37) for Android, iPhone, iPad and Mac, including older formats the apps can read.

| Document | What it covers |
| --- | --- |
| [Credentials and keys](credentials.md) | Passwords, recovery keys, the 2,048-byte key file, device unlock and key derivation |
| [Encrypted media](media.md) | Two age files per item, the older BGRE v3 container and the binding between data and metadata |
| [Authenticated records](records.md) | Record authentication, organization history and the use of these formats for local app data |
| [Encrypted backups](backups.md) | ZIP archives, incremental folder backups, restore points and object verification |

For a backup viewer, start with the [backup container](backups.md). Work on a copy supplied by the owner. The normal input is the backup and its password or recovery key. A credential cannot supply missing files. An ordinary media viewer can leave device unlock data and app-local records alone.

## Reading the tables

Offsets start at zero. Lengths are in bytes. A range such as 0–39 includes both ends. Multi-byte integers in the application formats are unsigned big-endian. Formats such as ZIP have their own conventions. `u8`, `u32` and `u64` denote integers of the given bit width. `A ‖ B` means the bytes of A followed by those of B. Quoted labels and magic strings are literal ASCII without a terminator. JSON is UTF-8. Timestamps are milliseconds since the Unix epoch. Hex strings use lower-case digits unless a document says otherwise. Zero fields consist entirely of zero bytes.

`H` is SHA-256. `HKDF(input, salt, info)` is [HKDF-SHA-256](https://www.rfc-editor.org/rfc/rfc5869) with extract and expand, yielding 32 bytes unless otherwise specified. `AES-GCM` here uses a 256-bit key, 12-byte nonce and a 16-byte tag appended to the ciphertext. Associated data is abbreviated AAD. A failed authentication yields no accepted plaintext. Writers use cryptographic randomness for fresh secrets and for values specified as random. Follow the exact per-format rules for derived keys, nonces and labels.

## Scope

These documents cover the cryptographic operations used to read and write the file formats, including key derivation, credential changes, encryption and authentication. They leave out internal field codes and some application rules for accepting newly created files. The repository contains no application or reader source, executables, personal media, credentials or sample vaults. An authenticated file can be a valid older copy. Checks on the bytes alone cannot establish that an archive is the most recent copy or includes every item the owner ever stored. Keep the original intact when a version is unknown, history conflicts or a part is missing.

See the [license](LICENSE) for permission to redistribute and implement these formats.

## Permission

LightPath Apps, LLC permits anyone to use, copy, translate and redistribute this specification and to develop, use and distribute independent implementations, including commercial software, without a fee or prior approval. This permission is perpetual and irrevocable for this version of the specification. It covers only rights we control and excludes the source code of Private Gallery, VaultKit and our other software, as well as our names and logos. We provide this specification “AS IS” without warranties of any kind, express or implied.
