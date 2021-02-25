https://docs.lavasoftware.org/lava/actions-boot.html 

[Boot Action Reference](#contents)[¶](#boot-action-reference "Permalink to this headline")
==========================================================================================

The `boot` action is used to cause the device to boot using the deployed files. Depending on the parameters in the job definition, this could be by executing a command on the dispatcher (for example `/usr/bin/qemu-system-x86_64`) or by connecting to the device over serial or ssh. Depending on the power state of the device and the device configuration, the device may be powered up or reset to provoke the boot.

Every `boot` action **must** specify a method which is used to determine how to boot the deployed files on the device. Depending on the method, other parameters will be required.

Boot actions which result in a POSIX type login or shell must specify a list of expected prompts which will be matched against the output to determine the endpoint of the boot process. There are no default prompts, the test writer is responsible for providing a list of all possible prompts.

See also

[prompts](#boot-prompts)

Boot is a top level action that is part of the `actions` list. Here is an example of full boot action from the test job definition:

\- boot:
  namespace: target
  timeout:
    minutes: 15
  method: u-boot
  auto\_login:
    login\_prompt: 'am57xx-evm login:'
    username: root
    password\_prompt: "Password:"
    password: "P@ssword-1"
    login\_commands:
    \- P@ssword-1
    \- azertAZERT12345
    \- azertAZERT12345
    \- azertAZERT12345
  prompts:
  \- 'Current password: '
  \- 'New password: '
  \- 'Retype new password: '
  \- 'root@am57xx-evm:'
  transfer\_overlay:
    download\_command: unset http\_proxy ; dhclient eth1 ; cd /tmp ; wget
    unpack\_command: tar -C / -xzf
  commands:
  \- setenv fdtfile am57xx-beagle-x15.dtb
  \- setenv console ttyS2,115200n8
  \- setenv mmcdev 1
  \- setenv bootpart 1:9
  \- run mmcboot

Contents

*   [Boot Action Reference](#boot-action-reference)
    *   [auto\_login](#auto-login)
        *   [login\_prompt](#login-prompt)
        *   [username](#username)
        *   [password\_prompt](#password-prompt)
        *   [password](#password)
        *   [login\_commands](#login-commands)
    *   [prompts](#prompts)
    *   [connection](#connection)
    *   [connection-namespace](#connection-namespace)
    *   [commands](#commands)
        *   [Specifying commands in full](#specifying-commands-in-full)
        *   [Appending to the kernel command line](#appending-to-the-kernel-command-line)
    *   [failure\_message](#failure-message)
    *   [method](#method)
        *   [bootloader](#bootloader)
        *   [cmsis-dap](#cmsis-dap)
        *   [depthcharge](#depthcharge)
        *   [docker](#docker)
            *   [command](#command)
        *   [fastboot](#fastboot)
            *   [fastboot boot commands](#fastboot-boot-commands)
        *   [fastboot-nfs](#fastboot-nfs)
        *   [fvp](#fvp)
        *   [grub](#grub)
        *   [grub-efi](#grub-efi)
        *   [ipxe](#ipxe)
        *   [lxc](#lxc)
        *   [openocd](#openocd)
        *   [minimal](#minimal)
        *   [musca](#musca)
        *   [pyocd](#pyocd)
        *   [jlink](#jlink)
        *   [new\_connection](#new-connection)
        *   [qemu](#qemu)
            *   [media](#media)
        *   [qemu-nfs](#qemu-nfs)
            *   [media](#boot-method-qemu-media-nfs)
        *   [qemu-iso](#qemu-iso)
            *   [media](#boot-method-qemu-iso-media)
        *   [transfer\_overlay](#transfer-overlay)
            *   [Deployment differences](#deployment-differences)
        *   [u-boot](#u-boot)
            *   [commands](#boot-method-u-boot-commands)
        *   [uefi-menu](#uefi-menu)
        *   [uuu](#uuu)
            *   [Installation](#installation)
            *   [Device configuration](#device-configuration)
            *   [Usage](#usage)
                *   [Using built-in scripts](#using-built-in-scripts)
                *   [Using commands](#using-commands)

[auto\_login](#contents)[¶](#auto-login "Permalink to this headline")
---------------------------------------------------------------------

Some systems require the test job to specify a username and optionally a password to login. These values must be specified in the test job submission. If the system boots directly to a prompt without needing a login, the `auto_login` details can be omitted from the test job submission.

Note

The test job submission uses `auto_login` with underscore.

### [login\_prompt](#contents)[¶](#login-prompt "Permalink to this headline")

The prompt to match when the system requires a login. This prompt needs to be unique across the entire boot sequence, so typically includes `:` and should be quoted. If the hostname of the device is included in the prompt, this can be included in the `login_prompt`:

\- boot:
  auto\_login:
    login\_prompt: 'login:'
    username: root

Note

If login\_prompt is not matched during boot LAVA will send control characters to the shell “thinking” that the kernel alert happened which may result in incorrect login but after it recognizes the `Login incorrect` message it will automatically try to log in using provided credentials.

### [username](#contents)[¶](#username "Permalink to this headline")

Whenever a `login_prompt` is specified, a `username` will also be required. The username should either be `root` or a user with `sudo` access without needing a password.

### [password\_prompt](#contents)[¶](#password-prompt "Permalink to this headline")

If the login requires a password as well as a username, the `password_prompt` must be specified:

\- boot:
    auto\_login:
      login\_prompt: 'login:'
      username: root
      password\_prompt: 'Password:'
      password: rootme

Note

If password\_prompt is not matched during login or password is required but not provided LAVA will recognize the `Login timed out` message, stop the execution of the job and log the error.

### [password](#contents)[¶](#password "Permalink to this headline")

Whenever a `password_prompt` is specified, a `password` will also be required.

### [login\_commands](#contents)[¶](#login-commands "Permalink to this headline")

A list of arbitrary `login_commands` can be run after the initial login and before setting the shell prompt. This is typically used to make a regular user become root with su. For example:

\- boot:
    auto\_login:
      login\_prompt: 'login:'
      username: user
      password\_prompt: 'Password:'
      password: pass
      login\_commands:
      \- sudo su

Note

No interactive input such as a password can be provided with the list of `login_commands`.

[prompts](#contents)[¶](#prompts "Permalink to this headline")
--------------------------------------------------------------

After login (or directly from boot if no login is required), LAVA needs to match the first prompt offered by the booted system. The full list of possible prompts **must** be specified by the test writer in the test job submission.

Each prompt needs to be unique across the entire boot sequence, so typically includes `:` and needs to be quoted. If the hostname of the device is included in the prompt, this can be included in the `prompt`:

Caution

Take care with the specified prompts. Prompt strings which do not include enough characters can match early, resulting in a failed login. Prompt strings which include extraneous characters may fail to match for all test jobs. Avoid prompt elements which are user-specific, e.g. `$` indicates an unprivileged user in some shells and `#` indicates the superuser. `~` indicates the home directory in some shells. In general, the prompt string should **include and usually end with** a colon `:` or a colon and space.

\- boot:
    prompts:
    \- 'root@debian:'

When using the [LXC](glossary.html#term-lxc) [protocol](glossary.html#term-protocol), the hostname element of the prompt will vary:

\- boot:
    prompts:
    \- 'root@(.\*):'

When using a ramdisk, the prompt is likely to need to contain brackets which will need to be escaped:

\- boot:
    prompts:
    \# escape the brackets to ensure that the prompt does not match
    \# kernel debug lines which may mention initramfs
    \- '\\(initramfs\\)'

[connection](#contents)[¶](#connection "Permalink to this headline")
--------------------------------------------------------------------

[connection-namespace](#contents)[¶](#connection-namespace "Permalink to this headline")
----------------------------------------------------------------------------------------

When using [namespaces](glossary.html#term-namespace) in job definition, you can reuse the existing serial connection from another namespace via `connection-namespace` parameter. This applies only to _boot_ action Example:

actions:
\- deploy:
    namespace: boot1
\# ...
\- boot:
    namespace: boot1
\# ...
\- test:
    namespace: boot1
\# ...
\- boot:
    namespace: boot2
    connection-namespace: boot1
\# ...
\- test:
    namespace: boot2
\# ...

[commands](#contents)[¶](#commands "Permalink to this headline")
----------------------------------------------------------------

One of the key definitions in the [device type](glossary.html#term-device-type) template for each device is the list(s) of boot `commands` that the device needs. These are sets of specific commands that will be run to boot the device to start a test. The definitions will typically include placeholders which LAVA will substitute with dynamic data as necessary. For example, the full path to a tftp kernel image will be expanded to include a job-specific temporary directory when a job is started.

As a simple example from a U-Boot template:

\- boot
    commands:
    \- setenv autoload no
    \- setenv initrd\_high '0xffffffff'
    \- setenv fdt\_high '0xffffffff'
    \- setenv loadkernel 'tftp {KERNEL\_ADDR} {KERNEL}'
    \- setenv loadinitrd 'tftp {RAMDISK\_ADDR} {RAMDISK}; setenv initrd\_size ${filesize}'
    \- setenv loadfdt 'tftp {DTB\_ADDR} {DTB}'
    \- setenv bootcmd 'run loadkernel; run loadinitrd; run loadfdt; {BOOTX}'
    \- boot

Note

In some cases, the boot commands list in the template may not provide **all** of the commands used; lines will also be generated from other data in the template. For example: the command `setenv kernel_addr_r '0x82000000'` might be generated from the load addresses which match the type of kernel being deployed.

When a test is started, the appropriate list of commands will be selected. LAVA then substitutes the placeholders in the list to generate a complete command list. The final parsed and expanded boot commands used for a test are reported in the logs for that test job, e.g.:

Parsed boot commands: setenv autoload no; setenv initrd\_high '0xffffffff';
setenv fdt\_high '0xffffffff'; setenv kernel\_addr\_r '0x82000000'; setenv
initrd\_addr\_r '0x83000000'; setenv fdt\_addr\_r '0x88000000'; setenv loadkernel
'tftp ${kernel\_addr\_r} 158349/tftp-deploy-Fo78o6/vmlinuz'; setenv loadinitrd
'tftp ${initrd\_addr\_r} 158349/tftp-deploy-Fo78o6/ramdisk.cpio.gz.uboot; setenv
initrd\_size ${filesize}'; setenv loadfdt 'tftp ${fdt\_addr\_r}
158349/tftp-deploy-Fo78o6/am335x-boneblack.dtb'; setenv bootargs
'console=ttyO0,115200n8 root=/dev/ram0  ip=dhcp'; setenv bootcmd 'dhcp; setenv
serverip 10.3.1.1; run loadkernel; run loadinitrd; run loadfdt; bootz
0x82000000 0x83000000 0x88000000'; boot

### [Specifying commands in full](#contents)[¶](#specifying-commands-in-full "Permalink to this headline")

During testing and development, it can sometimes be useful to use a different set of boot commands instead of what is listed in the jinja2 template for the device-type. This allows test writers to change boot commands beyond the scope of existing overrides. To work sensibly in the LAVA environment, these commands will still need to **include the placeholders** such that temporary paths etc. can be substituted in when the test job is started.

In this example (for an x86 test machine using iPXE), the commands change the `root` argument to the kernel to boot from a SATA drive which has been configured separately. (For example, by the admins or by test writers from a hacking session.)

Caution

This support is recommended for use for corner cases that can’t be fixed on the level of device type. Accordingly, LAVA will raise a warning each time this support is used. Abuse of this support can potentially stop devices from working in subsequent tests, or maybe even damage them permanently - be careful!

If the commands are to be used regularly, [ask on the lava-users mailing list](https://lists.lavasoftware.org/mailman/listinfo/lava-users) requesting that a label is created in the templates for this set of commands. Alternatively, you can request a new override to make the existing labels more flexible. You can also propose a patch yourself.

### [Appending to the kernel command line](#contents)[¶](#appending-to-the-kernel-command-line "Permalink to this headline")

A test job may require extra kernel command line options to enable or disable particular functionality. The [job context](glossary.html#term-job-context) can be used to append strings to the kernel command line:

context:
 extra\_kernel\_args: vsyscall=native

[job context](glossary.html#term-job-context) is a top level element of LAVA job definition. It is not a part of boot section.

Values need to be separated by whitespace and will be added to the command line with a prefix of a single space and a suffix of a single space.

The possible values which can be used are determined solely by the support available within the kernel provided to the [DUT](glossary.html#term-dut).

Depending on the boot method, it may also be possible to add specific options, for example to append values to the NFS options using `extra_nfsroot_args`:

context:
 extra\_nfsroot\_args: ,rsize=4096 nfsrootdebug

Note

`extra_nfsroot_args` are appended directly to the existing NFS flags `nfsroot={NFS_SERVER_IP}:{NFSROOTFS},tcp,hard,intr` so if the appended string contains an extra flag, this must be put first and the string must start with a comma. Other options can then be separated by a space or can use `extra_kernel_args`. The example above would result in the string `nfsroot={NFS_SERVER_IP}:{NFSROOTFS},tcp,hard,intr,rsize=4096 nfsrootdebug`.

See also

[Kernel documentation for NFSROOT](https://www.kernel.org/doc/Documentation/filesystems/nfs/nfsroot.txt) , [How to override variables](qemu_options.html#override-variables-context) and [Overriding values in device type, device dictionary and the job context](dispatcher-format.html#override-support)

[failure\_message](#contents)[¶](#failure-message "Permalink to this headline")
-------------------------------------------------------------------------------

Some devices deploy the boot commands inside the boot image which is then deployed using `fastboot`. To boot the device after deployment, LAVA does not interrupt the bootloader (e.g. U-Boot or Grub) and lets the configured boot arguments control the boot.

In some situations, a test kernel can fail and cause the device to reset to the bootloader. The presence of configured boot commands leads to the device booting into an environment which is not necessarily the one required by the test writer and the failure of the test kernel can then be hidden. To handle this issue, a `failure_message` can be specified to match a string output by the bootloader after the device has reset. The test job will then fail after the reset and tracking the kernel errors.

See also

[fastboot](#boot-method-fastboot)

[method](#contents)[¶](#method "Permalink to this headline")
------------------------------------------------------------

The boot `method` determines how the device is booted and which commands and prompts are used to determine a successful boot.

### [bootloader](#contents)[¶](#bootloader "Permalink to this headline")

The `bootloader` method is used to power-on the [DUT](glossary.html#term-dut), interrupt the bootloader, and wait for the bootloader prompt.

In order to interrupt the bootloader, the bootloader type should be specified in the `bootloader` parameter:

\- boot
    method: bootloader
    bootloader: u-boot
    commands: \[\]
    prompts: \['=>'\]

Note

the bootloader method type should match a boot method supported by the give device-type. For example `fastboot`, `minimal`, `pyocd`, `u-boot`, …

The `commands` parameter is required but can be kept empty. If some commands should be sent to the bootloader before the end of the action, give the list in the `commands` parameter.

### [cmsis-dap](#contents)[¶](#cmsis-dap "Permalink to this headline")

The `cmsis-dap` boot method takes no arguments or parameters.

\- boot
    method: cmsis-dap
    timeout:
      minutes: 10

### [depthcharge](#contents)[¶](#depthcharge "Permalink to this headline")

The `depthcharge` boot method takes no arguments or parameters. It is used to boot the downloaded kernel image, and optionally a device tree and a ramdisk. The files are converted into an FIT (U-Boot Flattened Image Tree format) image suitable to be booted by Coreboot using the Depthcharge payload, typically used by Chrome OS devices. It also creates a separate text file with the kernel command line which is made available to the [DUT](glossary.html#term-dut) over TFTP alongside the FIT image.

\- boot:
    method: depthcharge
    commands: nfs

Note

Unlike some other boot methods such as `u-boot`, the `depthcharge` boot method always expects the kernel image to be in the same standard format (zImage for arm, Image for arm64…). So there should not be any `type` attribute for the kernel image in the `deploy` section as shown in the example below:

\- deploy:
    kernel:
      url: http://storage.kernelci.org/mainline/master/v4.18-1283-g10f3e23f07cb/arm/multi\_v7\_defconfig/zImage
    ramdisk:
      url: http://storage.kernelci.org/images/rootfs/debian/stretchtests/20180627.0/armhf/rootfs.cpio.gz
      compression: gz

### [docker](#contents)[¶](#docker "Permalink to this headline")

Boot a docker image already deployed by a [deploy to docker action](actions-deploy.html#deploy-to-docker).

\- boot:
   method: docker
   command: bash
   prompts:
   \- 'root@lava:'
   timeout:
     minutes: 2

#### [command](#contents)[¶](#command "Permalink to this headline")

The command to run when starting the docker container.

### [fastboot](#contents)[¶](#fastboot "Permalink to this headline")

The `fastboot` boot method takes no arguments or parameters.

\- boot:
    method: fastboot
    namespace: droid
    prompts:
      \- 'root@(.\*):/#'
      \- 'hikey:/'
    timeout:
      minutes: 15

Note

Since all fastboot [DUT](glossary.html#term-dut) depend on LXC to run jobs, it is mandatory to have the namespace specified.

#### [fastboot boot commands](#contents)[¶](#fastboot-boot-commands "Permalink to this headline")

Some test jobs may need to add a `fastboot` command prior to boot, for example to specify whether the `_a` or `_b` partitions are to be active.

If the test job specifies the `images` labels as `boot_a` instead of `boot`, then a fastboot boot command will be required to make sure that the device boots from `boot_a` instead of `boot_b` (which may contain an old deployment from a previous test job or may contain nothing at all).

\- boot:
    method: fastboot
    commands:
    \- \--set-active=a

### [fastboot-nfs](#contents)[¶](#fastboot-nfs "Permalink to this headline")

The `fastboot-nfs` boot is a method that allow you specify a `nfs` rootfs in a Android boot image via LXC image build and boot using `fastboot` boot method.

The job needs a require set of 3 primary actions:

*   Deploy rootfs over NFS
*   Download Kernel and DTB to LXC
*   Create Android boot image with NFS details provided by NFS\_{ROOTFS,SERVER\_IP} environment variables

device\_type: dragonboard-410c

job\_name: lxc-fastboot-nfs
timeouts:
  job:
    hours: 1
  action:
    minutes: 30
priority: medium
visibility: public

metadata:
  docs-source: actions-boot-qemu-nfs
  docs-filename: doc/v2/examples/test-jobs/fastboot-nfs.yaml

protocols:
  lava-lxc:
    name: lxc-fastboot-nfs-test
    template: debian
    distribution: debian
    release: buster
    arch: amd64
    mirror: http://mirror.bytemark.co.uk/debian
    verbose: true

actions:
\- deploy:
    namespace: tlxc
    timeout:
      minutes: 10
    to: lxc
    packages:
     \- mkbootimg
     \- fastboot
    os: debian

\- deploy:
    namespace: target
    timeout:
      minutes: 5
    to: nfs
    nfsrootfs:
      url: http://releases.linaro.org/96boards/dragonboard410c/linaro/openembedded/19.01/rpb/rpb-console-image-dragonboard-410c-20190130223248-110.rootfs.tar.xz
      compression: xz
    modules:
      url: http://releases.linaro.org/96boards/dragonboard410c/linaro/openembedded/19.01/rpb/modules--4.14-r0-dragonboard-410c-20190130223248-110.tgz
      compression: gz

\- boot:
    namespace: tlxc
    prompts:
    \- 'root@(.\*):/#'
    timeout:
      minutes: 5
    method: lxc

\- deploy:
    timeout:
      minutes: 40
    to: download
    namespace: target
    images:
      kernel:
        url: http://releases.linaro.org/96boards/dragonboard410c/linaro/openembedded/19.01/rpb/Image.gz--4.14-r0-dragonboard-410c-20190130223248-110.bin
        compression:
      dtb:
        url: http://releases.linaro.org/96boards/dragonboard410c/linaro/openembedded/19.01/rpb/Image.gz--4.14-r0-apq8016-sbc-20190130223248-110.dtb
        compression:

\- test:
    namespace: tlxc
    timeout:
      minutes: 10
    definitions:
    \- from: inline
      name: test-testdef
      path: inline/test-testdef
      repository:
        metadata:
          description: test definition env
          format: Lava-Test Test Definition 1.0
          name: test-testdef
        run:
          steps:
          \- env
          \- echo "$NFS\_ROOTFS"
          \- echo "$NFS\_SERVER\_IP"
          \- cd /lava-lxc/
          \- cp Image.gz--4.14-r0-dragonboard-410c-20190130223248-110.bin Image.gz+dtb \# OE image already has dtb appended
          \- mkbootimg --kernel Image.gz+dtb --cmdline "root=/dev/nfs rw nfsroot=$NFS\_SERVER\_IP:$NFS\_ROOTFS ip=dhcp console=tty0 console=ttyMSM0,115200n8" -o boot.img
          \- ls /lava-lxc/

\- deploy:
    timeout:
      minutes: 40
    to: fastboot
    namespace: target
    images:
      boot:
        url: lxc:///boot.img
    protocols:
        lava-lxc:
        \- action: fastboot-deploy
          request: pre-power-command
          timeout:
              minutes: 2

\- boot:
    namespace: target
    prompts:
    \- 'root@(.\*):\[/~\]#'
    timeout:
      minutes: 15
    method: fastboot
    protocols:
      lava-lxc:
      \- action: auto-login-action
        request: pre-os-command
        timeout:
          minutes: 2

See also

[boot method fastboot](#boot-method-fastboot).

### [fvp](#contents)[¶](#fvp "Permalink to this headline")

The `fvp` boot method allows you to run Fixed Virtual Platforms.

\- boot:
    method: fvp
    prompts:
      \- 'root@(.\*):/#'
    image: /path/to/FVP\_Binary
    licence\_variable: ARMLMD\_LICENSE\_FILE=foo
    arguments:
      \- "-C board.virtioblockdevice.image\_path={DISK}"
      ...
    docker:
      name: "fvp\_foundation:11.8"
      local: true
    timeout:
      minutes: 5

This boot method will launch the `image` file (already present in the docker image provided) with the `arguments` as parameters, and the `licence_variable` set as an environment variable.

You can use `{IMAGE_NAME}` which will be replaced with the path to the image with the same key under `images` in the previous `fvp` deploy stage. `{ARTIFACT_DIR}` can also be used for the directory where all images are deployed.

Note

Previous to running an `fvp` boot, you should run an `fvp` deploy.

Note

The docker image must have the fastmodel in it and must have the required tools, such as `telnet`.

### [grub](#contents)[¶](#grub "Permalink to this headline")

The `grub` boot method takes no arguments or parameters.

\- boot:
    method: grub
    commands: ramdisk

### [grub-efi](#contents)[¶](#grub-efi "Permalink to this headline")

The `grub-efi` boot method takes no arguments or parameters. **However**, in most cases, starting Grub from UEFI requires using the [uefi-menu](#boot-method-uefi-menu) as well.

\- boot:
    timeout:
      minutes: 4
    prompts:
      \- 'root@stretch:'
    method: grub-efi
    commands: nfs
    auto\_login:
      login\_prompt: "login:"
      username: root

Download or view the complete example: [examples/test-jobs/mustang-grub-efi.yaml](examples/test-jobs/mustang-grub-efi.yaml)

Note

Admins can refer to the `mustang-grub-efi.jinja2` template for an example of how to make selections from a UEFI menu to load Grub. See [Device type templates](pipeline-admin.html#device-type-templates).

### [ipxe](#contents)[¶](#ipxe "Permalink to this headline")

The `ipxe` boot method takes no arguments or parameters.

\- boot:
    method: ipxe
    commands: ramdisk
    prompts:
    \- 'root@debian:~#'
    \- '/ #'

### [lxc](#contents)[¶](#lxc "Permalink to this headline")

See also

[LXC protocol](actions-protocols.html#lxc-protocol-reference)

\- boot:
    method: lxc
    prompts:
    \- 'root@(.\*):/#'
    timeout:
      minutes: 5

### [openocd](#contents)[¶](#openocd "Permalink to this headline")

The `openocd` boot method takes no arguments or parameters.

The method works by passing through the command line options for the openocd command. It downloads and runs the executable specified by `binary` in the job definition. It also allows an openocd script file to be downloaded from the location specified by `openocd_script` in the job definition, if a custom script file should be used instead of the one specified by the device type.

`board_selection_cmd` can be used in the device-type to specify a command to pass the board id/serial number to OpenOCD. See OpenOCD documentation for details on the command to set the serial number for the interface your device type is using.

\- boot:
    method: openocd
    timeout:
      minutes: 3

### [minimal](#contents)[¶](#minimal "Permalink to this headline")

The `minimal` method is used to power-on the [DUT](glossary.html#term-dut) and to let the [DUT](glossary.html#term-dut) boot without any interaction.

\- boot
    method: minimal
    prompts:
    \- 'root@debian:~#'
    \- '/ #'

Note

auto-login and transfer\_overlay are both supported for this method.

By default LAVA will reset the board power when executing this action. Users can skip this step by adding `reset: false`. This can be useful when testing bootloader in interactive tests and then booting to the OS.

\- boot
    method: minimal
    reset: false

### [musca](#contents)[¶](#musca "Permalink to this headline")

The `musca` method is used to boot musca devices. Currently supported are the [musca a](https://developer.arm.com/products/system-design/development-boards/iot-test-chips-and-boards/musca-a-test-chip-board), [musca b](https://developer.arm.com/tools-and-software/development-boards/iot-test-chips-and-boards/musca-b-test-chip-board), and [musca s1](https://developer.arm.com/tools-and-software/development-boards/iot-test-chips-and-boards/musca-s1-test-chip-board). Unlike the `minimal` boot, the board has to be powered on before the serial will be available as the board is powered by the USB that provides the serial connection also. Therefore, the board is powered on then connection to the serial is made. Optionally, `prompts` can be used to check for serial output before continuing.

\- boot:
    method: musca

Note

No shell is expected and no boot string is checked. All checking should be done with test monitors.

Note

Some initial setup steps are required to ensure that the Musca device boots when it is powered on. Check [here](https://github.com/ARMmbed/DAPLink/blob/master/docs/MSD_COMMANDS.md) for details on how to setup the board to auto-boot when it is programmed or turned on. Ensure `DETAILS.TXT` on the MSD shows “Auto Reset” and “Auto Power” are activated.

### [pyocd](#contents)[¶](#pyocd "Permalink to this headline")

The `pyocd` boot method takes no arguments or parameters.

\- boot:
    method: pyocd
    timeout:
      minutes: 10

### [jlink](#contents)[¶](#jlink "Permalink to this headline")

The `jlink` boot method takes no arguments or parameters.

\- boot:
    method: jlink
    timeout:
      minutes: 10

### [new\_connection](#contents)[¶](#new-connection "Permalink to this headline")

The `new_connection` boot method takes no arguments or parameters. This method can be used to switch to a new connection, allowing a test to isolate test and kernel messages (if the kernel and the device are both appropriately configured).

\- boot:
    \# make the connection to the second uart for use in the test shell
    namespace: isolation
    connection: uart0
    method: new\_connection

Note

The `new_connection` boot method **must** use a different [namespace](glossary.html#term-namespace) to all other actions in the test job. The test shell(s) must pass this namespace label as the `connection-namespace`.

See also

[connection-namespace](#boot-connection-namespace)

\- test:
    namespace: hikey-oe
    connection-namespace: isolation
    timeout:
      minutes: 5
    definitions:
    \- repository: http://git.linaro.org/lava-team/lava-functional-tests.git
      from: git
      path: lava-test-shell/smoke-tests-basic.yaml
      name: smoke-tests-basic-oe

### [qemu](#contents)[¶](#qemu "Permalink to this headline")

The `qemu` method is used to boot the downloaded `image` from the deployment action using QEMU. This runs the QEMU command line on the dispatcher. Only certain elements of the command line are available for modification using the [job context](glossary.html#term-job-context). The available values can vary depending on local admin configuration. For example, many admins restrict the available memory of each QEMU device, so the `memory` option in the job context may be ignored.

context:
  arch: aarch64
  memory: 2048
  \# comment out or change to user if the dispatcher does not support bridging.
  \# netdevice: tap
  extra\_options:
  \- \-smp
  \- 1
  \- \-global
  \- virtio-blk-device.scsi=off
  \- \-device virtio-scsi-device,id=scsi
  \- \--append "console=ttyAMA0 root=/dev/vda rw"

The version of `qemu` installed on the dispatcher is a choice made by the admin. Generally, this will be the same as the version of `qemu` available from Debian in the same suite as the rest of the packages installed on the dispatcher, e.g. `buster`. Information on the available versions of `qemu` in Debian is available at [https://tracker.debian.org/pkg/qemu](https://tracker.debian.org/pkg/qemu)

See also

[Only protect the essential components](review-criteria.html#essential-components) and [qemu-iso boot method](#boot-method-qemu-iso)

#### [media](#contents)[¶](#media "Permalink to this headline")

When booting a QEMU image file directly, the `media` needs to be specified as `tmpfs`.

\- boot:
    method: qemu
    media: tmpfs

### [qemu-nfs](#contents)[¶](#qemu-nfs "Permalink to this headline")

The `qemu-nfs` method is used to boot a downloaded `kernel` with a root filesystem deployed on the worker. Only certain elements of the command line are available for modification using the [job context](glossary.html#term-job-context). The available values can vary depending on local admin configuration. For example, many admins restrict the available memory of each QEMU device, so the `memory` option in the job context may be ignored.

The version of `qemu` installed on the dispatcher is a choice made by the admin. Generally, this will be the same as the version of `qemu` available from Debian in the same suite as the rest of the packages installed on the dispatcher, e.g. `buster`. Information on the available versions of `qemu` in Debian is available at [https://tracker.debian.org/pkg/qemu](https://tracker.debian.org/pkg/qemu)

QEMU can be used with an NFS using the `qemu-nfs` method and the `nfs` media:

\- boot:
    timeout:
      minutes: 4
    method: qemu-nfs
    connection: serial
    auto\_login:
      login\_prompt: 'login:'
      username: root
    prompts:
      \- 'root@(.\*):'

See also

[boot method qemu](#boot-method-qemu).

When using `qemu-nfs`, the hostname element of the prompt will vary according to the worker running QEMU:

\- boot:
    timeout:
      minutes: 4
    method: qemu-nfs
    connection: serial
    auto\_login:
      login\_prompt: 'login:'
      username: root
    prompts:
      \- 'root@(.\*):'

#### [media](#contents)[¶](#boot-method-qemu-media-nfs "Permalink to this headline")

When booting a QEMU image using NFS, the `media` needs to be specified as `nfs`.

\- boot:
    timeout:
      minutes: 4
    method: qemu-nfs
    connection: serial
    auto\_login:
      login\_prompt: 'login:'
      username: root
    prompts:
      \- 'root@(.\*):'

### [qemu-iso](#contents)[¶](#qemu-iso "Permalink to this headline")

The `qemu-iso` method is used to boot the downloaded installer from the deployment action using QEMU. This runs the QEMU command line on the dispatcher. Only certain elements of the command line are available for modification using the [job context](glossary.html#term-job-context).

The version of `qemu` installed on the dispatcher is a choice made by the admin. Generally, this will be the same as the version of `qemu` available from Debian in the same suite as the rest of the packages installed on the dispatcher, e.g. `buster`. Information on the available versions of `qemu` in Debian is available at [https://tracker.debian.org/pkg/qemu](https://tracker.debian.org/pkg/qemu)

See also

[Only protect the essential components](review-criteria.html#essential-components) and [boot method qemu](#boot-method-qemu)

\- boot:
    method: qemu-iso
    media: img
    timeout:
      minutes: 20
    connection: serial
    auto\_login:
      login\_prompt: 'login:'
      username: root
      password\_prompt: 'Password:'
      password: root
    prompts:
    \- 'root@debian:~#'

#### [media](#contents)[¶](#boot-method-qemu-iso-media "Permalink to this headline")

When booting an installer using QEMU, the `media` needs to be specified as `img`

\- boot:
    method: qemu-iso
    media: img

### [transfer\_overlay](#contents)[¶](#transfer-overlay "Permalink to this headline")

An overlay is a tarball of scripts which run the LAVA Test Shell for the test job. The tarball also includes the git clones of the repositories specified in the test job submission and the LAVA helper scripts. Normally, this overlay is integrated into the test job automatically. In some situations, for example when using a command list to specify an alternative rootfs, it is necessary to transfer the overlay from the worker to the device using commands within the booted system prior to starting to run the test shell.

Some overlay tarballs can be quite large. The LAVA TestShell helpers are tiny shell scripts but the git repositories cloned for your test shell definitions can become large over time. Additionally, if your test shell definition clones the git repo of source code, those clones will also appear in the overlay tarball.

Note

The situations where `transfer_overlay` is useful tend to also require restricting the test job to specific devices of a particular device type. This needs to be arranged with the lab admins who can create suitable [device tags](glossary.html#term-device-tag) which will need to be specified in all test job definitions.

See also

[Secondary media](secondary-media.html#secondary-media) which is more flexible but slower.

The overlay is transferred before any test shell operations can occur, so the method of transferring and then unpacking the overlay **must** work without any further setup of the rootfs. All dependencies must be pre-installed and all configuration must be in place (possibly using a hacking session). This includes the **network** configuration - the worker offers an apache host to download the overlay and LAVA can populate the URL but the device **must** automatically configure the networking immediately upon boot and the network **must** work straight away.

\- boot:
    transfer\_overlay:
      download\_command: wget -S --progress=dot:giga
      unpack\_command: tar -C / -xzf

Note

The `-C /` command to tar is **essential** or the test shell will not be able to start. The overlay will use `gzip` compression, so pass the `z` option to `tar`.

#### [Deployment differences](#contents)[¶](#deployment-differences "Permalink to this headline")

The `-S --progress=dot:giga` options to wget in the example above optimize the output for serial console logging to avoid wasting line upon line of progress percentage dots. If the system uses `busybox`, these options may not be supported by the version of `wget` on the device.

Some systems do not store the current time between boots. The `--warning no-timestamp` option is a useful addition for `tar` for those systems but note that `busybox tar` does not support this option.

The `download_command` and the `unpack_command` can include one or more shell commands. However, as with the test shell definitions, avoid using redirects (`>` or `>>`) or other complex shell syntax. This example changes to `/tmp` to ensure there is enough writeable space for the download.

\- boot:
    transfer\_overlay:
      download\_command: cd /tmp ; wget
      unpack\_command: tar -C / -xzf

### [u-boot](#contents)[¶](#u-boot "Permalink to this headline")

The `u-boot` method boots the downloaded files using U-Boot commands.

#### [commands](#contents)[¶](#boot-method-u-boot-commands "Permalink to this headline")

The predefined set of U-Boot commands into which the location of the downloaded files can be substituted (along with details like the SERVERIP and NFS location, where relevant). See the device configuration for the complete set of commands.

Certain elements of the command line are available for modification using the [job context](glossary.html#term-job-context). The available values vary by [device type](glossary.html#term-device-type).

### [uefi-menu](#contents)[¶](#uefi-menu "Permalink to this headline")

The `uefi-menu` method selects a pre-defined menu in the UEFI configuration for the device. In most cases, this is used to execute a different bootloader. For example, a `fastboot` device can execute `fastboot` from a menu item or a device could execute an `PXE` menu item to download and execute Grub.

Caution

Although it _is possible_ to create new menu entries in UEFI each time a test job starts, this has proven to be unreliable on both of the device types tested so far. If the build of UEFI is not able to download a bootloader using `PXE`, then experiment with creating a UEFI menu item which is able to execute a local file and have a build of Grub on local storage. Build the grub binary using `grub-mkstandalone` to ensure that all modules are available.

UEFI menus will renumber themselves each time a new item is added or removed, so LAVA must be able to match the description of the menu item and then identify the correct selector to be able to send the correct character to execute that menu option. This means that the admins must create the same menu structures on each device of the same device type and correlate the text content of the menu with the [jinja2 templates](development-intro.html#developing-device-type-templates).

To use `uefi-menu`, the device must offer a menu from which items can be selected using a standard regular expression: `'a-zA-Z0-9\s\:'`, for example:

\[1\] bootloader
\[2\] boot from eMMC
\[3\] Boot Manager
\[4\] Reboot

The [device type](glossary.html#term-device-type) template would need to specify the `separator` (whitespace in the example) as well as how to identify the **item** matching the requested selector:

\- boot:
    method: uefi-menu
    parameters:
      item\_markup:
      \- "\["
      \- "\]"
      item\_class: '0-9'
      separator: ' '

This allows LAVA to match a menu item matching `\[[0-9]\] ['a-zA-Z0-9\s\:']` and select the correct selector when the menu item string matches one (and only one) line output by the UEFI menu. In this example, the selector must be a digit.

The template must then also specify which menu item to select, according to the `commands` set in the testjob:

\- boot:
    method: uefi-menu
    commands: fastboot

The template would then need:

\- boot:
    method: uefi-menu
    parameters:
      fastboot:
      \- select:
          items:
          \- 'boot from eMMC'

### [uuu](#contents)[¶](#uuu "Permalink to this headline")

Integration of NXP `uuu` the flashing tool utility for i.mx platform.

See the complete documentation of uuu / mfgtools on GitHub [https://github.com/NXPmicro/mfgtools/wiki](https://github.com/NXPmicro/mfgtools/wiki)

#### [Installation](#contents)[¶](#installation "Permalink to this headline")

`uuu` is not provided as a dependency within LAVA, you need to install it manually over all Slaves.

You can get the latest release here : [https://github.com/NXPmicro/mfgtools/releases/latest](https://github.com/NXPmicro/mfgtools/releases/latest)

\# INSTALLATION SCRIPT
wget https://github.com/NXPmicro/mfgtools/releases/download/<UUU\_VERSION>/uuu
chmod a+x uuu
mv uuu /bin/uuu

#### [Device configuration](#contents)[¶](#device-configuration "Permalink to this headline")

To use `uuu` the [device](glossary.html#term-device) template must specify two variables :

{% set uuu\_usb\_otg\_path \= '2:143' %}
{% set uuu\_corrupt\_boot\_media\_command \= \['mmc dev 1', 'mmc erase 0 0x400'\] %}

*   `uuu_corrupt_boot_media_command` : a list of commands to execute on the platform within u-boot to corrupt the primary boot media.
    
    On the next reboot, serial download protocol must be available on the platform to flash future images using uuu.
    
*   `uuu_usb_otg_path` : can be obtained using the command `uuu -lsusb` :

$ uuu -lsusb
uuu (Universal Update Utility) for nxp imx chips -- libuuu\_1.3.102-1-gddf2649
Connected Known USB Devices
    Path       Chip    Pro     Vid     Pid     BcdVersion
    \==================================================
    2:143      MX8MQ   SDP:    0x1FC9 0x012B   0x0001

If you want to use `uuu` within docker image, you could specify next variable:

{% set uuu\_docker\_image \= 'atline/uuu:1.3.191' %}

*   `uuu_docker_image` : This is a docker image which installed an uuu binary in it already.

Note

A docker image specified in job.yaml could also override this value in device configuration like next:

\- boot:
    docker:
      image: atline/uuu:1.3.191
    method: uuu
    commands:
      \- uuu : \-b sd {boot}
    timeout:
      minutes: 5

If you also want to enable `remote uuu` feature, in which situation your device not directly linked to lava dispatcher, you could specify another variable:

{% set uuu\_remote\_options \= '--tlsverify --tlscacert=/labScripts/remote\_cert/ca.pem --tlscert=/labScripts/remote\_cert/cert.pem --tlskey=/labScripts/remote\_cert/key.pem -H 10.192.244.5:2376' %}

*   `uuu_remote_options` : This let docker client remotely operate an uuu docker container on a remote machine.

You could follow [https://docs.docker.com/engine/install/linux-postinstall/#configure-where-the-docker-daemon-listens-for-connections](https://docs.docker.com/engine/install/linux-postinstall/#configure-where-the-docker-daemon-listens-for-connections) to configure remote docker support.

You could follow [https://docs.docker.com/engine/security/https/](https://docs.docker.com/engine/security/https/) to protect the docker daemon socket if you are also care about security.

Note

The minimal docker version to run uuu is 19.03. This is due to a bug in earlier docker versions. See [https://github.com/moby/moby/pull/37665](https://github.com/moby/moby/pull/37665).

#### [Usage](#contents)[¶](#usage "Permalink to this headline")

Following the same syntax of `uuu` tool, commands are specified using a pair <Protocol, Command>. `commands` field is then a list of dictionary with only one pair of <Protocol, Command>.

A special Protocol named `uuu` is defined to used build-int scripts.

Note

Images passed to uuu commands must be first deployed using the `uuu` deploy action if used with overlay.

Using the following :

\- deploy:
    to: uuu
    images:
      boot:
        url: https://.../imx-boot-sd.bin-flash
      system:
        url: https://../imx-image-multimedia.rootfs.wic
        apply-overlay: true
        root\_partition: 1

Both `boot` and `system` keyword are stored as images name that you can reference within `uuu` boot method commands.

Warning

`boot` image is required by uuu boot method to perform USB serial download availability check.

The USB serial availability check consist to try to write in memory a valid bootloader image using this command `uuu {boot}`. If the command does not terminate within 10 seconds, primary boot-media will be erased using `uuu_corrupt_boot_media_command`.

##### [Using built-in scripts](#contents)[¶](#using-built-in-scripts "Permalink to this headline")

Example definition :

\- boot:
    method: uuu
    commands:
    \- uuu: \-b sd\_all {boot} {system}

Non-exhaustive list of available built-in scripts :

\- uuu: \-b emmc {boot}                 \# Write bootloader to emmc
\- uuu: \-b emmc\_all {boot} {system}    \# Write bootloader & rootfs to emmc
\- uuu: \-b sd {boot}                   \# Write bootloader to sd card
\- uuu: \-b sd\_all {boot} {system}      \# Write bootloader & rootfs to sd card

##### [Using commands](#contents)[¶](#using-commands "Permalink to this headline")

Example code :

\- boot:
    method: uuu
    commands :
    \- SDPS: boot -f {boot}
    \- FB: continue
    \- FB: done