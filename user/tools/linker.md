% SPDX-License-Identifier: CC-BY-SA-4.0

% Copyright (C) 2011-2013,2026 Chris Johns <chrisj@rtems.org>

(rtems-linker-command)=

# RTEMS Linker

```{index} Tools, rtems-ld
```

The RTEMS Linker is a suite of tools that create and manage RTEMS
applications that can be dynamically load by the RTEMS Target Link
Editor on target hardware at runtime. The application uses the
standard `dlopen` and `dlclose` calls to load and manage modules,
object files, or archives on the target at runtime. The RTEMS Linker
forms a part of this process by helping manage the object files,
libraries, and applications on a host machine. This host processing
simplifies the demands on the target and avoids wasteful excess of
files and data that may not be used at runtime.

The tools provided are:

- `rtems-ld` (RTEMS Linker)
- `rtems-rap` (RTEMS Application Utility)

## RTEMS Applications

The RTEMS Linker and RTEMS Target Link Editor provide RTEMS with the
ability to load and link application at runtime. RTEMS is a single
address space real-time operating system designed for embedded systems
that are statically linked; therefore dynamically loading applications
at runtime requires some extra understanding when applied to
RTEMS.

Applications that uses dynamic loading allows:

- A team can create a single base kernel image that is used by all
  team developers. This kernel could be embedded on the target
  hardware and applications loaded over a network. The kernel binary
  used during development can be shipped without being changed.

- Applications can be layered as modules that are loaded at runtime to
  create a specific target environment for a specific system. This
  approach allows development of modules that become verified
  components. An example is the NASA Core Flight Executive.

- Runtime configuration and loading of features or drivers based on
  configuration data or detected hardware. This is important if your
  target hardware has an external bus such as PCI. You can add a new
  driver to a system without needing to rebuild the kernel and
  application, lowering the verification and validation costs.

RTEMS is a single address space operating system; therefore, any code
loaded is loaded into that address space. This means applications are
not operating in a separate protected address space. You need to
control and manage what you load on your system. This is no different
from how single image RTEMS systems are currently created and
managed. Dynamically loading applications only change the way you
package and maintain your applications and do not provide any improved
security or protection.

RTEMS base images are statically linked to a fixed address and do not
support shared object (`ET_DYN` / .so) ELF files. Shared object ELF
files are used as shared libraries on Unix-like systems and are
designed for virtual-memory operating systems with protected process
address spaces. They rely on Position Independent Code (PIC),
Procedure Linkage Tables (PLT), and Global Offset Tables (GOT) to
enable both runtime dynamic linking and sharing a single copy of
read-only code pages across separate process address spaces. Using
virtual memory and a memory management unit (MMU), a
protected-address-space operating system can efficiently share code
between processes with minimal performance overhead. RTEMS has no such
need because it operates in a single address space where all code is
already shared; therefore, shared object ELF files only add complexity
and runtime overhead. Instead, RTEMS uses a target-based runtime link
editor that relocates and resolves static relocatable (`ET_REL`) code
at load time, requiring RTEMS loadable files to retain their symbol
tables and relocation records.

The RTEMS Target Link Editor supports the following file formats:

1. Relocatable ELF (ELF)
2. RTEMS Application (RAP)
3. Archive (AR) Libraries with GNU extensions

### Relocatable ELF Files

The RTEMS Target Link Editor can load standard relocatable ELF format files.
They can be stripped or unstripped. This ELF file is the standard output from
the compiler and is contained in the standard libraries.

### RTEMS Application (RAP) Files

The RTEMS Target Link Editor can load RAP format files. This format is RTEMS
specific and is designed to minimize the overhead and resources needed to load
the file on the target. A RAP file is compressed using LZ77 compression and
contains only the following sections:

- `.text` - The executable code section.
- `.const` - The constants and strings section.
- `.ctor` - The constructor table section.
- `.dtor` - The destructor table section.
- `.data` - The initialized data section.

The `.bss` uninitialized data section is only a size. A RAP file also contains
a symbol string table and symbol table that are directly loadable into the
target memory. Finally, the RAP contains the relocation records. The format is
structured so it can be read and processed as a stream without the need to seek
on the file.

`rtems-ld` can output RAP format files suitable for loading. It will take the
object files from the command line and the referenced files from the libraries
and merge all the sections, symbols, and relocation records to create the RAP
format file.

RAP format files are the most efficient way to load applications or modules
because all object files are merged into a single image. Each file loaded on
the target has overhead; therefore, lowering the number of files loaded lowers
the overhead.

### Archive (AR) Library Files

The RTEMS Target Link Editor can load from archive or library type files. The
file name syntax lets a user reference a file in an archive. The format is:

