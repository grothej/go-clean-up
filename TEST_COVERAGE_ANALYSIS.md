# Test Coverage Analysis

## Current State

The project has **50% overall statement coverage**. There is 1 test file (`cmd/clean_test.go`)
containing 3 test functions, all of which are integration-level tests of the `Clean()` function.

### Per-function coverage

| Function | File | Coverage |
|---|---|---|
| `Clean()` | `cmd/clean.go:41` | 76.2% |
| `isFileCleanable()` | `cmd/clean.go:78` | 100% |
| `IsExtensionCleanable()` | `cmd/clean/fileExtension.go:20` | 0% (only tested indirectly) |
| `IsFileOlderThanTTL()` | `cmd/clean/fileTTL.go:20` | 0% (only tested indirectly) |
| `DeletableFsys.GetFsys()` | `cmd/deletableFS.go:18` | 0% |
| `DeletableFsys.Remove()` | `cmd/deletableFS.go:22` | 0% |
| `Execute()` | `cmd/root.go:20` | 0% |

## Proposed Improvements

### 1. Unit tests for `cmd/clean` package — HIGH PRIORITY

`IsExtensionCleanable()` and `IsFileOlderThanTTL()` show 0% per-package coverage because
Go's coverage tool measures per-package. The existing tests call them cross-package from `cmd`,
which doesn't register. These core decision-making functions deserve dedicated unit tests.

#### `cmd/clean/fileExtension_test.go`

- Test each cleanable extension (`.log`, `.DS_Store`, `.dmg`, `.cache`, `.tmp`, `.bak`, `.backup`)
- Test non-cleanable extensions (`.txt`, `.go`, `.yaml`, `.json`)
- Test files with no extension
- Test the `~$*` entry — this is a **bug**: it exists as a literal map key, but `filepath.Ext()`
  will never return `"~$*"`. The intent is to match Office temp files like `~$document.docx`,
  but the implementation doesn't handle this.

#### `cmd/clean/fileTTL_test.go`

- Test file exactly at the 6-month boundary
- Test file 1 day past TTL / 1 day before TTL
- Test file with zero-value ModTime
- Test very old files (years old)
- Test freshly created files

### 2. Error path coverage in `Clean()` — HIGH PRIORITY

`Clean()` is at 76.2%. The untested branches are:

- `clean.go:44-46`: WalkDir callback receiving an error (returns `fs.SkipDir`)
- `clean.go:49-52`: `fs.Stat()` failing on a path
- `clean.go:59-60`: `Remove()` failing

Proposed: Create mock implementations that return errors to exercise each branch.

### 3. Negative assertions — MEDIUM PRIORITY

Current tests only verify that *kept* files still exist. They never explicitly assert that files
which should have been deleted are actually gone.

Proposed additional assertions:

- Explicitly check deleted files are absent after `Clean()` runs
- Test empty filesystem (no files to clean)
- Test filesystem with only directories
- Test deeply nested paths
- Test files with special characters in names

### 4. `DeletableFsys` integration tests — MEDIUM PRIORITY

The production `DeletableFsys` struct has 0% coverage. Tests use a `deletableMapFS` test double.

Proposed:

- Create temp files via `os.MkdirTemp`, wrap with `DeletableFsys`, call `Remove()`, verify deletion
- Test `Remove()` on a non-existent file
- Test `GetFsys()` returns a valid `fs.FS`

### 5. `--dry-run` flag — MEDIUM PRIORITY

The `IsDryRun` flag is declared in `root.go` but never referenced in any logic. This is dead code.
Either implement dry-run mode and test it, or remove the dead code.

### 6. CLI integration tests — LOW PRIORITY

The cobra command's `Run` function in `clean.go:18-33` has logic for `Dir` handling that isn't tested.

Proposed:

- Test with `--dir` pointing to a temp directory
- Test default behavior (no `--dir` flag)
- Test with invalid/non-existent directory

## Bug: `~$*` extension entry

`cleanableExtensions` contains `"~$*"` as a map key, but `filepath.Ext("~$document.docx")` returns
`".docx"`, not `"~$*"`. This pattern will never match. A unit test would immediately surface this.
The fix requires checking the filename prefix separately from the extension lookup.
