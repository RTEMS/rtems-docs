% SPDX-License-Identifier: CC-BY-SA-4.0

% Copyright (C) 2026 Abdullah Wasiq

(DebuggingWithScrutiny)=

# Debugging with Scrutiny

```{index} Debugging with Scrutiny
```

Scrutiny is an open-source debugger which provides an instrumentation-based
non intrusive debugging experience. This guide goes over how to build and run
Scrutiny for debugging your application. We will use the STM32F4 BSP in this
example.

It is recommended you use real hardware instead of QEMU or any other simulator,
as it will take you extra effort to connect to Scrutiny.

## Installing Scrutiny

Scrutiny has three components:

1. The Scrutiny embedded library which links to your application code
1. The Scrutiny GUI which displays the instrumentation information
1. The Scrutiny server which bridges the connection between the library and GUI

The Scrutiny embedded library already has a native RTEMS build recipe, you will
not need to cross-compile it. You can install it for your BSP with the following:

```shell
cd $HOME/quick-start/src/rsb/rtems
$ ../source-builder/sb-set-builder --prefix=$HOME/quick-start/rtems/@rtems-ver-major@ \
    --with-rtems-bsp=arm/stm32f4 devel/rtems-scrutiny
```

As for the Scrutiny GUI and Scrutiny server, you can install them via pip or
grab compiled binaries [upstream](https://scrutinydebugger.com/download.html) from the Scrutiny documentation. To install
via pip, run:

```shell
pip install scrutinydebugger
```

## Building an application with Scrutiny

You can find an example application initializing Scrutiny in `rtems-examples`
using USART under the folder `scrutiny`. Clone the git repository and run the
following to build it (replace the paths with your system specifics):

```shell
$ ./waf configure \
   --rtems-tools=$HOME/quick-start/rtems/7 \
   --rtems=$HOME/quick-start/rtems/7 \
   --rtems-bsps=arm/stm32f4 \
   --prefix=$HOME/quick-start/rtems/7

$ ./waf build --targets=scrutiny_test.exe
```

This will handle the Scrutiny postbuild toolchain and build you an SFD, which
is a Scrutiny Firmware Description file. This enables your application to be
instrumented.

This will create a folder called `build`. The file you must flash to your
hardware will be located in `build/arm-rtems7-stm32f4/init` with the name
`scrutiny_test.exe`. Make sure to convert it to a binary before flashing.

If you would like to run Scrutiny with an RTEMS application, outside of
the `rtems-examples` provided code, you can use this simple wscript
to build your source code with Scrutiny:

```python
#
# Scrutiny demo waf script
#
from __future__ import print_function

import os
import subprocess

rtems_version = "7"

try:
    import rtems_waf.rtems as rtems
except:
    print('error: no rtems_waf git submodule')
    import sys
    sys.exit(1)

def init(ctx):
    rtems.init(ctx, version = rtems_version, long_commands = True)

def bsp_configure(conf, arch_bsp):
    pass

def options(opt):
    rtems.options(opt)

def configure(conf):
    rtems.configure(conf, bsp_configure = bsp_configure)

def build(bld):
    rtems.build(bld)
    HOME = os.environ.get('HOME')
    include_paths = [
        # replace with the path to your BSP
        f"{HOME}/quick-start/rtems/7/arm-rtems7/stm32f4/lib/include",
        f"{HOME}/quick-start/rtems/7/arm-rtems7/stm32f4/lib/include/cwrapper",
        f"{HOME}/quick-start/src/rtems/scrutiny_demo"
    ]

    bld(features = 'c cprogram',
        target = 'scrutiny_test.exe', # replace with the name of your executable
        source = ['test.c'], # replace with the name of your application
        includes = include_paths,
        lib = ['scrutiny-cwrapper', 'scrutiny-embedded', 'rtemstest', 'stdc++'],
        defines = ['SCRUTINY_ENABLE_DATALOGGING=1'],
        cflags = ['-g', '-O0'],
        )

    bld.add_post_fun(sfd_postbuild)

# Scrutiny postbuild activity
# generate varmap, firmware id hash, metadata, sfd, and install it
def sfd_postbuild(bld):
    elf = bld.get_tgen_by_name('scrutiny_test.exe').link_task.outputs[0].abspath()
    out = bld.bldnode.abspath()
    work = os.path.join(out, 'sfd_work')
    os.makedirs(work, exist_ok = True)

    for cmd in [
        ['scrutiny', 'elf2varmap', elf, '--output', work, '--cppfilt', 'arm-rtems7-c++filt'],
        ['scrutiny', 'get-firmware-id', elf, '--output', work],
        ['scrutiny', 'tag-firmware-id', elf, '--inplace'],       
        ['scrutiny', 'make-metadata', '--output', work, '--project-name', 'RTEMS_DEMO', '--version', '1'],
        ['scrutiny', 'make-sfd', work, os.path.join(out, 'scrutiny_test.sfd')],
        ['scrutiny', 'install-sfd', os.path.join(out, 'scrutiny_test.sfd')],
      ]:
        subprocess.run(cmd, check = True)
```

The example application mentioned earlier provides you with the initialization
code necessary to run Scrutiny with RTEMS, written according to the Scrutiny C
wrapper. If you would like to run Scrutiny using C++, tweak the initialization
code for your own need, or add extra functionality, please refer to Scrutiny's
[Instrumentation Guide](https://scrutinydebugger.com/guide-instrumentation.html)

## Running Scrutiny

You will now run the Scrutiny GUI and server with your flashed application code.
The application code provided in the example code in `rtems-examples` uses a
USART/UART transport to communicate with the server.

A configuration file is required for the Scrutiny server specifying what method
of communication is being used, which in our case, is serial. Here is a sample
`config.json`:

```json
{
    "name": "RTEMS Demo",
    "api": {
        "client_interface_config": {
            "host": "0.0.0.0",
            "port": 8765
        }
    },
    "device": {
        "response_timeout": 10.0,
        "link_type": "serial",
        "link_config": {
            "portname": "/dev/ttyACM0", # adjust this according to your system
            "baudrate": 115200
        }
    }
}
```

Run the scrutiny server:

```shell
scrutiny server --config config.json
```

Then launch the Scrutiny GUI:

```shell
scrutiny gui
```

Alternatively, if you downloaded the binaries from Scrutiny, then launch those.

Upon success, you will see a successful connection on the Scrutiny GUI. If you
need to configure Scrutiny to your needs, or are running into problems regarding
Scrutiny itself, refer to the
Scrutiny [documentation](https://scrutinydebugger.com/index.html)
