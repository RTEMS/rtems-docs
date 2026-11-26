% SPDX-License-Identifier: CC-BY-SA-4.0

% Copyright (C) 2026 Chris Johns <chris@contemporary.software>

# Introduction

The Memory Sections interface provides directives to query the address
ranges and sizes of memory sections within the RTEMS base image and if
an address resided in a given type of section.

The directives provided by the Memory Sections interface are:

- {ref}`Interface_rtems_memory_base_section_start` - Gets the base
  image start address of a section.

- {ref}`Interface_rtems_memory_base_section_end` - Gets the base image
  end address of a section.

- {ref}`Interface_rtems_memory_base_section_size` - Gets the base
  image size of a section.

- {ref}`Interface_rtems_memory_base_address_in` - Checks if an address
  is inside the base image section.

- {ref}`Interface_rtems_memory_base_address_in_type` - Checks if an
  address is inside a type of section in the base image.

- {ref}`rtems_memory_address_in_type` - Checks if an address is inside
  a type of section, including registered extra regions.

- {ref}`Interface_rtems_memory_register_in_type_handler` - Registers a
  handler to check extra memory regions.
