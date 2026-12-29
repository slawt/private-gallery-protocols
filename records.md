# Authenticated application records

Private Gallery 1.3.0 · Envelope version 1 · [Format index and byte conventions](README.md)

An item encrypted to a recipient can be made by a holder of the public key. For organization data and other state where authorship matters, the application also checks an inner envelope authenticated with a key derived from the opened master secret. This lets the reader check for a writer with that secret. It cannot identify a particular person or prove that a provider returned the latest valid snapshot.

## Envelope

Use the master key `M` and vault identifier `V` from the [authorized opening](credentials.md). The envelope is normally inside [age or BGRE encryption](media.md). Its fixed header occupies 96 bytes. All numeric fields are big-endian.

| Offset | Bytes | Meaning |
| ---: | ---: | --- |
| 0 | 8 | Magic `56 4b 41 52 0d 0a 1a 0a` |
| 8 | 2 | Version 1 |
| 10 | 2 | Zero |
| 12 | 1 | App data, not needed for reading |
| 13 | 3 | Zero |
| 16 | 16 | `V` |
| 32 | 8 | Revision from 1 through 2⁶³−1 |
| 40 | 16 | Nonzero mutation identifier |
| 56 | 32 | Parent identity, all zero exactly at revision 1 |
| 88 | 2 | Namespace length `N`, 1–128 |
| 90 | 2 | Zero |
| 92 | 4 | Payload length `L`, 0–4,194,304 |
| 96 | `N` | Namespace bytes |
| `96 + N` | `L` | Exact payload bytes |
| `96 + N + L` | 32 | HMAC-SHA-256 tag |

Namespaces use lower-case ASCII letters, decimal digits, dot, underscore, slash and hyphen. There is no terminator, normalization, padding or trailing data. The maximum envelope length is 4,194,560 bytes.

The tag covers every byte before the tag in order, using `HKDF(M, V, "vaultkit-record/v1/auth")` as the key. The namespace is part of the authenticated bytes. Derive the key with the **expected** identifier from the key file. Bound the total length before allocating or parsing. Verify the tag with a constant-time comparison before trusting a revision or reading a payload. Check magic, version, identifier, lengths, zero fields, mutation, parent and exact expected namespace. Include byte 12 as stored when verifying the tag and computing the identity. The app also checks this byte against the context of the opened key set. The codes are outside the viewer format. A newer authenticated version is unsupported.

The identity of a record is SHA-256 of the complete envelope **including** the tag. Re-encoding just the JSON can change that identity. Re-encrypting an unchanged envelope in a different outer format does not change it. A history starts at revision 1. A new revision carries the identity of the preceding record and its revision plus one. Independent snapshots can each be revision 1. Mutation identifiers are fresh nonzero 16-byte values, or the already chosen point identifier for the [backup records](backups.md) specified there.

## Organization

The namespace is `private-gallery/organization`. The outer media metadata uses `name` equal to `organization`, `kind` equal to `gallery-organization` and `mime` equal to `application/vnd.lightpath.private-gallery.organization`. Either of the latter two reserved markers is enough to route a file away from ordinary media. The content holds the complete envelope. Both paired and legacy items can occur in a single history.

The payload is a complete UTF-8 JSON snapshot. `format` is `lightpath-private-gallery-organization`. The integer `version` selects the following fields. The payload version is independent of the envelope version, the type of outer file and the application version.

| Version | Required structure |
| --- | --- |
| 1 | `format`, `version`, `albums`, `favorites` and `displayNames`. An album has `id`, `name` and `members`. Favorites and members are arrays of media IDs. Each display name has `id` and `name`. |
| 2 | Version 1 fields plus `tags`, `ratings` and `savedViews`. Each album adds `parentId` (empty for a root) and `order` (an ordered prefix of distinct members). A tag row has `id` and `values`. A rating has `id` and integer `value` from 1 through 5. A saved view has `id`, `name` and `rule`. |
| 3 | Version 2 fields plus `trashed`, an array of distinct media IDs paired with removal times in rows containing `id` and `at`. Media in this list can still exist in the backup. Keep it separate from the normal display. |

A saved view combines its criteria with logical AND. Its fields are `query`, `tag`, `minRating`, `mediaType`, `orientation`, `extension`, `minBytes`, `minTags`, `albumId` and `favoritesOnly`. Empty strings, zero minima and `any` are the corresponding unset criteria. Identifiers retain case and use the portable item alphabet. Membership references the stem, so a conversion can keep its original organization. Stale references alone do not indicate an unreadable photo.

A compatible reader checks strict JSON, no duplicate keys or set entries, no unexpected keys for a known schema, valid references and an acyclic album hierarchy. Limits include eight levels of nesting, 300,000 values, 1,000 albums, 50,000 memberships, 50,000 favorites, 10,000 display names, 50,000 tag assignments, 50,000 ratings, 1,000 saved views and 50,000 retained deletion rows. Use NFC for labels and keep the original media name apart from the chosen display name.

Choose the highest valid unambiguous revision across storage formats. Identical envelope identities at one revision are duplicates. Distinct identities at one revision are a conflict. File times and enumeration order cannot settle it. Where adjacent revisions exist, compare the parent with the prior identity. Older history can have been compacted. Keep an unreadable or newer catalog intact and show any fallback as an older copy. Media can be read independently.

## Other uses of the envelope

The following table gives the complete namespace suffix after the literal prefix `private-gallery/`. A single-file seal is one age file for the same gallery recipient, with the envelope as plaintext and no metadata companion. Older local storage can use a BGRE v3 container. The app also uses ordinary encrypted payloads without a record where no record is specified.

| Namespace suffix | Encrypted content and binding |
| --- | --- |
| `backup/v1`, `backup/v2` | Chained restore-point root. The root authenticates the separate sealed inventory and its length as described in [Encrypted backups](backups.md). |
| `previews/v1` | Optional legacy prefix index bound to a particular restore point and inventory order. |
| `linked-items-android/v1/<bucket>`, `linked-items-apple/v1/<bucket>` | Device-local import links, including source revision and identity, item identifiers, fingerprints and applied changes. The bucket is the first byte of the hexadecimal reference modulo 64, written as a decimal integer from 0 to 63 without leading zeros. |
| `discovery-android-v1`, `discovery-apple-v1` | Device-local search pages, separately authenticated, containing derived media facts. |
| `backup-location-apple/v1` | A saved local reference to the selected backup location on Apple devices. |
| `share-receipt-apple/v1` | A receipt for an Apple share import. The extension and app use the same gallery formats. |
| `pending-result-apple/v1` | A pending local action result on Apple devices. |

The local snapshots in the last five rows use revision 1, a fresh mutation identifier and no parent. The Apple share-receipt reader also recognizes older v3 receipt payloads without this inner envelope. Android intake receipts use an ordinary single-file seal directly over receipt bytes, with a v3 read path for older files. An inventory is authenticated indirectly by its root. A reader must use the expected object type to decide which inner check applies.

Device-local search, link, location and receipt schemas are internal cache or interface data. A portable viewer can omit them. SHA-256 fingerprints and shortened digests used to associate items, caches or local choices do not grant access to a vault. Store purchases do not provide any of the encryption keys.

## Permission

LightPath Apps, LLC permits anyone to use, copy, translate and redistribute this specification and to develop, use and distribute independent implementations, including commercial software, without a fee or prior approval. This permission is perpetual and irrevocable for this version of the specification. It covers only rights we control and excludes the source code of Private Gallery, VaultKit and our other software, as well as our names and logos. We provide this specification “AS IS” without warranties of any kind, express or implied.
