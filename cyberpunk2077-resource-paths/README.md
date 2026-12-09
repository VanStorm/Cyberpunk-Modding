# cyberpunk2077-resource-paths.db

> **Note:** The database is distributed as `cyberpunk2077-resource-paths.7z`. It
> contains `cyberpunk2077-resource-paths.db` with game versions 2.31, 2.5 and 2.51 in
> the schema described below. The schema of the releases before 2.0 (single `paths`
> table) is gone; see [Migrating from the previous schema](#migrating-from-the-previous-schema).

A SQLite database mapping FNV1a64 file hashes to human-readable resource paths for
Cyberpunk 2077 (including Phantom Liberty / EP1), with per-version file data.

For every game version it lists every file the game ships: its hash, its path
(where known), and for the base game and EP1 copy of the file the content hash,
size and segment count stored in the archive index. This lets you resolve hashes
to paths, compare what changed between game versions, and see which base game
files Phantom Liberty ships its own copy of.

All paths have been verified against the real game archive indexes. Paths that
resolve correctly but are not present in any archive (cut content, dev-only
assets, source assets) are kept in the `unshipped` table.

## Stats

| Metric | 2.31 | 2.5 | 2.51 |
|---|---|---|---|
| Files shipped (unique hashes) | 544,670 | 553,470 | 553,511 |
| Resolved paths | 544,620 | 552,892 | 552,929 |
| Unresolved hashes | 50 | 578 | 582 |
| Coverage | 99.99% | 99.90% | 99.89% |
| Base game only | 427,174 | 436,272 | 436,308 |
| EP1 only | 84,487 | 84,742 | 84,751 |
| In both, EP1 copy differs | 26,099 | 25,431 | 25,427 |
| In both, EP1 copy identical | 6,910 | 7,025 | 7,025 |
| Phantom entries (no data) | 0 | 0 | 0 |

| Metric | Value |
|---|---|
| Unshipped paths (version independent) | 206,778 |
| Distinct resolved paths across all versions | 553,671 |
| Unresolved hashes across all versions | 585 (3 of them not shipped in the latest version) |
| Archives scanned | `archive\pc\content` (base game) and `archive\pc\ep1` |
| 2.31 to 2.5 | 179,688 files changed, 9,507 added, 707 removed |
| 2.5 to 2.51 | 24,616 files changed, 173 added, 132 removed |

## Background

Cyberpunk 2077 `.archive` files index resources by 64-bit FNV1a64 hashes with no
embedded path strings. Base-game archives contain no custom data sections at all,
meaning the only way to recover human-readable paths is to extract them from the
game's own resource files.

This database was built through multiple passes, then verified against the game archives:

1. **Archive index scan** -- every base game and EP1 archive index was read for each
   game version. This gives the complete list of shipped hashes and, per file, the
   SHA1 content hash, decompressed size and segment count recorded in the index.

2. **CR2W import extraction** -- every file in every base-game and EP1 archive was
   decompressed via Oodle Kraken and its CR2W import table parsed to collect all
   referenced resource paths.

3. **External source ingestion** -- additional paths ingested from MlsetupBuilder
   `materialDB.json` and `tablemodels.json` (44K+ `.glb` model paths), and from the
   REDmod tweak and script sources, which spell out resource paths that the game
   itself stores only as hashes.

4. **Deep body scan** -- full regex scan of decompressed CR2W property and export
   data (beyond the imports table) found additional paths embedded as string
   properties.

5. **WolvenKit JSON exports** -- a set of exported game files was scanned for
   `DepotPath.$value` references, adding further paths.

6. **Smart resolution** -- GPU-accelerated dictionary search: every known file
   name (with common name endings such as texture variants and LOD levels) tried in
   every known directory. For unresolved files that import other resources, names
   are also built from the names of those imports and tried in the directories
   around them.

7. **Token recombination** -- GPU-accelerated per-directory token recombination:
   filename tokens extracted from resolved paths recombined (1-6 tokens) and
   matched against remaining unresolved hashes, including cross-directory token
   augmentation and numeric range expansion.

8. **Id enumeration** -- generated names are enumerated on the GPU where resolved
   paths show the pattern: every 32-bit value for names with an 8-digit hex id
   (reflection probes) and every number in folders of numbered files (sound media).

9. **Verification pass** -- every path is normalized (backslash collapse,
   lowercase) and must hash to its row's hash; a hash has the same path in every
   version; unshipped hashes appear in no version; the per-file columns are
   consistent; and the newest version's table is compared against a fresh read of
   the installed game's archive indexes. The database is only published when every
   check passes.

In the GPU passes (6 to 8) a candidate only counts when its hash is the hash of a
shipped file without a path, and each unresolved file is only matched with the
extensions that fit its file type (read from the file itself), which keeps chance
collisions out.

A path is valid for every game version (the hash is computed from the path alone),
so a path found while scanning one version also resolves that hash in every other
version that ships it.

## Schema

### files_&lt;version&gt;

One table per game version, named after the version code: `files_2310` (2.31),
`files_2500` (2.5), `files_2510` (2.51). One row per hash shipped in that version. Every column after
`path` exists twice, once for the base game copy (`basegame_`, from
`archive\pc\content`) and once for the Phantom Liberty copy (`ep1_`, from
`archive\pc\ep1`). A scope's columns are NULL when the file isn't in that scope.

| Column | Type | Description |
|---|---|---|
| hash | INTEGER (PK) | FNV1a64 hash, stored as signed int64 |
| path | TEXT | Human-readable resource path; NULL if unresolved |
| basegame_sha1 | TEXT | SHA1 from the archive index, 40 lowercase hex characters; NULL if not in the base game or a phantom entry |
| basegame_size | INTEGER | Decompressed size in bytes (sum of all segments) |
| basegame_segments | INTEGER | Number of data segments; NULL = not in the base game, 0 = phantom entry |
| ep1_sha1 | TEXT | Same as `basegame_sha1`, for the EP1 copy |
| ep1_size | INTEGER | Same as `basegame_size`, for the EP1 copy |
| ep1_segments | INTEGER | Same as `basegame_segments`, for the EP1 copy |

Every row is present in at least one scope (a CHECK constraint enforces it). The
hash is the only index. To look up a path, compute its hash (see below).

**About the SHA1:** it is the hash CD Projekt RED stores in each archive index entry,
not one computed by this database. For files with a single segment it equals the
SHA1 of the decompressed file. For files with buffers (2+ segments) it covers the
data differently, so it can't be compared against an extracted file, but it is
deterministic: it changes exactly when the file's content changes. Use it to compare
versions or scopes, not to verify extracted files with more than one segment.

When a file appears in several archives of the same scope, the copies are identical;
the table holds one of them. Which archive holds a file isn't stored; tools such as
WolvenKit can look that up.

### unshipped

Valid resource paths whose hash does not appear in any game version's archives.
These are cut content, development-only assets, source assets referenced by cooked
files (for example `.glb`, `.xbm` and `.mlmask` sources), or files renamed before
shipping. They are real CDPR resource paths, but the files are not present in the
shipped game and cannot be extracted. If a later game version ships one of them,
it moves into that version's `files_` table.

| Column | Type | Description |
|---|---|---|
| hash | INTEGER (PK) | FNV1a64 hash, stored as signed int64 |
| path | TEXT | Resource path not present in any archive |

### versions

One row per `files_` table.

| Column | Type | Description |
|---|---|---|
| game_version | INTEGER (PK) | Version code, e.g. `2310`, `2500` |
| product_version | TEXT | Version as reported by `Cyberpunk2077.exe`, e.g. `2.31`, `2.5` |
| table_name | TEXT | Name of the version's table, e.g. `files_2500` |
| scanned_at | TEXT | UTC timestamp of the archive index scan |
| entry_count | INTEGER | Number of rows in the version's table |

### Version codes

Version codes follow WolvenKit's numbering (major * 1000 + minor * 100 +
hotfix * 10): 2.31 (2.3 hotfix 1) is `2310`, 2.5 is `2500`, 2.51 (2.5 hotfix 1)
is `2510`. They sort
chronologically as plain integers, so the newest version is
`SELECT table_name FROM versions ORDER BY game_version DESC LIMIT 1`.

