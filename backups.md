# Encrypted backups

Private Gallery 1.3.0 · ZIP versions 1 and 2, folder points 1 and 2 · [Format index and byte conventions](README.md)

A ZIP holds one inventory and its files. A folder can hold many restore points that share immutable encrypted files. Both retain the [key file](credentials.md) and the original [encrypted items](media.md) byte for byte. Use the credential that applied when the backup was made. A change to a live gallery does not rewrite existing portable copies.

For normal restoration, check that both 2,048-byte key-file copies agree and pass admission. Preserve the input on an error. Separate a recoverable item from a complete verified backup in any user report. Use independent output paths selected by the owner. Treat names, sizes and dates supplied by a storage provider as untrusted.

## ZIP

The archive uses ordinary ZIP or ZIP64 with stored or deflated entries. The data inside each encrypted item provides its confidentiality. There is no additional ZIP password layer. Entries have top-level names only. Reject duplicate entries, directories, links, paths and names outside the format. Version 2 writers use the following order.

| Entry | Description |
| --- | --- |
| `READ-ME-FIRST.txt` | UTF-8 instructions, up to 64 KiB |
| `vault-key-a.bgrkey`, `vault-key-b.bgrkey` | Two identical key files |
| `manifest.json` | UTF-8 JSON, at most 64 KiB, up to 32 levels deep |
| Vault files | Each portable item part, with suffix `.age`, `.meta.age`, `.bgr` or `.bgr.old` |
| `files.json` | Ordered inventory, at most 64 MiB and 210,000 vault files |

The manifest has `format` equal to `lightpath-vaultkit-backup`, integer `version` equal to 2, nonnegative `createdAt`, `vaultId` as 32 hex digits and a `keyFile` object with `size` equal to 2048 and `sha256` equal to the 64-digit hex hash of one complete copy.

The version 2 inventory uses a fixed UTF-8 line layout. Names in angle brackets below represent values. Omit the angle brackets when inserting them.

| Line | Exact pattern before the line feed |
| --- | --- |
| First | `{"count":<count>,"totalBytes":<sum>,"files":[` |
| Each file | `{"name":"<name>","size":<bytes>,"modified":<time>,"sha256":"<digest>"}` |
| Last | `]}` |

Add a comma after each file row except the last file row. Every line ends in a single LF, including the last. The empty list has just the first and last lines. There is no other whitespace, escaping or reordering. Use unsigned decimal integers below 2⁶³ with no leading zeros except the number zero. The list follows the archive's vault-file order. Hash the exact encrypted entry contents after ZIP decompression. `modified` is the stored file timestamp, with dates before the epoch written as zero. The count and byte sum cover just the vault files. Each must have at least one byte, with a minimum of 148 for `.bgr`.

The version 1 writer starts with `README.txt` and the two keys, then writes only `.bgr` items and ends with `manifest.json`. That manifest uses version 1, adds `vaultFormat` equal to 3 and includes `count`, `totalBytes` and the `files` array directly. File rows have the same four fields. There is no `files.json`. The v1 limits are 8 MiB for the manifest, 32 levels and 100,000 vault files.

Check the key-file digest and identifier, item names, case uniqueness, sizes, dates, digests, counts and sums. ZIP CRCs and these unkeyed public digests are useful for detecting damage and missing entries. They do not authenticate the author of a ZIP. Verify the embedded ciphertext and any required [record authentication](records.md) separately. The archive can reveal counts, opaque names, file sizes and times.

## Folder sets

A set is a directory `pgset-<set>`. The key file must be byte-for-byte identical across all restore points in a set. Start a new set if the key file changes, including after a credential change. Earlier sets still use their original credentials. The same layout can be stored in a provider such as Google Drive. The Android Drive folder markers are `pgSet` equal to the set identifier and `pgKind` equal to `set-v1`. The encrypted file formats are independent of provider transport and access tokens.

A restore point is a file `p-<point>`. An object `o-<object>` contains the exact stored bytes of a vault file. Set, point and ordinary object identifiers are 16 random bytes written as 32 lower-case hex digits. The all-zero identifier is reserved. A legacy preview index has a derived name described below. Only a checked point gives meaning to its listed objects. An unreferenced object can be part of an interrupted copy. Leave it alone.

### Descriptor

Integers are unsigned big-endian with 64-bit values below 2⁶³. All binary structures here must end exactly at the described boundary.

| Offset | Bytes | Meaning |
| ---: | ---: | --- |
| 0 | 8 | ASCII `PGPOINT2` or `PGPOINT1` |
| 8 | 2048 | Key file A |
| 2056 | 2048 | Key file B |
| 4104 | 4 | Length `R` of sealed root |
| 4108 | 4 | Length `I` of sealed inventory |
| 4112 | `R` | Sealed root |
| `4112 + R` | `I` | Sealed inventory |

