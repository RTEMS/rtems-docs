% SPDX-License-Identifier: CC-BY-SA-4.0

% Copyright (C) 2026 Chris Johns <chris@contemporary.software>

# Background

## Base Image

The **base image** is the statically linked RTEMS executable to which
the boot loader passes control. This term is used to distinguish the
static executable from any runtime or dynamically loaded code.

The functions that provide information about the base image all start
with `rtems_memory_base_*`. Functions without `base` in the function
name provide information about all memory sections at the call
time. For example, if an application has loaded code with `libdl` and
`libdl` has registered an *"in type"* handler,
`rtems_memory_base_address_in` will still return the same result while
`rtems_memory_address_in` will search the dynamically loaded code.

## Section and Section Types

The API distinguishes between **Sections** and **Section
Types**. Sections are more or less the named linker sections. Section
Types are used to describe what type or kind of data is in the
section.

### Sections

The Memory Sections API defines a set of sections in the
`rtems_memory_section` enumeration. The enumeration provides a standard
way to query the following sections in an executable image:

- `rtems_memory_start`: Start sections hold specalised code needed to
  start a BSP.

- `rtems_memory_text`: Executable code (`.text`).

- `rtems_memory_data`: Read/write variables (`.data`).

- `rtems_memory_rodata`: Read-only data or constants (`.rodata`).

- `rtems_memory_bss`: Uninitialized variables (`.bss`).

A BSP may use other names internally that map to one of these
enumerations.

### Section Types

The Memory Sections API defines sections types as the
`rtems_memory_section_type` enumeration and they identify the type of
sections an RTEMS executable image can have. They are:

- `rtems_memory_code_type`: Executable code.

- `rtems_memory_data_type`: Read/write variables.

- `rtems_memory_const_type`: Constants or read-only data.

- `rtems_memory_bss_type`: Uninitialized variables.

A BSP can have more than one section of a section type and these
sections may not be continous in the address space. The API provides
calls to check if an address is in a type of section and the BSP
checks all sections of that type.

## Address Ranges

Each section is defined by an address range using the `start` and
`end` addresses. Formally a range can be expressed as `[start, end)`
or `[start, end[` or as C code `start <= address < end`. The `end`
address is the next aligned address past the memory included in the
range. The size of a section is computed using `end - start`, which
must be less than the maximum value that `uintptr_t` can hold.

:::{note}

1. The end address being past the end of a section means a section
   cannot sit at the upper end of the address space and it cannot
   occupy the entire address space.

2. The start and end address of a section can overlap with another
   section if it is empty. A section is empty if the size is `0`.

:::
