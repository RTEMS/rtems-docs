% SPDX-License-Identifier: CC-BY-SA-4.0

% Copyright (C) 2026 Chris Johns <chris@contemporary.software>

# Directives

This section details the directives of the Memory Section API. A
subsection is dedicated to each of the directives and lists the
calling sequence, parameters, description, return values, and notes of
the directive.

```{raw} latex
\clearpage
```

```{index} rtems_memory_base_section_start()
```

(Interface_rtems_memory_base_section_start)=

## rtems_memory_base_section_start()

Gets the base image start address for a given section.

**Calling Sequence:**

```c
uintptr_t rtems_memory_base_section_start( rtems_memory_section section );
```

**Parameters:**

- `section`: The memory section to query.

**Description:**

This directive returns the start address of the specified `section` in
the statically linked RTEMS base image.

**Return Values:**

Returns the base image start address for the specified section.

---

```{raw} latex
\clearpage
```

```{index} rtems_memory_base_section_end()
```

(Interface_rtems_memory_base_section_end)=

## rtems_memory_base_section_end()

Gets the base image end address for a given section.

**Calling Sequence:**

```c
uintptr_t rtems_memory_base_section_end( rtems_memory_section section );
```

**Parameters:**

- `section`: The memory section to query.

**Description:**

This directive returns the end address of the specified `section` in
the statically linked RTEMS base image. The end address is the next
aligned address past the memory included in the section the interval
`[start, end)`.

**Return Values:**

Returns the base image end address for the specified section.

---

```{raw} latex
\clearpage
```

```{index} rtems_memory_base_section_size()
```

(Interface_rtems_memory_base_section_size)=

## rtems_memory_base_section_size()

Gets the base image section size.

**Calling Sequence:**

```c
size_t rtems_memory_base_section_size( rtems_memory_section section );
```

**Parameters:**

- `section`: The memory section to query.

**Description:**

This directive calculates and returns the size in bytes of the
specified `section` in the statically linked RTEMS base image.

**Return Values:**

Returns the base image section size in bytes.

**Notes:**

The section size must be less than the maximum value that `uintptr_t`
can hold.

---

```{raw} latex
\clearpage
```

```{index} rtems_memory_base_address_in()
```

(Interface_rtems_memory_base_address_in)=

## rtems_memory_base_address_in()

Checks if an address is inside a section of the base image.

**Calling Sequence:**

```c
bool rtems_memory_base_address_in( rtems_memory_section section,
                                   uintptr_t addr );
```

**Parameters:**

- `section`: The memory section to check.
- `addr`: The address to test against the section range.

**Description:**

This directive checks whether the address specified by `addr` lies
within the `start` and `end` range of the specified `section` in the
statically linked RTEMS base image. It does not invoke a registered
extra-region handler if present.

**Return Values:**

- `true`: The address is inside the base image section.
- `false`: The address is not inside the base image section.

---

```{raw} latex
\clearpage
```

```{index} rtems_memory_base_address_in_type()
```

(Interface_rtems_memory_base_address_in_type)=

## rtems_memory_base_address_in_type()

Checks if an address is inside a type of section in the base image.

**Calling Sequence:**

```c
bool rtems_memory_base_address_in_type( rtems_memory_section_type section_type,
                                        uintptr_t addr );
```

**Parameters:**

- `section_type`: The type of section to check.
- `addr`: The address to test against the matching type of sections.

**Return Values:**

- `true`: The address is inside the base image type of section.
- `false`: The address is not inside the base image type of section.

**Description:**

This directive checks whether the address specified by `addr` lies
within the `start` and `end` range of any section that matches the
type provided in the statically linked RTEMS base image. It does not
invoke a registered extra-region handler if present. A BSP may have
multiple sections of the type provided and all may be checked.

**Return Values:**

- `true`: The address is inside the section type in the base image.
- `false`: The address is not inside the base image for the section
  type.

---

```{raw} latex
\clearpage
```

```{index} rtems_memory_address_in_type()
```

(Interface_rtems_memory_address_in_type)=

## rtems_memory_address_in_type()

Checks if an address is inside a type of section.

**Calling Sequence:**

```c
bool rtems_memory_address_in_type( rtems_memory_section_type section_type,
                                   uintptr_t addr );
```

**Parameters:**

- `section`: The memory section to check.
- `addr`: The address to test against the section range.

**Description:**

This directive checks whether the address specified by `addr` is
inside the specified type of section. It first checks the statically
linked base image. If the address is not found in any of the base
image sections of the provided type, a registered handler is called to
check extra regions of memory.

**Return Values:**

- `true`: The address is inside the type section (either in the base
  image or in a registered extra region).
- `false`: The address is not inside a section of type provided.

---

```{raw} latex
\clearpage
```

```{index} rtems_memory_register_in_type_handler()
```

(Interface_rtems_memory_register_in_type_handler)=

## rtems_memory_register_in_type_handler()

Registers an in-section check handler. The registered handler is
provided to support code dynamically loaded by `libdl`.

**Calling Sequence:**

```c
rtems_memory_address_in_section_type rtems_memory_register_in_type_handler(
                 rtems_memory_address_in_section_type handler );
```

**Parameters:**

- `handler`: The function pointer to the handler invoked to check
  extra memory regions. The handler must match the
  `rtems_memory_address_in_section_type` signature:

  ```c
  typedef bool (*rtems_memory_address_in_section_type)(
                       rtems_memory_section_type, uintptr_t);
  ```

**Description:**

This directive registers a callback handler that is called to check
extra regions of memory when an address does not fall within the
statically linked base image.
