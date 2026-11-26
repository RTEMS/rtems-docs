% SPDX-License-Identifier: CC-BY-SA-4.0

% Copyright (C) 2026 Chris Johns <chris@contemporary.software>

# Operations

## Querying Base Image Sections

Applications can query the start address, end address and byte size of
base image sections using `rtems_memory_base_section_start()`,
`rtems_memory_base_section_end()` and
`rtems_memory_base_section_size()` calls.

These values are supplied by the Board Support Package (BSP) through
`BSP_memory_section_start()`, `BSP_memory_section__end()` and
`BSP_memory_address_in()` calls.

## Address Checks

Applications can check if an address resides in a type of section in
the statically linked base image using the call
`rtems_memory_base_address_in_type()`. The check is performed by the
BSP through the `BSP_memory_address_in_type()` call.

If an application dynamically loads code, a handler is installed to
check the memory regions of the requested type outside the base
image's address space. Calling `rtems_memory_address_in_type()` first
checks whether the address lies within the base image and otherwise
invokes a handler for extra regions if one is registered.

### Architecture Support

All applications will link with this API including architectures that
do not provide any support. If an architecture does not provide support
any call to a Memory Section API directive will result in an internal
error.
