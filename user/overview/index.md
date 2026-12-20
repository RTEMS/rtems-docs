% SPDX-License-Identifier: CC-BY-SA-4.0

% Copyright (C) 2016 Chris Johns <chrisj@rtems.org>

# Introduction

(Overview)=

## Overview

You are someone looking for a real-time operating system. This document

- presents the basic features of RTEMS, so that you can decide if it is worth to
  look at,
- gives you a {ref}`quick start <QuickStart>` to install all the tools
  necessary to work with RTEMS, and
- helps you to build an example application on top of RTEMS.

## Features

The Real-Time Executive for Multiprocessor Systems ({ref:term}`RTEMS`) is a
multi-threaded, single address-space, real-time operating system with no
kernel-space/user-space separation. It is capable to operate in an
{ref:term}`SMP` configuration providing a state of the art feature set.

RTEMS is licensed under a
[modified GPL 2.0 or later license with an exception for static linking](https://gitlab.rtems.org/rtems/rtos/rtems/-/blob/main/LICENSE.md)
FOOTNOTE. It exposes no license requirements on application code. The third-party
software used and distributed by RTEMS which may be linked to the application
is licensed under permissive open source licenses. Everything necessary to
build RTEMS applications is available as open source software. This makes you
completely vendor independent.

RTEMS provides the following basic feature set:

- {ref:term}`APIs <API>`

  > - {ref:term}`POSIX` with
  >   [pthreads](http://pubs.opengroup.org/onlinepubs/9699919799/basedefs/pthread.h.html)
  >   (enables a broad range of standard software to run on RTEMS)
  > - [Classic](https://docs.rtems.org/docs/main/c-user.pdf)
  > - {ref:term}`C11` (including
  >   [thread](https://en.cppreference.com/w/c/thread) support)
  > - {ref:term}`C++11` (including
  >   [thread](https://en.cppreference.com/w/cpp/thread) support)
  > - Newlib and {ref:term}`GCC` internal

- Programming languages

  > - C/C++/OpenMP (RTEMS Source Builder, RSB)
  > - Ada (RSB, `--with-ada`)
  > - Erlang
  > - Fortran (RSB, `--with-fortran`)
  > - Python and MicroPython
  > - {ref}`Rust <Rust>`

- Parallel languages

  > - {ref:term}`EMB²`
  > - Google Go FOOTNOTE
  > - {ref:term}`OpenMP` 4.5

- Thread synchronization and communication

  > - Mutexes with and without locking protocols
  > - Counting semaphores
  > - Binary semaphores
  > - Condition variables
  > - Events
  > - Message queues
  > - Barriers
  > - {ref:term}`Futex` (used by {ref:term}`OpenMP` barriers)
  > - Epoch Based Reclamation (libbsd)

- Locking protocols

  > - Transitive Priority Inheritance
  > - {ref:term}`OMIP` (SMP feature)
  > - Priority Ceiling
  > - {ref:term}`MrsP` (SMP feature)

- Scalable timer and timeout support

- Lock-free timestamps (FreeBSD timecounters)

- Responsive interrupt management

- C11/C++11 {ref:term}`TLS` FOOTNOTE

- Link-time configurable schedulers

  > - Fixed-priority
  > - Job-level fixed-priority ({ref:term}`EDF`)
  > - Constant Bandwidth Server (experimental)

- Clustered scheduling (SMP feature)

  > - Flexible link-time configuration
  > - Job-level fixed-priority scheduler ({ref:term}`EDF`) with support for
  >   one-to-one and one-to-all thread to processor affinities (default SMP
  >   scheduler)
  > - Fixed-priority scheduler
  > - Proof-of-concept strong {ref:term}`APA` scheduler

- Focus on link-time application-specific configuration

- Linker-set based initialization (similar to global C++ constructors)

- Operating system uses fine-grained locking (SMP feature)

- Dynamic memory allocators

  > - First-fit (default)
  > - Universal Memory Allocator
  >   ([UMA](https://www.freebsd.org/cgi/man.cgi?query=uma&sektion=9) ,
  >   libbsd)

- File systems

  > - {ref:term}`IMFS`
  > - {ref:term}`FAT`
  > - {ref:term}`RFS`
  > - {ref:term}`NFSv2`
  > - {ref:term}`JFFS2` (NOR flashes)
  > - {ref:term}`YAFFS2` (NAND flashes, GPL or commercial license required)

- Device drivers

  > - Termios (serial interfaces)
  > - I2C (Linux user-space API compatible)
  > - SPI (Linux user-space API compatible)
  > - Network stacks (legacy, libbsd, lwIP)
  > - USB stack (libbsd)
  > - SD/MMC card stack (libbsd)
  > - Framebuffer (Linux user-space API compatible, Qt)
  > - Application runs in kernel-space and can access hardware directly

- libbsd

  > - Port of FreeBSD user-space and kernel-space components to RTEMS
  > - Easy access to FreeBSD software for RTEMS
  > - Support to stay in synchronization with FreeBSD

(ArchitecturesAndBSPs)=

### Architectures and BSPs

The following table summarizes the 13 architectures and their Board Support
Package (BSP) counts in RTEMS 7:

| Architecture                         | BSP Count |
| ------------------------------------ | --------- |
| AArch64 (64-bit ARM) (`aarch64`)     | 17        |
| ARM / Thumb (`arm`)                  | 85        |
| Intel / AMD x86 (32-bit) (`i386`)    | 6         |
| Freescale M68K / Coldfire (`m68k`)   | 6         |
| Microblaze (`microblaze`)            | 3         |
| MIPS (`mips`)                        | 6         |
| Moxie (`moxie`)                      | 1         |
| Altera NIOS II (`nios2`)             | 1         |
| OpenRISC OR1K (`or1k`)               | 1         |
| PowerPC (`powerpc`)                  | 39        |
| RISC-V (`riscv`)                     | 28        |
| SPARC / LEON (`sparc`)               | 9         |
| Intel/AMD x86_64 (64-bit) (`x86_64`) | 2         |

The RTEMS build system accepts an INI options file to configure a BSP
build. You can inherit a BSP under a new name with your custom
settings. For example the AMD/Xilinx Zynq-MP BSP `aarch64/zynqmp_apu`
is generic to the SoC device and you can create a new BSP with the
amount of memory your hardware has. Inherited BSPs are not list in
these tables.

The BSP Architecture Tables show the BSP family a BSP is part of in
brackets. A BSP Family is a directory-level grouping of shared source
code for closely related target hardware, while a BSP Variant (or Base
BSP) is a specific, build-able target configuration within that
family.

(arch-aarch64)=

#### AArch64 (64-bit ARM) (`aarch64`)

- `a53_ilp32_qemu` (a53)
- `a53_lp64_qemu` (a53)
- `a72_ilp32_qemu` (a72)
- `a72_lp64_qemu` (a72)
- `frdm_imx93` (frdm-imx93)
- `raspberrypi4b` (raspberrypi)
- `raspberrypi5` (raspberrypi5)
- `rk3399_rockpro64` (rk3399)
- `xen` (xen)
- `versal_aiedge` (xilinx-versal)
- `versal_qemu` (xilinx-versal)
- `versal_vck190` (xilinx-versal)
- `zynqmp_apu` (xilinx-zynqmp)
- `zynqmp_apu_ilp32` (xilinx-zynqmp)
- `zynqmp_cfc400x` (xilinx-zynqmp)
- `zynqmp_qemu` (xilinx-zynqmp)
- `zynqmp_qemu_ilp32` (xilinx-zynqmp)

(arch-arm)=

#### ARM / Thumb (`arm`)

- `altcycv_devkit` (altera-cyclone-v)
- `atsamv` (atsam)
- `beagleboardorig` (beagle)
- `beagleboardxm` (beagle)
- `beagleboneblack` (beagle)
- `beaglebonewhite` (beagle)
- `csb336` (csb336)
- `csb337` (csb337)
- `csb637` (csb337)
- `kit637_v6` (csb337)
- `edb7312` (edb7312)
- `efm32gg11` (efm32gg11)
- `fvp_cortex_r52` (fvp)
- `gumstix` (gumstix)
- `imx7` (imx)
- `imxrt1052` (imxrt)
- `imxrt1166-cm7-saltshaker` (imxrt)
- `lm3s3749` (lm3s69xx)
- `lm3s6965` (lm3s69xx)
- `lm3s6965_qemu` (lm3s69xx)
- `lm4f120` (lm3s69xx)
- `lpc1768_mbed` (lpc176x)
- `lpc1768_mbed_ahb_ram` (lpc176x)
- `lpc1768_mbed_ahb_ram_eth` (lpc176x)
- `lpc17xx_ea_ram` (lpc24xx)
- `lpc17xx_ea_rom_int` (lpc24xx)
- `lpc17xx_plx800_ram` (lpc24xx)
- `lpc17xx_plx800_rom_int` (lpc24xx)
- `lpc2362` (lpc24xx)
- `lpc23xx_tli800` (lpc24xx)
- `lpc24xx_ea` (lpc24xx)
- `lpc24xx_ncs_ram` (lpc24xx)
- `lpc24xx_ncs_rom_ext` (lpc24xx)
- `lpc24xx_ncs_rom_int` (lpc24xx)
- `lpc24xx_plx800_ram` (lpc24xx)
- `lpc24xx_plx800_rom_int` (lpc24xx)
- `lpc40xx_ea_ram` (lpc24xx)
- `lpc40xx_ea_rom_int` (lpc24xx)
- `lpc32xx_mzx` (lpc32xx)
- `lpc32xx_mzx_stage_1` (lpc32xx)
- `lpc32xx_mzx_stage_2` (lpc32xx)
- `lpc32xx_phycore` (lpc32xx)
- `raspberrypi` (raspberrypi)
- `raspberrypi2` (raspberrypi)
- `realview_pbx_a9_qemu` (realview-pbx-a9)
- `rtl22xx` (rtl22xx)
- `rtl22xx_t` (rtl22xx)
- `smdk2410` (smdk2410)
- `stm32f105rc` (stm32f4)
- `stm32f4` (stm32f4)
- `stm32f446ze` (stm32f4)
- `nucleo-h743zi` (stm32h7)
- `nucleo-h753zi` (stm32h7)
- `nucleo-h755zi` (stm32h7)
- `stm32h7` (stm32h7)
- `stm32h747i-disco` (stm32h7)
- `stm32h747i-disco-m4` (stm32h7)
- `stm32h750b-dk` (stm32h7)
- `stm32h757i-eval` (stm32h7)
- `stm32h757i-eval-m4` (stm32h7)
- `stm32h7b3i-dk` (stm32h7)
- `stm32u5-grisp-nano` (stm32u5)
- `tms570lc4357_hdk` (tms570)
- `tms570lc4357_hdk_intram` (tms570)
- `tms570lc4357_hdk_sdram` (tms570)
- `tms570ls3137_hdk` (tms570)
- `tms570ls3137_hdk_intram` (tms570)
- `tms570ls3137_hdk_sdram` (tms570)
- `xen_virtual` (xen)
- `versal_rpu_lock_step` (xilinx-versal-rpu)
- `versal_rpu_split_0` (xilinx-versal-rpu)
- `versal_rpu_split_1` (xilinx-versal-rpu)
- `xilinx_zynq_a9_qemu` (xilinx-zynq)
- `xilinx_zynq_microzed` (xilinx-zynq)
- `xilinx_zynq_picozed` (xilinx-zynq)
- `xilinx_zynq_pynq` (xilinx-zynq)
- `xilinx_zynq_zc702` (xilinx-zynq)
- `xilinx_zynq_zc706` (xilinx-zynq)
- `xilinx_zynq_zedboard` (xilinx-zynq)
- `xilinx_zynq_zybo` (xilinx-zynq)
- `xilinx_zynq_zybo_z7` (xilinx-zynq)
- `xilinx_zynqmp_ultra96` (xilinx-zynqmp)
- `zynqmp_rpu_lock_step` (xilinx-zynqmp-rpu)
- `zynqmp_rpu_split_0` (xilinx-zynqmp-rpu)
- `zynqmp_rpu_split_1` (xilinx-zynqmp-rpu)

(arch-i386)=

#### Intel / AMD x86 (32-bit) (`i386`)

- `pc386` (pc386)
- `pc486` (pc386)
- `pc586` (pc386)
- `pc586-sse` (pc386)
- `pc686` (pc386)
- `pcp4` (pc386)

(arch-m68k)=

#### Freescale M68K / Coldfire (`m68k`)

- `av5282` (av5282)
- `COBRA5475` (genmcf548x)
- `m5484FireEngine` (genmcf548x)
- `mcf5235` (mcf5235)
- `mcf5329` (mcf5329)
- `uC5282` (uC5282)

(arch-microblaze)=

#### Microblaze (`microblaze`)

- `kcu105` (microblaze_fpga)
- `kcu105_qemu` (microblaze_fpga)
- `petalogix_s3adsp1800` (microblaze_fpga)

(arch-mips)=

#### MIPS (`mips`)

- `csb350` (csb350)
- `hurricane` (hurricane)
- `jmr3904` (jmr3904)
- `malta` (malta)
- `rbtx4925` (rbtx4925)
- `rbtx4938` (rbtx4938)

(arch-moxie)=

#### Moxie (`moxie`)

- `moxiesim` (moxiesim)

(arch-nios2)=

#### Altera NIOS II (`nios2`)

- `nios2_iss` (nios2_iss)

(arch-or1k)=

#### OpenRISC OR1K (`or1k`)

- `generic_or1k` (generic_or1k)

(arch-powerpc)=

#### PowerPC (`powerpc`)

- `beatnik` (beatnik)
- `icecube` (gen5200)
- `pm520_cr825` (gen5200)
- `pm520_ze30` (gen5200)
- `br_uid` (gen83xx)
- `hsc_cm01` (gen83xx)
- `mpc8309som` (gen83xx)
- `mpc8313erdb` (gen83xx)
- `mpc8349eamds` (gen83xx)
- `mcp750` (motorola_powerpc)
- `mtx603e` (motorola_powerpc)
- `mvme2307` (motorola_powerpc)
- `qemuprep` (motorola_powerpc)
- `qemuprep-altivec` (motorola_powerpc)
- `gwlcfm` (mpc55xxevb)
- `mpc5566evb` (mpc55xxevb)
- `mpc5643l_evb` (mpc55xxevb)
- `mpc5668g` (mpc55xxevb)
- `mpc5674fevb` (mpc55xxevb)
- `phycore_mpc5554` (mpc55xxevb)
- `mpc8260ads` (mpc8260ads)
- `mvme2100` (mvme2100)
- `mvme2600` (mvme2700)
- `mvme2700` (mvme2700)
- `mvme3100` (mvme3100)
- `mvme5100` (mvme5100)
- `psim` (psim)
- `qemuppc` (qemuppc)
- `qoriq_core_0` (qoriq)
- `qoriq_core_1` (qoriq)
- `qoriq_e500` (qoriq)
- `qoriq_e6500_32` (qoriq)
- `qoriq_e6500_64` (qoriq)
- `t32mppc` (t32mppc)
- `pghplus` (tqm8xx)
- `tqm8xx_stk8xx` (tqm8xx)
- `virtex` (virtex)
- `virtex4` (virtex4)
- `virtex5` (virtex5)

(arch-riscv)=

#### RISC-V (`riscv`)

- `esp32c3db` (esp32)
- `griscv` (griscv)
- `grv32i` (griscv)
- `grv32im` (griscv)
- `grv32imac` (griscv)
- `grv32imafdc` (griscv)
- `niosvc10lp` (niosv)
- `gr765` (noel)
- `gr801` (noel)
- `noelgp32` (noel)
- `noelgp64` (noel)
- `noelmcl32` (noel)
- `noelmcl64` (noel)
- `beaglevfire` (riscv)
- `frdme310arty` (riscv)
- `kendrytek210` (riscv)
- `mpfs64imafdc` (riscv)
- `rv32i` (riscv)
- `rv32iac` (riscv)
- `rv32im` (riscv)
- `rv32imac` (riscv)
- `rv32imafc` (riscv)
- `rv32imafd` (riscv)
- `rv32imafdc` (riscv)
- `rv64imac` (riscv)
- `rv64imafd` (riscv)
- `rv64imafdc` (riscv)
- `rv64imafdc_smrnmi` (riscv)

(arch-sparc)=

#### SPARC / LEON (`sparc`)

- `erc32` (erc32)
- `at697f` (leon2)
- `leon2` (leon2)
- `gr712rc` (leon3)
- `gr740` (leon3)
- `gr765` (leon3)
- `leon3` (leon3)
- `ut699` (leon3)
- `ut700` (leon3)

(arch-x86_64)=

#### Intel / AMD x86_64 (64-bit) (`x86_64`)

- `amd64` (amd64)
- `amd64efi` (amd64)

(ArchitectureHistory)=

### Architecture History

The following table tracks architecture support across RTEMS releases from
RTEMS 7 back to RTEMS 4.6:

| Architecture                       | RTEMS Name   | 7 Dev | 6 Dev | 5       | 4.11    | 4.10    | 4.9 | 4.8 | 4.7 | 4.6 |
| ---------------------------------- | ------------ | ----- | ----- | ------- | ------- | ------- | --- | --- | --- | --- |
| Altera NIOS II                     | `nios2`      | Yes   | Yes   | Yes     | Yes     | No      | No  | No  | No  | No  |
| ADI Blackfin                       | `bfin`       | No    | Yes   | Yes     | Yes     | Yes     | Yes | Yes | No  | No  |
| AArch64 (64-bit ARM)               | `aarch64`    | Yes   | Yes   | No      | No      | No      | No  | No  | No  | No  |
| ARM with many CPU models           | `arm`        | Yes   | Yes   | Yes     | Yes     | Yes     | Yes | Yes | Yes | Yes |
| ARM/Thumb                          | `arm`        | Yes   | Yes   | Yes     | Yes     | Yes     | Yes | No  | No  | No  |
| AMD A29K                           | `a29k`       | No    | No    | No      | No      | No      | No  | No  | No  | Yes |
| Ephipany                           | `epiphany`   | No    | No    | Yes     | Yes     | No      | No  | No  | No  | No  |
| HP PA-RISC                         | `hppa`       | No    | No    | No      | No      | No      | No  | No  | No  | Yes |
| Intel/AMD x86 (32-bit)             | `i386`       | Yes   | Yes   | Yes     | Yes     | Yes     | Yes | Yes | Yes | Yes |
| Intel/AMD x86_64 (64-bit)          | `x86_64`     | Yes   | Yes   | Yes     | No      | No      | No  | No  | No  | No  |
| Intel i960                         | `i960`       | No    | No    | No      | No      | No      | No  | No  | No  | Yes |
| Lattice Semiconductor Micro32      | `lm32`       | No    | Yes   | Yes     | Yes     | Yes     | No  | No  | No  | No  |
| Microblaze                         | `microblaze` | Yes   | Yes   | Partial | Partial | No      | No  | No  | No  | No  |
| MIPS including multiple ISA levels | `mips`       | Yes   | Yes   | Yes     | Yes     | Yes     | Yes | Yes | Yes | Yes |
| Freescale MC680xx and MC683xx      | `m68k`       | Yes   | Yes   | Yes     | Yes     | Yes     | Yes | Yes | Yes | Yes |
| Freescale Coldfire                 | `m68k`       | Yes   | Yes   | Yes     | Yes     | Yes     | Yes | Yes | Yes | Yes |
| Moxie                              | `moxie`      | Yes   | Yes   | Yes     | Yes     | No      | No  | No  | No  | No  |
| OpenCores OR32                     | `or32`       | No    | No    | No      | No      | No      | No  | No  | No  | Yes |
| OpenRISC OR1K                      | `or1k`       | Yes   | Yes   | Yes     | Yes     | No      | No  | No  | No  | No  |
| PowerPC                            | `powerpc`    | Yes   | Yes   | Yes     | Yes     | Yes     | Yes | Yes | Yes | Yes |
| Renesas H8/300                     | `h8300`      | No    | No    | No      | Yes     | Yes     | Yes | Yes | Yes | Yes |
| Renesas M32C                       | `m32c`       | No    | No    | No      | Partial | Partial | No  | No  | No  | No  |
| Renesas M32R                       | `m32r`       | No    | No    | No      | Partial | Partial | No  | No  | No  | No  |
| Renesas SuperH (SH1 through SH4)   | `sh`         | No    | Yes   | Yes     | Yes     | Yes     | Yes | Yes | Yes | Yes |
| SPARC including ERC32 and LEON     | `sparc`      | Yes   | Yes   | Yes     | Yes     | Yes     | Yes | Yes | Yes | Yes |
| RISC-V                             | `riscv`      | Yes   | Yes   | Yes     | No      | No      | No  | No  | No  | No  |
| SPARC64                            | `sparc64`    | No    | Yes   | Yes     | Yes     | No      | No  | No  | No  | No  |
| TI C3x/C4x                         | `c4x`        | No    | No    | No      | No      | No      | No  | No  | No  | Yes |
| NEC V850                           | `v850`       | No    | Yes   | Yes     | Yes     | No      | No  | No  | No  | No  |

(ecosystem)=

## Ecosystem

```{index} Ecosystem
```

The RTEMS Ecosystem is the collection of tools, packages, code, documentation
and online content provided by the RTEMS Project. The ecosystem provides a way
to develop, maintain, and use RTEMS. It's parts interact with the user, the
host environment, and each other to make RTEMS accessible, useable and
predicable.

The ecosystem is for users, developers and maintainers and it is an ongoing
effort that needs your help and support. The RTEMS project is always improving
the way it delivers the kernel to you and your feedback is important so please
join the mailing lists and contribute back comments, success stories, bugs and
patches.

What the RTEMS project describes here to develop, maintain and use RTEMS does
not dictate what you need to use in your project. You can and should select the
work-flow that best suites the demands of your project and what you are
delivering.

### Rationale

RTEMS is complex and the focus of the RTEMS Ecosystem is to simplify the
complexity for users by providing a stable documented way to build, configure
and run RTEMS. RTEMS is more than a kernel running real-time applications on
target hardware, it is part of a project's and therefore team's workflow and
every project and team is different.

RTEMS's ecosystem does not mandate a way to work. It is a series of parts,
components, and items that are used to create a suitable development
environment to work with. The processes explained in this manual are the same
things an RTEMS maintainer does to maintain the kernel or an experienced user
does to build their production system. It is important to keep this in mind
when working through this manual. We encourage users to explore what can be
done and to discover ways to make it fit their needs. The ecosystem provided by
the RTEMS Project will not install in a single click of a mouse because we want
users to learn the parts they will come to depend on as their project's
development matures.

The RTEMS Ecosystem provides a standard interface that is the same on all
supported host systems. Standardizing how a user interacts with RTEMS is
important and making that experience portable is also important. As a result
the ecosystem is documented at the command line level and we leave GUI and IDE
integration for users and integrators.

Standardizing the parts and how to use them lets users create processes and
procedures that are stable over releases. The RTEMS Ecosystem generates data
that can be used to audit the build process so their configuration can be
documented.

The ecosystem is based around the source code used in the various parts,
components and items of the RTEMS development environment. A user can create
an archive of the complete build process including all the source code for long
term storage. This is important for projects with a long life cycle.

### Open Source

RTEMS is an open source operating system and an open source project and this
extends to the ecosystem. We encourage users to integrate the processes to
build tools, the kernel and any third-party libraries into their project's
configuration management processes.

All the parts that make up the ecosystem are open source. The ecosystem uses a
package's source code to create an executable on a host so when an example
RTEMS executable is created and run for the first time the user will have built
every tool as well as the executable from source. The RTEMS Project believes
the freedom this gives a user is as important as the freedom of having access
to the source code for a package.

### Deployment

The RTEMS Project provides the ecosystem as source code that users can download
to create personalised development environments. The RTEMS Project does not
provide packaging and deployment for a specific host environment, target
architecture or BSP. The RTEMS Project encourages users and organizations to
fill this role for the community. The {ref}`RTEMS Source Builder <RSB>`
provides some aid to {ref}`build and deploy tool binaries <RSBDeployment>`.

```{include} ../../common/content/real-time-application-systems.md
```

```{include} ../../common/content/real-time-executive.rst
```

FOOTNOTE The goal is to use the
: [BSD 2-Clause license](https://gitlab.rtems.org/rtems/rtos/rtems/-/blob/main/LICENSE.md) for new code
  or code those copyright holder agreed to a license change, see [#3053](https://gitlab.rtems.org/rtems/rtos/rtems/-/issues/3053) for the details.

FOOTNOTE See [#2832](https://gitlab.rtems.org/rtems/rtos/rtems/-/issues/2832).

FOOTNOTE Thread-local storage requires some support by the tool chain and the
: RTEMS architecture support, e.g. context-switch code. It is supported
  at least on ARM, AArch64, PowerPC, RISC-V, SPARC, MicroBlaze, Nios II,
  and m68k. Check the [RTEMS CPU Architecture Supplement](https://docs.rtems.org/docs/main/cpu-supplement.pdf) if it is
  supported.
