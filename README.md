# ghiant

Headless Ghidra decompiler runner that exports every function in a binary to
its own `.c` file and bundles the results into a single zip archive — a quick
way to feed an entire binary's pseudo-C into Claude Code (or any other LLM /
static-analysis pipeline) for vulnerability review.

## Why

Opening Ghidra's GUI and copying decompiled functions one by one does not
scale. This wraps Ghidra's headless analyzer with a Jython post-script so a
single command turns a binary into a flat archive of per-function source
files, ready to be read, grepped, or shipped into another tool.

## Requirements

- Ghidra 11.x (the `support/analyzeHeadless` launcher must exist)
- Java runtime that Ghidra itself supports (JDK 17+ for Ghidra 11)
- Python 3.8+ for the entry-point script (the post-script runs under Ghidra's
  bundled Jython, no extra install needed)

## Layout

| File | Role |
| --- | --- |
| `ghidra_decompile.py` | CLI entry point. Parses arguments, runs Ghidra headless, zips the output. |
| `ExportDecompiled.py` | Ghidra Jython post-script. Iterates every function and writes `<name>_<address>.c`. Skips thunks and external functions. |

Both files must live in the same directory so the entry point can pass it as
`-scriptPath` to `analyzeHeadless`.

## Usage

```bash
python3 ghidra_decompile.py <ghidra_install_root> <binary> [-o OUTPUT] [--keep-project]
```

Examples:

```bash
# Default: writes ./target.bin_decompiled.zip next to the binary
python3 ghidra_decompile.py /opt/ghidra_11.1_PUBLIC ./target.bin

# Custom output path, preserve the Ghidra project for later GUI inspection
python3 ghidra_decompile.py ~/ghidra ./fw.elf \
    -o /tmp/fw_decomp.zip \
    --keep-project
```

### Arguments

- `ghidra_path` — Ghidra install root (the directory that contains
  `support/analyzeHeadless`).
- `binary` — File to analyze. Anything Ghidra can import (ELF, PE, Mach-O,
  raw firmware with the right loader, etc.).
- `-o, --output` — Destination zip path. Defaults to
  `<binary>_decompiled.zip` next to the binary.
- `--keep-project` — Copy the throw-away Ghidra project to
  `<binary>_ghidra_project` so you can reopen it in the GUI later. Without
  this flag the project is deleted at the end of the run.

## How it works

1. Creates a temporary directory for both the Ghidra project and the
   decompiled `.c` output.
2. Invokes `analyzeHeadless` with `-import` (auto-analysis) followed by the
   `ExportDecompiled.py` post-script.
3. The post-script opens a `DecompInterface`, walks every function returned by
   `FunctionManager.getFunctions(True)`, decompiles each with a 60 s timeout,
   and writes the resulting C to disk. Filenames are
   `<sanitized_name>_<entry_address>.c` so collisions on common names like
   `FUN_00401000` cannot clobber each other.
4. After headless exits, the entry point zips every `.c` file (DEFLATE) into
   the requested output path and tears down the temp dir (unless
   `--keep-project` was set).

## Tuning

- **Per-function timeout** — change the `60` in
  `decomp.decompileFunction(func, 60, monitor)` inside `ExportDecompiled.py`.
- **Filtering** — drop or extend the `isThunk() / isExternal()` skip in the
  same loop to include/exclude more function classes.
- **Compression** — swap `ZIP_DEFLATED` for `ZIP_BZIP2` or `ZIP_LZMA` in
  `ghidra_decompile.py::make_zip` if archive size matters more than speed.

## Workflow with Claude Code

```bash
python3 ghidra_decompile.py /opt/ghidra ./target.bin -o decomp.zip
unzip -d decomp/ decomp.zip
cd decomp && claude
```

Then ask Claude Code things like:

- "Find every function that calls `strcpy`, `sprintf`, `gets`, or `memcpy`
  with a length derived from user input."
- "Trace data flow from `recv` / `read` sinks into command-execution APIs."
- "List functions with stack buffers larger than 256 bytes that also call
  `memcpy`, ordered by attacker-reachability."

## Caveats

- Only run this against binaries you own, CTF challenges, or targets covered
  by an explicit authorization to test.
- Ghidra's auto-analysis of large binaries can take a long time; the script
  is silent during that phase apart from Ghidra's own log lines.
- The decompiler output is best-effort C — types, parameter counts, and
  control flow may be wrong. Always cross-check critical findings against the
  disassembly.