| Property | Point 2 | Point 1 |
| --- | --- | --- |
| Outer seal for each part | One binary age file without a companion | One BGRE v3 file |
| `R` | 1–16,384 | 148–16,384 |
| `I` | 1–33,619,968 | 148–4,210,688 |
| Root namespace | `private-gallery/backup/v2` | `private-gallery/backup/v1` |
| Root payload magic | `PGROOT02` | `PGROOT01` |
| Inventory magic | `PGFILES2` | `PGFILES1` |
| Inventory plaintext limit | 32 MiB | 4 MiB |
| Entry limit | 150,000 | 50,000 |

For version 1 the MIME type is `application/vnd.lightpath.pg-backup`. The two kinds are `pg-backup-root` and `pg-backup-inventory` respectively. For version 2 each part uses the same age encryption profile as the [media files](media.md). The encrypted root and encrypted inventory are separate files embedded in the descriptor.

### Authenticated root

Open the root and verify its [envelope](records.md) with the expected namespace and vault identifier. Require the mutation identifier to match the raw point identifier in the file name. The first revision is 1. Later points increment their parent's revision and identify the parent by SHA-256 of its complete inner envelope, even across a version transition. The root payload is exactly 100 bytes.

| Offset | Bytes | Meaning |
| ---: | ---: | --- |
| 0 | 8 | Root payload magic |
| 8 | 16 | Raw set identifier |
| 24 | 8 | Creation time |
| 32 | 32 | SHA-256 of the key file |
| 64 | 4 | `I` |
| 68 | 32 | SHA-256 of the sealed inventory |

Check set and point names, matching key-file copies, the key-file hash, exact inventory length and inventory hash before interpreting the inventory. The root authenticates the inventory indirectly by hashing its ciphertext. The inventory plaintext starts directly with its own magic.

### Inventory and objects

The inventory begins with the eight magic bytes, a four-byte entry count, then the following fields per entry, in order.

| Bytes | Field |
| ---: | --- |
| 1 | Name length `N` |
| `N` | ASCII vault file name |
| 8 | Modification time |
| 16 | Raw object identifier |
| 8 | Encrypted file length |
| 32 | SHA-256 of the complete encrypted file |
| 32 if present | Only for version 2 names ending in `.bgr`, the preview hash |

Names are strictly increasing in ASCII byte order. Use the same name and size rules as the corresponding ZIP version. Each object ID maps to one length and digest, and each length and digest pair maps to one object ID. Multiple entries may therefore share an object. Where a preview hash is required it must agree for repeated references to the same object. The sum of lengths is below 2⁶³. Reject truncation, duplicates, ambiguous names, unknown versions or trailing bytes without changing the input.

The preview hash is `H(116-byte v3 header ‖ sealed metadata)`. The metadata length includes its tag. This is a different value from the conversion fingerprint in [Encrypted media](media.md). An age pair can use its complete encrypted metadata file for a preview. A complete verification checks the exact object size and digest and all required ciphertext authentication. A preview alone cannot verify the full original.

### Legacy preview index

A version 1 point can have an optional `o-` file whose suffix is the lower-case hex of the first 16 bytes of `H("private-gallery/previews/v1" ‖ point identity)`. Use the raw 32-byte envelope identity. This BGRE v3 file has kind `pg-preview-index` and MIME type `application/vnd.lightpath.pg-backup`. Its inner envelope uses namespace `private-gallery/previews/v1`, revision 1, no parent and the point ID as mutation identifier.

The payload is ASCII `PGVIEWS1`, the 32-byte point identity, a four-byte entry count and one 32-byte preview hash per inventory entry in the same order. Verify identity, count and all bindings. If the index is absent or unusable, check full objects. A version 2 inventory carries its preview hashes directly.

### Reading history

A complete point describes a snapshot independently of the availability of older points. Check parent identities where adjacent revisions are visible. Report conflicting records at a single revision instead of breaking ties by date. To continue from a locally remembered point, validate the chain back to that identity. Show the selected point's date, including when an older complete point is used. A provider may have returned only part of the history.

For linked items, the reference is the lower-case hex of `H(ASCII entry name ‖ raw 32-byte file digest)`. Use the `.bgr` entry or the `.meta.age` entry of a pair. A converted item can also retain the former reference made from its former `.bgr` name and the digest in `was.file`. This lets a viewer associate an item across storage changes without treating a display name as an identifier.

## Permission

LightPath Apps, LLC permits anyone to use, copy, translate and redistribute this specification and to develop, use and distribute independent implementations, including commercial software, without a fee or prior approval. This permission is perpetual and irrevocable for this version of the specification. It covers only rights we control and excludes the source code of Private Gallery, VaultKit and our other software, as well as our names and logos. We provide this specification “AS IS” without warranties of any kind, express or implied.