```none
libme.a:foo.o@12345
```

where `libme.a` is the archive file name, `foo.o` is the file in the
archive, and `@12345` is an optional offset in the archive where the
object file starts. The optional offset helps speed up loading by
avoiding the file name table search.  If the archive is stable and
known, the offset will be fixed. If the file is not located at the
offset, the file name table is searched.

Only ELF files can be loaded from archives.

### Dynamically Loaded Applications

Applications are created the same way you create standard host-type
programs. You compile the source files and link them using
`rtems-ld`:

```shell
$ rtems-ld --base my-rtems foo.o bar.o -o my-app.rap -L /lib/path -lstuff
```

The command line of `rtems-ld` is similar to a standard linker with
some extra features specific to RTEMS. You provide a list of object
files, libraries, and library paths, plus you need to provide the
RTEMS kernel image you will use to load the application. The RTEMS
kernel image provides the symbols in the kernel to the linker. Errors
will be generated if symbols are not located.

The linker can output an archive of ELF files, a RAP file, or a text
script of files that need to be loaded.

The script lets you load and link the application at runtime on the
target. You need to copy the referenced libraries to the target.

If you break your application into separate modules and each module
references a symbol in a library that is not in the base image, the
linker will include the object file containing the symbol into each
application module. This is only of concern for the RAP format because
it merges the object files together.  With the archive and scripts,
the loader will not load object files with duplicate symbols.

### Linking

`rtems-ld` places the command line object files in the output image
along with any referenced object files found in libraries. If a symbol
is located in the kernel base image, it is not searched for in the
libraries.

The architecture is automatically detected by inspecting the first
object file passed on the command line. All subsequent object files
loaded must match the architecture or an error is raised. The linker
supports all architectures in a single binary; it is not like the GNU
tools which are specific to an architecture.

The linker needs to be able to locate the C compiler for the
architecture being linked. The compiler can be in the path or a
command line option can explicitly set the compiler. The compiler is
used to locate the standard libraries such as the C library.

## RTEMS Linker Command

```none
rtems-ld [options] objects
```

### Options

`-h`, `--help`
: Print the command line help then exit.

`-V`, `--version`
: Print the linker's version then exit.

`-v`, `--verbose`
: Control the trace output level. The RTEMS linker is always built with trace
  logic. The more times this appears on the command, the more detailed the
  output becomes. The amount of output can be large at higher levels.

`-w`, `--warn`
: Print warnings.

`-M`, `--map`
: Generate map output to `stdout`.

`-o`, `--output`
: Set the output file name.

`-O`, `--out-format`
: Set the output format. The valid formats are:

  | Format | Description |
  | --- | --- |
  | `rap` | RTEMS application (LZ77, single image) |
  | `elf` | ELF application (script, ELF files) |
  | `script` | Script format (list of object files) |
  | `archive` | Archive format (collection of ELF files) |

`-L`, `--lib-path`
: Add a library path. More than one path can be added with multiple
  library path options.

`-l`, `--lib`
: Add a library. More than one library can be added with multiple
  library options.

`-n`, `--no-stdlibs`
: Do not search the standard libraries. The linker uses the
  architecture C compiler to locate the installed standard libraries
  and these are automatically searched. If this option is used, the C
  compiler is not called and the libraries are not added to the search
  list.

`-e`, `--entry`
: Set the entry point. This is used with the RAP format and defaults
  to `rtems`. The entry point is called when a RAP file is loaded by
  the target RAP loader.

`-d`, `--define`
: Add a symbol to the symbol table. More than one symbol can be added
  with multiple define options.

`-u`, `--undefined`
: Add an undefined symbol to the undefined symbol list. More than one
  undefined symbol can be added with multiple undefined options. This
  option will pull specific code into the output image.

`-b`, `--base`
: Set the RTEMS kernel image. This is the ELF file of the RTEMS kernel
  that will load the output from the linker. The RTEMS kernel is the
  *base* module or image. The linker does not pull the symbol from a
  library if the symbol is found in the base module. The kernel will
  load the target symbol table with these symbols so they can be
  resolved at runtime.

`-C`, `--cc`
: Set the architecture's C compiler. This is used to find the standard
  libraries.

`-E`, `--exec-prefix`
: Set the tool prefix. The tool prefix is the architecture and this is
  normally automatically set by inspecting the first object file
  loaded. This option allows the automatic detection to be overridden.

`-a`, `--march`
: Set the machine architecture.

`-c`, `--mcpu`
: Set the machine architecture's CPU.

### RTEMS Application Utility (`rtems-rap`)

The RAP utility lets you inspect and manage RTEMS Application (RAP) format
files.
