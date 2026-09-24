# Task 1: Prepare the KVM and Terraform environment

Before creating the Windows Server VM, verify that KVM, libvirt, Terraform, and the required Windows Server image are available.

### Dependency and image check:

```bash
kvm-ok
systemctl status libvirtd --no-pager
terraform version
ls -lh /opt/images/
```

* ### kvm-ok

[INSERT SCREENSHOT]

* ### systemctl status libvirtd --no-pager

[INSERT SCREENSHOT]

* ### terraform version

[INSERT SCREENSHOT]

* ### ls -lh /opt/images/

[INSERT SCREENSHOT]

The Windows Server 2025 image used for this lab is stored at:

```text
/opt/images/win2k25.qcow2
```

The Windows 11 image was not downloaded during this portion of the lab because there was insufficient disk space. The partial download was removed so that the Windows Server configuration could be completed.

---

# Task 2: Create the Windows Server Terraform configuration

The Windows Server configuration is stored in its own Terraform directory so that it has an independent Terraform state.

The directory structure is:

```text
sys350-infra/
├── windows-server/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── terraform.tfvars
```

### Config syntax for variables.tf:

```hcl
variable "student_name" {
  type        = string
  description = "Your student identifier (e.g., jsmith, mgarcia)"

  validation {
    condition     = can(regex("^[a-z]{2,10}$", var.student_name))
    error_message = "Student name must be 2-10 lowercase letters."
  }
}

variable "cpu_cores" {
  description = "Number of CPU cores"
  type        = number
  default     = 4
}

variable "ram_size" {
  description = "RAM in KiB (2097152 = 2 GB)"
  type        = number
  default     = 2097152
}

variable "image_path" {
  description = "URL or path to the qcow2 base image"
  type        = string
  default     = "/opt/images/win2k25.qcow2"
}

variable "vm_name" {
  description = "Name of the virtual machine"
  type        = string
  default     = "dc1"
}
```

### Config syntax for main.tf:

```hcl
terraform {
  required_providers {
    libvirt = {
      source  = "dmacvicar/libvirt"
      version = "~> 0.9"
    }
  }
}

provider "libvirt" {
  uri = "qemu:///system"
}

resource "terraform_data" "disk" {
  input = {
    name  = "${var.student_name}-${var.vm_name}"
    image = var.image_path
  }

  provisioner "local-exec" {
    command = "sudo cp ${var.image_path} /var/lib/libvirt/images/${var.student_name}-${var.vm_name}.qcow2"
  }

  provisioner "local-exec" {
    when    = destroy
    command = "sudo rm -f /var/lib/libvirt/images/${self.input.name}.qcow2"
  }
}

resource "libvirt_domain" "windows_server" {
  name        = "${var.student_name}-${var.vm_name}"
  memory      = var.ram_size
  memory_unit = "KiB"
  vcpu        = var.cpu_cores
  type        = "kvm"
  autostart   = true

  cpu = {
    mode = "host-passthrough"
  }

  os = {
    type         = "hvm"
    type_arch    = "x86_64"
    type_machine = "q35"
    boot_devices = [{ dev = "hd" }]
  }

  features = {
    acpi = true
    apic = {}
  }

  devices = {
    disks = [
      {
        source = {
          file = {
            file = "/var/lib/libvirt/images/${var.student_name}-${var.vm_name}.qcow2"
          }
        }

        driver = {
          type = "qcow2"
        }

        target = {
          dev = "sda"
          bus = "sata"
        }
      }
    ]

    interfaces = [
      {
        source = {
          network = {
            network = "default"
          }
        }

        model = {
          type = "e1000e"
        }
      }
    ]

    graphics = [
      {
        spice = {
          auto_port = true
          listen    = "0.0.0.0"
        }
      }
    ]

    serials = [
      {
        type = "pty"
      }
    ]

    consoles = [
      {
        type = "pty"

        target = {
          type = "serial"
          port = 0
        }
      }
    ]
  }

  depends_on = [
    terraform_data.disk
  ]
}
```

### Config syntax for outputs.tf:

```hcl
output "vm_name" {
  value = "${var.student_name}-${var.vm_name}"
}

output "vnc_display" {
  value = "virsh vncdisplay ${var.student_name}-${var.vm_name}"
}
```

### Config syntax for terraform.tfvars:

```hcl
student_name = "aoife"
image_path   = "/opt/images/win2k25.qcow2"
cpu_cores    = 4
ram_size     = 2097152
vm_name      = "dc1"
```