### Migrating from the previous schema

| Previous | Now |
|---|---|
| `paths` (one version) | `files_<version>` rows with `path IS NOT NULL` |
| `unresolved` | `files_<version>` rows with `path IS NULL` |
| `phantom_hashes` | rows where every present scope has `segments = 0` |
| `unshipped` | `unshipped` (unchanged columns) |
| `source_archive` columns | not stored |
| `idx_paths_path` index | none; compute the hash of the path instead |

## Hash algorithm

FNV-1a 64-bit, applied to the resource path encoded as UTF-8 bytes (no null
terminator). Paths are lowercase and use backslashes as separators, exactly as they
appear in the game's CR2W import tables.

```python
FNV_OFFSET = 0xCBF29CE484222325
FNV_PRIME  = 0x00000100000001B3

def fnv1a64(path: str) -> int:
    h = FNV_OFFSET
    for byte in path.encode("utf-8"):
        h ^= byte
        h = (h * FNV_PRIME) & 0xFFFFFFFFFFFFFFFF
    return h
```

Hashes are stored as signed int64 (SQLite has no unsigned 64-bit type). Convert
before querying:

```python
def to_signed64(value: int) -> int:
    if value >= 0x8000000000000000:
        return value - 0x10000000000000000
    return value
```

## Examples

