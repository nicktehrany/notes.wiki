We want to emulate ZNS for which we can easily utilize [FEMU](https://github.com/vtess/FEMU) to emulate the ZNS for us.

## FEMU with 5.19 Kernel

There are some small issues with the NVMe controller init in FEMU when using Kernel 5.19+.
We have a fork with the fixed modifications (PR coming) available here: https://github.com/nicktehrany/FEMU
The available code there also has a commit (`72f9d82`) that adds enforcing of 4KiB ZNS LBAF, which by default is 512B.

## Running FEMU

This is the starting script that I use for running FEMU.

```bash
#!/bin/bash

set -e

U20_IMG="/mnt/sdb/nty/images/ubuntu-22.04-f2fs.qcow2"
# U20_IMG="/mnt/sdb/nty/images/ubuntu-22.04.qcow2"
# U20_IMG=/mnt/sdb/nty/images/femu-20.04.qcow2

sudo ${FEMU_BUILD}/qemu-system-x86_64 -name f2fs-vm -m 20G -cpu host -smp 12 -enable-kvm -nographic \
    -device virtio-scsi-pci,id=scsi0 \
    -device scsi-hd,drive=hd0 \
    -device femu,devsz_mb=81920,femu_mode=3,id=nvme0 \
    -drive file=${U20_IMG},if=none,aio=native,cache=none,format=qcow2,id=hd0 \
    -net nic,model=virtio -net user,hostfwd=tcp::8888-:22,hostfwd=tcp::3333-:3000 -device virtio-tablet-pci,id=tablet0,serial=virtio-tablet \
```