The `student_name` variable creates a student-specific prefix for the VM and copied QCOW2 image.

---

# Task 3: Initialize and validate the Terraform configuration

Before applying the configuration, Terraform must be initialized and the configuration validated.

### Key Commands:

```bash
# Format the Terraform configuration
terraform fmt

# Initialize the working directory and download the required provider
terraform init

# Validate the Terraform configuration
terraform validate

# Preview the resources that Terraform will create
terraform plan
```

* ### terraform fmt

[INSERT SCREENSHOT]

* ### terraform init

[INSERT SCREENSHOT]

* ### terraform validate

[INSERT SCREENSHOT]

* ### terraform plan

[INSERT SCREENSHOT]

The Terraform configuration successfully passed formatting, validation, and planning.

---

# Task 4: Apply the Windows Server configuration

Apply the Terraform configuration to create the Windows Server VM.

### terraform apply:

```bash
terraform apply
```

[INSERT SCREENSHOT OF SUCCESSFUL APPLY]

Terraform successfully created the Windows Server VM.

The VM name is:

```text
aoife-dc1
```

The VM uses the Windows Server 2025 QCOW2 image copied into the libvirt image directory.

---

# Task 5: Verify the Windows Server VM

After applying the Terraform configuration, the VM can be inspected using `virsh`.

### Check the VM IP address:

```bash
virsh domifaddr aoife-dc1
```

[INSERT SCREENSHOT]

The VM received the IP address:

```text
192.168.122.8
```

The VM uses libvirt's default NAT network.

### Verify the VM state:

```bash
virsh list --all
```

[INSERT SCREENSHOT]

The Windows Server VM appears as running.

### Verify the VM's display configuration:

```bash
virsh dumpxml aoife-dc1 | grep -A8 "<graphics"
```

[INSERT SCREENSHOT]

The output shows:

```text
<graphics type='spice' port='5900' autoport='yes' listen='0.0.0.0'>
```

This confirms that the VM is configured to use SPICE graphics.

### Verify the copied QCOW2 image:

```bash
ls -lh /var/lib/libvirt/images/
```

[INSERT SCREENSHOT]

Terraform copied the Windows Server image into the libvirt image directory using the student-specific VM name.

### Verify the original course image:

```bash
ls -lh /opt/images/win2k25.qcow2
```

[INSERT SCREENSHOT]

The original Windows Server image remains stored in `/opt/images/`.

---

# Task 6: Troubleshoot VM display access

The Terraform configuration uses SPICE rather than VNC.

An attempt was made to use:

```bash
virsh vncdisplay aoife-dc1
```

[INSERT SCREENSHOT]

The command failed to return a VNC display because the VM is configured with SPICE graphics.

The SPICE configuration was confirmed with:

```bash
virsh dumpxml aoife-dc1 | grep -A8 "<graphics"
```

The result showed:

```text
<graphics type='spice' port='5900' autoport='yes' listen='0.0.0.0'>
```

---

# Task 7: Verify SPICE connectivity

The Windows Server VM was configured to use SPICE for graphical access. Since the Linux host was being accessed through a non-graphical SSH session, the SPICE viewer could not be launched directly from the terminal.

First, check whether `remote-viewer` is installed:

```bash
which remote-viewer
```

No output was returned, indicating that `remote-viewer` was not installed on the Linux host.

The SPICE port was then checked with:

```bash
sudo ss -lntp | grep 5900
```

[INSERT SCREENSHOT]

The command showed that the SPICE service was listening on port `5900`.

The IP addresses of the Linux host were checked with:

```bash
hostname -I
```

[INSERT SCREENSHOT]

The relevant host IP address was:

```text
192.168.3.208
```

The Windows workstation was then used to test connectivity to the SPICE port:

```powershell
Test-NetConnection 192.168.3.208 -Port 5900
```

[INSERT SCREENSHOT]

The result showed:

```text
TcpTestSucceeded : True
```

This confirmed that the Windows workstation could reach the SPICE service running on the Linux host.

---

# Task 8: Access the Windows Server through SPICE

Because the Linux host did not have a graphical display available through the SSH session, the SPICE graphical console was accessed from the Windows workstation instead.

Remote Viewer was installed on the Windows workstation.

The SPICE connection was opened using:

```text
spice://192.168.3.208:5900
```

[INSERT SCREENSHOT OF REMOTE VIEWER]

The Windows Server graphical console successfully opened through SPICE.

The Windows Server credentials provided by the assignment were used to log in:

