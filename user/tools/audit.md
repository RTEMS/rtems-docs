% SPDX-License-Identifier: CC-BY-SA-4.0

% Copyright (C) 2026 Chris Johns <chrisj@rtems.org>

(RTEMSAudit)=

# RTEMS Audit

```{index} Tools, rtems-audit
```

The RTEMS Audit ({program}`rtems-audit`) command is an RTEMS tool to audit
toolchain and library archives as well as resolve symbol call trees, RTEMS
SYSINIT records, and section usage (`code`, `data`, `const`, `bss`, `other`)
across ELF object files and static archives.

The tool does not replace tools like `readelf` or `nm`, rather it focuses on
reporting RTEMS-specific build provenance, version consistency, linker-based
system initialisation pulls, and memory footprint impact before or outside of a
full application link.

## Version Auditing

The `--versions` command scans object files and archives (including standard
RTEMS, GCC, and C/C++ libraries when enabled) to report:

- **RTEMS version:** Extracted from the `version.c` object file inside the
  RTEMS archive (matching `rtems_version()` for both git-built and release
  versions).
- **Compiler versions:** Collected from both ELF `.comment` sections and DWARF
  compilation unit `DW_AT_producer` strings, parsed into `Compiler`, `RTEMS`,
  `Build Key`, `RSB`, and `Newlib` fields. If any field other than `Compiler`
  varies across scanned objects, it is reported as an error.
- **Compiler flags:** Extracts common machine/build flags from DWARF
  compilation units using the same filtering approach as `rtems-exeinfo`.

## Call Tree and SYSINIT Auditing

The `--call` command traces the transitive reference graph starting from one
or more root symbols. When an object file is pulled in to satisfy a symbol
reference, `rtems-audit` also inspects that object for
`.rtemsroset._Sysinit.content.*` sections. Each SYSINIT record adds its
ordered initialisation handler, associated RTEMS manager, and transitive call
tree to the report.

By default (`--detail summary`), the report includes:

1. Section usage summary (`code`, `data`, `const`, `bss`, `other`, and total
   allocatable bytes).
2. Audit statistics (archives, object files, functions, data symbols, call
   edges, sections, SYSINIT handlers, RTEMS managers, and unresolved symbols).
3. Unresolved symbols.
4. RTEMS managers added via SYSINIT and the ordered RTEMS SYSINIT table.

Additional detail levels (`calltree`, `sections`, `all`/`full`) add the full
call tree, caller/callee cross-references, and the table of referenced ELF
sections.

## Command

{program}`rtems-audit [options] [symbols...] [objects/archives...]`

### Commands

```{eval-rst}
.. option:: --call sym

   Root symbol to audit. This option may be repeated to trace multiple root
   symbols.
```

```{eval-rst}
.. option:: --versions

   Scan archives and objects for RTEMS and compiler version strings, check
   consistency across objects and DWARF compilation units, and report common
   compiler flags.
```

### Options and Arguments

```{eval-rst}
.. option:: -h, --help

   Report the usage help and exit.
```

```{eval-rst}
.. option:: -V, --version

   Display the version information and then exit.
```

```{eval-rst}
.. option:: -v, --verbose

   Increase the verbose level by 1. The option can be used more than once to
   get more detailed trace and debug information.
```

```{eval-rst}
.. option:: -o file, --output file

   Write the audit report to ``file``. Defaults to ``stdout`` (or ``-``).
```

```{eval-rst}
.. option:: -O format, --out-format format

   Output format: ``txt`` (default), ``md``, or ``json``. If omitted and
   ``--output`` has a ``.md`` or ``.json`` extension, the format is inferred
   automatically.
```

```{eval-rst}
.. option:: -D level, --detail level

   Report detail level for ``--call`` audits: ``summary`` (default for
   ``txt``/``md``), ``calltree`` (or ``calls``), ``sections``, or
   ``all``/``full`` (default for ``json``).
```

```{eval-rst}
.. option:: -f file, --symbol-file file

   Read root symbols to audit from ``file``, one per line. Lines starting with
   ``#`` are treated as comments.
```

```{eval-rst}
.. option:: -L path, --lib-path path

   Add ``path`` to the library search paths. May be repeated.
```

```{eval-rst}
.. option:: -l lib, --lib lib

   Add ``lib`` to the libraries searched across all configured library paths.
```

```{eval-rst}
.. option:: -R libs, --rtems-libs libs

   Override the default RTEMS libraries (comma or space separated; default:
   ``librtemscpu,librtemsbsp``). Ignored if ``-n`` / ``--no-stdlibs`` is set.
```

```{eval-rst}
.. option:: -n, --no-stdlibs

   Do not automatically search standard RTEMS or GCC/libc libraries.
```

```{eval-rst}
.. option:: -C file, --cc file

   Execute ``file`` as the target C compiler.
```

```{eval-rst}
.. option:: -E prefix, --exec-prefix prefix

   Specify the RTEMS tool prefix (ignored when ``--cc`` is provided).
```

```{eval-rst}
.. option:: -c cflags, --cflags cflags

   Pass additional C compiler flags when querying toolchain library paths.
```

```{eval-rst}
.. option:: -r path, --rtems path

   RTEMS BSP install path.
```

```{eval-rst}
.. option:: -t path, --rtems-tools path

   RTEMS tools install path.
```

```{eval-rst}
.. option:: -B bsp, --rtems-bsp bsp

   RTEMS ``arch/bsp`` specification.
```

