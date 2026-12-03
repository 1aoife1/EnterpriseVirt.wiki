# SYS-350 — Module 5: Enterprise Build with Terraform, Part I

## Overview

This assignment combines Docker containers and KVM virtual machines into a single Terraform project. I worked on the shared hypervisor `cncs208`, using the `aoife` prefix to separate my resources from my partner Rose's resources. I kept the project in its own directory within my existing EnterpriseVirt repository.

**Repository:** https://github.com/1aoife1/EnterpriseVirt  
**Project directory:** `~/EnterpriseVirt/module5-enterprise`  
**Environment:** Terraform, Docker, QEMU/KVM, libvirt, Kali Linux and VNC

## 1. Project setup and providers

I configured the Docker and libvirt providers in `main.tf` so that both types of infrastructure could be managed from the same project. The configuration uses variables and locals to define the services, networks and VM operating system profiles. The `terraform.tfvars` file controls the deployment-specific settings, including the student name and image paths.

The main Terraform commands used throughout the assignment were:

```bash
cd ~/EnterpriseVirt/module5-enterprise
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
```

I reviewed plans before applying changes to avoid replacing existing disks or affecting my partner's resources.

<!-- Insert screenshot of initial project setup and provider initialization here. -->

**Figure 1 —** Terraform project directory and provider initialization.

## 2. Docker networks and services

I used the Docker provider to deploy services on the hypervisor. The assignment uses separate bridge networks for the web, internal and DevOps segments. Terraform uses the services map and `for_each` to manage containers without requiring a separate resource block for each application.

The deployed service resource names observed during Terraform refresh included Gitea, MySQL, WordPress, Draw.io, Uptime Kuma, PrivateBin, Vaultwarden, IT-Tools and Stirling PDF. WordPress and MySQL are intended to communicate through the web network using Docker's internal DNS rather than the host's published MySQL port.

```bash
docker ps
docker network ls
terraform state list
```

The service resources were deployed, but this does not establish that every application is healthy or that network isolation has been fully tested.

<!-- Insert screenshot of Docker containers and their published ports here. -->

**Figure 2 —** Docker services deployed on the shared hypervisor.

<!-- Insert screenshot of Docker bridge networks here. -->

**Figure 3 —** Docker network configuration.

## 3. KVM virtual machines and corporate network

I added the libvirt resources to the same Terraform configuration. These included a corporate network, VM disk volumes, three VM definitions and an Ubuntu cloud-init ISO.

| VM | Operating system | Disk image format |
|---|---|---|
| `aoife-ubuntu-srv` | Ubuntu Server 22.04 | QCOW2 |
| `aoife-win-srv` | Windows Server | QCOW2 |
| `aoife-win11` | Windows 11 | QCOW2 |

The golden images available on the hypervisor were:

```text
/opt/images/ubuntu22.04.qcow2
/opt/images/win11.qcow2
/opt/images/win2k25.qcow2
```

The guide references a newer Ubuntu cloud image, but the available Ubuntu image was 22.04. I used the `cloud_image_path` override in `terraform.tfvars` to point to that image.

```hcl
cloud_image_path = "/opt/images/ubuntu22.04.qcow2"
```

I checked the deployed infrastructure with:

```bash
sudo virsh list --all
sudo virsh net-list --all
terraform state list | grep libvirt
```

The three VM definitions and disk resources were present. The `aoife-corp-lan` network was eventually confirmed active, persistent and configured for autostart. At this stage, a running VM state did not necessarily mean its operating system had booted.

<!-- Insert screenshot of the three VM definitions in virsh list --all here. -->

**Figure 4 —** My three KVM virtual machines alongside my partner's VMs.

## 4. Troubleshooting Ubuntu console access

The Ubuntu VM initially appeared as running, but connecting through the serial console produced no usable login prompt.

```bash
sudo virsh console aoife-ubuntu-srv
```

I inspected the installed libvirt provider schema to determine the supported nested device attributes. Attempts to place `serials`, `consoles` and `graphics` outside the appropriate device object produced unsupported argument errors. I corrected the placement and configured VNC graphics.

```bash
sudo virsh vncdisplay aoife-ubuntu-srv
```

The VNC display was bound to localhost on the hypervisor. I initially attempted to create the SSH tunnel on the hypervisor itself and encountered address-in-use errors. I corrected this by creating the tunnel from my Kali workstation instead.

```bash
ssh -N -L 15900:127.0.0.1:5900 aoife@192.168.3.208
```

From another Kali terminal, I connected to the forwarded VNC port:

```bash
vncviewer 127.0.0.1::15900
```

The VNC console revealed that the VM was not actually booting. SeaBIOS displayed `Boot failed: not a bootable disk` and `No bootable device`.

<!-- Insert screenshot of the initial SeaBIOS boot failure here. -->

**Figure 5 —** VNC console showing the Ubuntu boot failure.

## 5. Troubleshooting the Ubuntu disk and firmware

I first investigated whether the golden image was empty, corrupted or incompatible with the VM firmware. I inspected both the original and deployed QCOW2 images using `qemu-img` and libguestfs tools.

```bash
sudo qemu-img info /opt/images/ubuntu22.04.qcow2
sudo qemu-img info /var/lib/libvirt/images/aoife-ubuntu-srv.qcow2
sudo virt-filesystems -a /opt/images/ubuntu22.04.qcow2 --all --long -h
```

The image contained a GPT partition table, a 1 MiB BIOS boot partition, an ext4 boot partition and an LVM partition containing the Ubuntu root filesystem. The boot partition also contained Linux kernels and GRUB's `i386-pc` modules. These findings indicated that the image was not empty and was designed to support legacy BIOS booting.