```text
Username: Administrator
Password: ChamplainWaze!
```

[INSERT SCREENSHOT OF WINDOWS SERVER]

The successful connection confirmed that the Windows Server VM was running and accessible through its SPICE graphical console.

---

# Task 9: Verify the Windows Server VM

After successfully accessing the Windows Server, the VM was verified from the Linux host using `virsh`.

### Check the VM state:

```bash
virsh list --all
```

[INSERT SCREENSHOT]

The `aoife-dc1` VM was shown as running.

### Check the VM IP address:

```bash
virsh domifaddr aoife-dc1
```

[INSERT SCREENSHOT]

The VM was assigned:

```text
192.168.122.8
```

The address is on libvirt's default NAT network.

### Verify the SPICE configuration:

```bash
virsh dumpxml aoife-dc1 | grep -A8 "<graphics"
```

[INSERT SCREENSHOT]

The output showed:

```text
<graphics type='spice' port='5900' autoport='yes' listen='0.0.0.0'>
```

This confirms that the VM is using SPICE rather than VNC.

An attempt was also made to retrieve a VNC display:

```bash
virsh vncdisplay aoife-dc1
```

The command returned an error indicating that a VNC port could not be obtained. This was expected because the VM's graphics configuration uses SPICE.

---

# Task 10: Verify Terraform outputs

The Terraform configuration contains outputs for the VM name and the VNC display command required by the assignment.

The configuration was applied again after creating `outputs.tf`:

```bash
terraform apply
```

[INSERT SCREENSHOT OF SUCCESSFUL APPLY]

Terraform successfully displayed the configured outputs.

The outputs can also be viewed directly with:

```bash
terraform output
```

[INSERT SCREENSHOT]

The VM name output identifies the student-specific VM:

```text
aoife-dc1
```

The `vnc_display` output displays the required `virsh vncdisplay` command.

Although the assignment requires this output, the actual VM graphical configuration uses SPICE, as confirmed by `virsh dumpxml`.

---

# Task 11: Verify the copied QCOW2 image

Terraform uses a `terraform_data` resource to copy the original Windows Server QCOW2 image into the libvirt image directory.

The copied image can be checked with:

```bash
ls -lh /var/lib/libvirt/images/
```

[INSERT SCREENSHOT]

The student-specific copied image should appear as:

```text
aoife-dc1.qcow2
```

The original course image can be checked with:

```bash
ls -lh /opt/images/win2k25.qcow2
```

[INSERT SCREENSHOT]

The original image remains in `/opt/images/`.

This demonstrates that Terraform uses a copy of the course-provided image rather than modifying the original file.

---

# Task 12: Destroy the Windows Server resources

Terraform can remove the Windows Server VM and the copied QCOW2 image using the destroy operation.

### terraform destroy:

```bash
terraform destroy
```

[INSERT SCREENSHOT OF SUCCESSFUL DESTROY]

The destroy operation removes the Terraform-managed Windows Server VM.

The `terraform_data.disk` destroy provisioner also removes the student-specific copied QCOW2 image from the libvirt image directory.

### Verify the VM was removed:

```bash
virsh list --all
```

[INSERT SCREENSHOT]

The `aoife-dc1` VM should no longer be running.

### Verify the copied disk was removed:

```bash
ls -lh /var/lib/libvirt/images/
```

[INSERT SCREENSHOT]

The `aoife-dc1.qcow2` copied image should no longer be present.

### Verify the original image remains:

```bash
ls -lh /opt/images/win2k25.qcow2
```

[INSERT SCREENSHOT]

The original Windows Server 2025 image remains in `/opt/images/` because the Terraform destroy provisioner only removes the copied image.

---

# Task 13: GitHub repository

The Windows Server Terraform configuration is stored under the `sys350-infra` repository.

The Windows Server directory contains:

```text
windows-server/
├── main.tf
├── variables.tf
├── outputs.tf
└── terraform.tfvars
```

The `.gitignore` excludes Terraform-generated files while keeping the Terraform configuration and `terraform.tfvars` available for the assignment.

### Check Git status:

```bash
git status
```

[INSERT SCREENSHOT]

### Add the configuration:

```bash
git add .
```

### Commit the configuration:

```bash
git commit -m "Add Windows Server Terraform configuration"
```

[INSERT SCREENSHOT]

### Push the repository:

```bash
git push
```

[INSERT SCREENSHOT]

The Windows Server Terraform configuration is now documented and prepared for submission as part of the `sys350-infra` repository.