### Detail Levels

- `summary` — Usage summary, audit statistics, unresolved symbols, RTEMS
  managers, and SYSINIT table (default for `txt` and `md`).
- `calltree` | `calls` — Adds the call tree (call signature and
  `archive:object`) and caller/callee cross-reference tables.
- `sections` — Adds the table of ELF sections referenced in the call tree.
- `all` | `full` — Full report with per-node section and size annotations in
  the call tree (default for `json`).

### Output Formats

- `txt` — Plain text report (default).
- `md` — Markdown report.
- `json` — Structured JSON report.

## Examples

### Version Audit (`--versions`)

Scan the installed RTEMS BSP and toolchain archives including C++ for
RTEMS version, compiler metadata, consistency checks, and common DWARF
compiler flags:

```none
$ rtems-audit --versions \
    --rtems-tools=/opt/work/rtems/@rtems-ver-major@ \
    --rtems=/opt/work/rtems/@rtems-ver-major@ \
    --rtems-bsp=riscv/rv64imac \
    -lstdc++
RTEMS Audit - Versions
======================

Objects scanned: 2557

RTEMS:
------
  Version: @rtems-ver-major@.0.0.9244b4082b14d0e1580f0853560ce5ec892bb596

Compiler:
---------
  All objects match: yes (2543 objects with .comment, 117 DWARF CUs, 4 unique)

  Raw:       GCC: (GNU) 15.2.0 20250808 (RTEMS @rtems-ver-major@, Build 2026.06.12, RSB 677c31c6360ca84c78e310af46c9f5b4e3ca199c, Newlib 7d4336cf)
  Compiler:  (GNU) 15.2.0 20250808
  RTEMS:     RTEMS @rtems-ver-major@
  Build Key: 2026.06.12
  RSB:       677c31c6360ca84c78e310af46c9f5b4e3ca199c
  Newlib:    7d4336cf

  Raw:       GCC:  GNU C23 15.2.0 20250808 (RTEMS @rtems-ver-major@, Build 2026.06.12, RSB 677c31c6360ca84c78e310af46c9f5b4e3ca199c, Newlib 7d4336cf)
  Compiler:  GNU C23 15.2.0 20250808
  RTEMS:     RTEMS @rtems-ver-major@
  Build Key: 2026.06.12
  RSB:       677c31c6360ca84c78e310af46c9f5b4e3ca199c
  Newlib:    7d4336cf

  Raw:       GCC:  GNU C++17 15.2.0 20250808 (RTEMS @rtems-ver-major@, Build 2026.06.12, RSB 677c31c6360ca84c78e310af46c9f5b4e3ca199c, Newlib 7d4336cf)
  Compiler:  GNU C++17 15.2.0 20250808
  RTEMS:     RTEMS @rtems-ver-major@
  Build Key: 2026.06.12
  RSB:       677c31c6360ca84c78e310af46c9f5b4e3ca199c
  Newlib:    7d4336cf

  Raw:       GCC:  GNU C++98 15.2.0 20250808 (RTEMS @rtems-ver-major@, Build 2026.06.12, RSB 677c31c6360ca84c78e310af46c9f5b4e3ca199c, Newlib 7d4336cf)
  Compiler:  GNU C++98 15.2.0 20250808
  RTEMS:     RTEMS @rtems-ver-major@
  Build Key: 2026.06.12
  RSB:       677c31c6360ca84c78e310af46c9f5b4e3ca199c
  Newlib:    7d4336cf

Compiler Flags:
---------------
  Common flags: 5
  | -ftls-model=local-exec -mabi=lp64 -mcmodel=medany -misa-spec=20191213 -march=rv64imac_zmmul_zaamo_zalrsc_zca
```

### Symbol Call Tree Audit (`--call`)

Audit the call tree, RTEMS SYSINIT handlers, managers pulled in, and section
usage for a root symbol:

```none
$ rtems-audit --call=printk \
    --rtems-tools=/opt/work/rtems/@rtems-ver-major@ \
    --rtems=/opt/work/rtems/@rtems-ver-major@
    --rtems-bsp=riscv/rv64imac \
RTEMS Audit - Symbol Call Tree & Section Usage
==============================================

Audit Reason: --call argument

Calls Traced:
-------------
  printk

Section Usage Summary:
----------------------
  code:           12500 bytes  (74 sections)
  data:            4152 bytes  (3 sections)
  const:         262372 bytes  (6 sections)
  bss:              484 bytes  (5 sections)
  other:              0 bytes  (0 sections)
  ----------------------------------------
  total:         279508 bytes  (code + data + const + bss)

Audit Statistics:
-----------------
  Calls traced:                     1
  Archives referenced:              3
  Object files:                    25
  Functions:                      224
  Data symbols:                    23
  Symbols referenced:             247
  Call edges:                     495
  Sections referenced:             88
  SYSINIT handlers:                 1
  RTEMS managers:                   1
  Unresolved symbols:               2

Unresolved Symbols:
-------------------
  _User_extensions_Initial_count
  _User_extensions_Initial_extensions

RTEMS Managers Added (via SYSINIT):
------------------------------------
  - riscv_console_probe

RTEMS SYSINIT Table:
--------------------
Order        Manager             Handler             Object
------------ ------------------- ------------------- -----------------------------------
0.0x000300fa riscv_console_probe riscv_console_probe librtemsbsp.a:console-config.c.16.o
```