I tested UEFI firmware, but the TianoCore boot manager reported that it could not find a bootable device. The EFI shell did not expose an EFI filesystem. I then restored the Ubuntu profile to legacy BIOS and applied the change.

```bash
sudo virsh dumpxml aoife-ubuntu-srv | sed -n '/<os>/,/<\/os>/p'
```

<!-- Insert screenshot of the GPT partitions or GRUB i386-pc directory here. -->

**Figure 6 —** Disk inspection showing the Ubuntu installation and BIOS boot partition.

<!-- Insert screenshot of the UEFI boot failure here. -->

**Figure 7 —** UEFI test that did not resolve the boot problem.

## 6. GRUB inspection and repair attempt

With the Ubuntu VM shut off, I used an NBD connection to inspect the deployed disk. I worked on my deployed image rather than modifying the shared golden image. The directory listing also showed a separate pre-GRUB backup of my disk.

```bash
sudo modprobe nbd max_part=16
sudo qemu-nbd --connect=/dev/nbd0 /var/lib/libvirt/images/aoife-ubuntu-srv.qcow2
sudo partprobe /dev/nbd0
sudo lsblk -f /dev/nbd0
sudo mkdir -p /mnt/aoife-boot
sudo mount /dev/nbd0p2 /mnt/aoife-boot
```

The host and guest had duplicate LVM volume group names, so I avoided activating or modifying the guest's LVM volumes from the host. I used the separate boot partition for the GRUB repair attempt.

The first GRUB installation attempt failed because the host was missing the BIOS GRUB modules. After installing the required modules, I ran:

```bash
sudo grub-install --target=i386-pc --boot-directory=/mnt/aoife-boot --recheck /dev/nbd0
```

GRUB reported that installation finished without errors. I unmounted and disconnected the disk before testing the VM again.

```bash
sudo umount /mnt/aoife-boot
sudo qemu-nbd --disconnect /dev/nbd0
```

The VM still failed to boot. Further checks included comparing the original and deployed disk, inspecting the MBR, and verifying the GPT partition table. The image comparison reported a content mismatch at offset 1048576, consistent with changes to the deployed disk. The MBR contained GRUB code and the `55 aa` boot signature. `sgdisk -v` reported no partition table problems.

The zero-filled portions of the boot sector initially appeared suspicious, but comparison with GRUB's own boot image showed that those portions were normal. Reinstalling GRUB did not resolve the actual problem.

<!-- Insert screenshot of successful grub-install output here. -->

**Figure 8 —** GRUB repair attempt completed without errors.

<!-- Insert screenshot of sgdisk verification and GRUB strings here. -->

**Figure 9 —** Valid GPT structure and evidence of GRUB boot code.

## 7. Identifying the actual disk configuration problem

I tested a SATA disk controller in place of VirtIO, but the more important issue became apparent when I compared the libvirt XML with the instructor's Terraform guide.

```bash
grep -n -A 35 'disks = ' main.tf
sudo virsh dumpxml aoife-ubuntu-srv | grep -A 8 "device='disk'"
```

The Terraform disk definition contained the source path and target bus but did not explicitly specify the disk driver format.

![Original Terraform disk configuration](images/01-disk-configuration.png)

**Figure 10 —** The original disk definition did not specify a QCOW2 driver.

The libvirt XML showed:

```xml
<driver name='qemu' type='raw'/>
<source file='/var/lib/libvirt/images/aoife-ubuntu-srv.qcow2'/>
```

![Incorrect raw disk driver](images/02-raw-driver.png)

**Figure 11 —** QEMU was configured to interpret the QCOW2 image as a raw disk.

This explained why the disk appeared valid when inspected with image-aware tools but could not boot inside the VM. QEMU was interpreting the image container itself as raw disk contents.

I also checked the corporate network, Terraform state and available golden images again following a hypervisor restart.

![Network and image verification](images/03-network-state-images.png)

**Figure 12 —** Active corporate network, existing VM resources and available golden images.

## 8. Correcting the QCOW2 driver and applying the fix

I added the following driver attribute to the shared hard disk definition inside `devices.disks` in `main.tf`:

```hcl
driver = {
  type = "qcow2"
}
```

The corrected hard disk definition was structured as follows:

```hcl
{
  driver = {
    type = "qcow2"
  }
  source = {
    file = {
      file = libvirt_volume.vm_disk[each.key].path
    }
  }
  target = {
    dev = each.value.disk_dev
    bus = each.value.disk_bus
  }
}
```

I left the cloud-init CD-ROM separate from the QCOW2 hard disk configuration. The shared definition applies the format correction to all three VM hard disks.

```bash
terraform fmt
terraform validate
terraform plan
```

The plan showed one resource to add, three to change and none to destroy. The additional resource was the Ubuntu cloud-init ISO, which needed to be recreated after the restart. The three changes were expected to update the VM definitions without replacing their existing disk volumes.

![Terraform plan summary](images/04-plan-summary.png)

**Figure 13 —** Terraform planned 1 addition, 3 changes and 0 destructions.

I applied the corrected configuration and tested Ubuntu again through VNC.

## 9. Successful Ubuntu boot

After correcting the disk format, Ubuntu successfully reached its login screen. This confirmed that the raw-versus-QCOW2 mismatch was the primary boot blocker rather than the BIOS boot partition or the presence of GRUB.

![Successful Ubuntu boot](images/05-ubuntu-boot.png)

**Figure 14 —** Ubuntu 22.04.5 LTS successfully booted to the login prompt.

Cloud-init also finished executing, but the console still showed the hostname `champlain`, referenced the `champuser` account and reported `DataSourceNone`. This indicates that the custom cloud-init configuration has not yet been successfully applied.
