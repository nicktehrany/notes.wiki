These are just some notes on kernel configs and qemu setup to get things running and how to do debugging.

## kernel config

I have a kernel config file [here](https://github.com/nicktehrany/notes/blob/master/kernel/config) that I typically use and adapt to support additional modules, etc. needed. **Note** It has KASAN already enabled. Just copy this into the kernel directory and name it `.config`, then compile the bzImage with `make -j6 bzImage` (or however many threads).

You can also find your current system's config file in the `/usr/src/linux-headers-$(uname -r)/.config`. If using a different config file make sure to have `CONFIG_DEBUG_INFO=y`.

## qemu

My qemu command is typically in a `qemu_start` script since the command is quite long and can get messy. The script contains

```bash
#!/bin/bash

set -e

sudo $QEMU_HOME/build/qemu-system-x86_64 -name ZNS -m 4G -smp 4 -enable-kvm -nographic \
    -hda $HOME/src/storage/images/ubuntu-20.04.qcow2 \
    -kernel $HOME/src/storage/ZNS/linux/arch/x86/boot/bzImage \
    -append "root=/dev/sdb2 rootfstype=ext4 console=ttyS0 nokaslr" \
    -net nic,model=virtio -net user -device virtio-tablet-pci,id=tablet0,serial=virtio-tablet \
    -S -s
```

The `-hda` uses an image where ubuntu server 20.04 ([available here](https://releases.ubuntu.com/20.04/)) is already installed and setup. **Note** when installing it the *create logical volume* when making the partitions has to be disabled, as it's enabled by default and just makes life more difficult for running with qemu.

The `-append` contains an additional `nokaslr` to disable kernel randomization such that we can set clean breakpoints with gdb. For gdb we additionally have `-S` to have qemu wait for gdb to start running and `-s` for enabling to attach gdb to qemu running on `localhost:1234`.

### gdb debugging

Debugging can then be done as usual, setting breakpoints, etc. once it's attached to qemu remote. This is done with:

```bash
# Create symbol file from the compiled kernel
objcopy --only-keep-debug vmlinux kernel.sym

# Run gdb
gdb
(gdb) file ./kernel.sym
(gdb) target remote :1234
(gdb) hbreak start_kernel
(gdb) c
(gdb) s
```
