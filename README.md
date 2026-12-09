# Cyberpunk 2077 Resource Paths

## cyberpunk2077-resource-paths.7z

A SQLite database (`cyberpunk2077-resource-paths.db`) mapping FNV1a64 file hashes to
human-readable resource paths for Cyberpunk 2077 versions 2.31, 2.5 and 2.51,
including all Phantom Liberty (EP1) content. All paths have been verified against the
real game archive indexes.

For each game version it lists every shipped file (544,670 in 2.31, 553,470 in 2.5,
553,511 in 2.51) with its resolved path (99.99%, 99.90% and 99.89% coverage) and, for
the base game and EP1 copy of the file, the content hash, size and segment count from
the archive index. That makes it possible to see which files changed between versions
(179,688 from 2.31 to 2.5, 24,616 from 2.5 to 2.51) and which base game files Phantom
Liberty replaces with its own copy.

The database also includes 206,778 unshipped paths -- valid resource paths that
resolve correctly but are not present in any cooked archive. These represent cut
content, development-only assets, source assets, and files renamed or merged before
shipping.

The schema is the same as in the 2.0 release: one table per game version. Releases
before 2.0 used a single `paths` table; the README below has a migration table. The
uncompressed legacy 2.31 database is no longer included.

The database is useful for any tool that needs to resolve game file hashes to
readable paths or compare game versions, such as mod conflict checkers, asset
browsers, patch-impact checks, or modding utilities.

See [cyberpunk2077-resource-paths/README.md](cyberpunk2077-resource-paths/README.md)
for the full schema, hash algorithm, and usage examples.

# images

Contains images used for my mod release pages in a subfolder with their specific mod id.