```python
import sqlite3

connection = sqlite3.connect("cyberpunk2077-resource-paths.db")
newest = connection.execute(
    "SELECT table_name FROM versions ORDER BY game_version DESC LIMIT 1"
).fetchone()[0]

# Hash to path (newest version)
hash_val = to_signed64(0x1BCD09F6F70A7818)
row = connection.execute(f"SELECT path FROM [{newest}] WHERE hash = ?", (hash_val,)).fetchone()
# -> ('base\\characters\\entities\\player\\player_wa_fpp.ent',)

# Path to hash: compute it, then check whether and where the file ships
path = "base\\characters\\entities\\player\\player_wa_fpp.ent"
row = connection.execute(
    f"SELECT basegame_sha1, ep1_sha1 FROM [{newest}] WHERE hash = ?",
    (to_signed64(fnv1a64(path)),),
).fetchone()
# -> both set: the base game and Phantom Liberty each ship a copy
```

```sql
-- Files that changed between 2.31 and 2.5
SELECT b.hash, b.path
FROM files_2310 a JOIN files_2500 b ON a.hash = b.hash
WHERE a.basegame_sha1 IS NOT b.basegame_sha1 OR a.ep1_sha1 IS NOT b.ep1_sha1;

-- Files added in 2.5
SELECT hash, path FROM files_2500
WHERE hash NOT IN (SELECT hash FROM files_2310);

-- Base game files Phantom Liberty ships a different copy of (2.5)
SELECT hash, path FROM files_2500
WHERE basegame_sha1 IS NOT NULL AND ep1_sha1 IS NOT NULL
  AND basegame_sha1 <> ep1_sha1;

-- Unresolved hashes of a version
SELECT hash FROM files_2500 WHERE path IS NULL;
```

## Path coverage

Resolved paths across all versions, by root folder:

| Prefix | Count | Content |
|---|---|---|
| `base\` | 475,452 | Base game |
| `ep1\` | 77,678 | Phantom Liberty |
| `engine\` | 369 | Engine resources |
| `dlc\` | 172 | DLC content |

## Top file types

Resolved paths across all versions:

| Extension | Count |
|---|---|
| `.wem` | 122,476 |
| `.mesh` | 105,395 |
| `.json` | 74,073 |
| `.xbm` | 56,453 |
| `.streamingsector` | 26,436 |
| `.gidata` | 23,097 |
| `.ent` | 22,197 |
| `.mlsetup` | 17,867 |
| `.anims` | 14,009 |
| `.mi` | 10,583 |

## Relation to other hash databases

WolvenKit ships `red.kark`, a KARK-compressed SQLite database with 1,717,506 file
hashes mapped to archive names. It contains no path strings. This database provides
the path names for essentially all hashes WolvenKit tracks for the shipped game, plus
per-version content hashes that `red.kark` does not have.

## License

Released under CC BY 4.0. See LICENSE for details.

**Attribution:** VanStorm (https://github.com/VanStorm/)

**Acknowledgements:**

- [WolvenKit](https://github.com/WolvenKit/) -- WolvenKit's JSON export
  pipeline was used to extract `DepotPath` references from exported game files.
  WolvenKit's `red.kark` dependency database was used to cross-check unresolved
  hashes, and its game version enum is the basis of the version codes.
- [MlsetupBuilder](https://github.com/Neurolinked/MlsetupBuilder) -- MlsetupBuilder's
  bundled `tablemodels.json` and `materialDB.json` data files contributed resource
  paths.

- REDmod (CD Projekt RED) -- the tweak and script sources shipped with REDmod
  contributed resource paths.

All path strings are derived from Cyberpunk 2077 game files. CD Projekt RED owns
all rights to the original game content. This database contains only file path
strings, their hashes and the content hashes recorded in the archive indexes, no
game assets.
