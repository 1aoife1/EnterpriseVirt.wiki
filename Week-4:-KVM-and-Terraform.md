# Task 1: Prepare the KVM and Terraform environment

Before creating the Windows Server VM, verify that KVM, libvirt, Terraform, and the required Windows Server image are available.

### Dependency and image check

```bash
kvm-ok
systemctl status libvirtd --no-pager
terraform version
ls -lh /opt/images/
```

### `kvm-ok`

<img width="306" height="35" alt="image" src="https://github.com/user-attachments/assets/6ce215ab-988b-4a2f-b717-5e5653ba833b" />

### `systemctl status libvirtd --no-pager`

<img width="607" height="237" alt="image" src="https://github.com/user-attachments/assets/cefc86f5-af61-4c2c-82b0-993ce169b77e" />

### `terraform version`

<img width="507" height="85" alt="image" src="https://github.com/user-attachments/assets/b072c90c-d21e-40ff-90e0-cee3ce682e93" />

### `ls -lh /opt/images/`

<img width="436" height="43" alt="image" src="https://github.com/user-attachments/assets/27d85e28-b4bd-48a1-ab0d-fd28a3db764e" />

The Windows Server 2025 image is stored at:

```text
/opt/images/win2k25.qcow2
```

---

# Task 2: Create the Windows Server Terraform configuration

The Windows Server configuration is stored in its own Terraform directory so that it has an independent Terraform state.

```text
sys350-infra/
├── windows-server/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── terraform.tfvars
```

### `variables.tf`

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

### `main.tf`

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

### `outputs.tf`

```hcl
output "vm_name" {
  value = "${var.student_name}-${var.vm_name}"
}

output "vnc_display" {
  value = "virsh vncdisplay ${var.student_name}-${var.vm_name}"
}
```

### `terraform.tfvars`

```hcl
student_name = "aoife"
image_path   = "/opt/images/win2k25.qcow2"
cpu_cores    = 4
ram_size     = 2097152
vm_name      = "dc1"
```

The `student_name` variable creates a student-specific name for the VM and copied QCOW2 image.

---

# Task 3: Initialize and validate the Terraform configuration

Before applying the configuration, Terraform must be initialized and validated.

### Key Commands

```bash
terraform fmt
terraform init
terraform validate
terraform plan
```

### `terraform fmt`

<img width="312" height="19" alt="image" src="https://github.com/user-attachments/assets/3255e865-790f-48e9-a8f6-4cf941f6aee6" />

### `terraform init`

<img width="442" height="185" alt="image" src="https://github.com/user-attachments/assets/df0a6fc8-a3fc-4f24-a78c-19715da890ad" />

### `terraform validate`

[INSERT SCREENSHOT]

### `terraform plan`

<img width="382" height="51" alt="image" src="https://github.com/user-attachments/assets/4b0a2326-a002-420e-b817-c1dfe68c6448" />
The configuration successfully passed formatting, validation, and planning.

---

# Task 4: Apply the Windows Server configuration

Apply the Terraform configuration to create the Windows Server VM.

### `terraform apply`

```bash
terraform apply
```

<img width="610" height="313" alt="image" src="https://github.com/user-attachments/assets/fa9f3b9f-37dd-49a1-8f37-20f4541d3c70" />

Terraform created the Windows Server VM:

```text
aoife-dc1
```

The VM uses a copied version of the Windows Server 2025 QCOW2 image.

---

# Task 5: Verify the Windows Server VM

After applying the configuration, the VM can be inspected with `virsh`.

### Check the VM IP address

```bash
virsh domifaddr aoife-dc1
```

<img width="418" height="53" alt="image" src="https://github.com/user-attachments/assets/e0d9cc10-9d70-4f33-b057-ca72bb56b3d9" />
The VM received:

```text
192.168.122.8
```

### Verify the VM state

```bash
virsh list --all
```

<img width="362" height="59" alt="image" src="https://github.com/user-attachments/assets/498d8932-42e8-45e4-80eb-9a378443d8b1" />

The Windows Server VM appears as running.

### Verify the display configuration

```bash
virsh dumpxml aoife-dc1 | grep -A8 "<graphics"
```

<img width="543" height="118" alt="image" src="https://github.com/user-attachments/assets/f48cf698-59c1-495d-ab87-8950645ad858" />

The output shows:

```text
<graphics type='spice' port='5900' autoport='yes' listen='0.0.0.0'>
```

This confirms that the VM uses SPICE graphics.

### Verify the copied QCOW2 image

```bash
ls -lh /var/lib/libvirt/images/
```

<img width="434" height="56" alt="image" src="https://github.com/user-attachments/assets/3cf845e0-35ed-40d5-9447-c82faafd076d" />

The student-specific copied image is stored in the libvirt image directory.

### Verify the original course image

```bash
ls -lh /opt/images/win2k25.qcow2
```

<img width="457" height="35" alt="image" src="https://github.com/user-attachments/assets/05c5c89a-a40b-4f7f-8208-732af3d2e6e2" />

The original image remains in `/opt/images/`.

---

# Task 6: Troubleshoot VM display access

The VM is configured for SPICE rather than VNC.

An attempt to retrieve a VNC display was made:

```bash
virsh vncdisplay aoife-dc1
```

<img width="399" height="46" alt="image" src="https://github.com/user-attachments/assets/b074f4ad-ca4f-4b95-9e17-c12870ab4eb1" />

The command failed because the VM does not have a VNC graphics port configured.

The SPICE configuration was confirmed with:

```bash
virsh dumpxml aoife-dc1 | grep -A8 "<graphics"
```

```text
<graphics type='spice' port='5900' autoport='yes' listen='0.0.0.0'>
```

---

# Task 7: Verify SPICE connectivity

The Linux host was being accessed through a non-graphical SSH session, so the SPICE viewer could not be launched directly from the terminal.

### Check for `remote-viewer`

```bash
which remote-viewer
```

No output was returned, indicating that `remote-viewer` was not installed on the Linux host.

### Check the SPICE port

```bash
sudo ss -lntp | grep 5900
```

<img width="534" height="33" alt="image" src="https://github.com/user-attachments/assets/4023e1b5-2c6b-4d09-a615-d384a87e4d4f" />

The SPICE service was listening on port `5900`.

### Check the Linux host IP

```bash
hostname -I
```

<img width="480" height="31" alt="image" src="https://github.com/user-attachments/assets/e51b3f86-c43b-44b7-8bf1-9822b2851ea9" />

The relevant host IP address was:

```text
192.168.3.208
```

### Test connectivity from Windows

```powershell
Test-NetConnection 192.168.3.208 -Port 5900
```

<img width="336" height="178" alt="image" src="https://github.com/user-attachments/assets/2ac64d80-f4cb-4199-8a6c-2140a7a1be06" />

The result showed:

```text
TcpTestSucceeded : True
```

This confirmed that the Windows workstation could reach the SPICE service.

---

# Task 8: Access the Windows Server through SPICE

Because the Linux host did not have a graphical display available through the SSH session, Remote Viewer was used from the Windows workstation.

The SPICE connection was opened using:

```text
spice://192.168.3.208:5900
```

<img width="624" height="366" alt="image" src="https://github.com/user-attachments/assets/e164cfcd-3ac6-44ef-b315-91f047ccfc5b" />

The Windows Server graphical console successfully opened through SPICE.

The assignment credentials were used to log in:

```text
Username: Administrator
Password: ChamplainWaze!
```

---

# Task 9: Verify the Windows Server VM

The VM was verified from the Linux host using `virsh`.

### Check the VM state

```bash
virsh list --all
```

<img width="345" height="52" alt="image" src="https://github.com/user-attachments/assets/2b370120-b96d-4084-b8f2-78040d33baeb" />

The `aoife-dc1` VM was shown as running.

### Check the VM IP address

```bash
virsh domifaddr aoife-dc1
```

<img width="428" height="50" alt="image" src="https://github.com/user-attachments/assets/aae49a3a-6f94-48d8-b178-9d59b0726ba0" />

The VM was assigned:

```text
192.168.122.8
```

### Verify the SPICE configuration

```bash
virsh dumpxml aoife-dc1 | grep -A8 "<graphics"
```

<img width="485" height="108" alt="image" src="https://github.com/user-attachments/assets/295566f7-19b6-48d3-9e22-023f67d3202e" />

The VM is configured to use SPICE on port `5900`.

---

# Task 10: Verify Terraform outputs

The configuration contains outputs for the VM name and VNC display command.

After creating `outputs.tf`, the configuration was applied again:

```bash
terraform apply
```

<img width="570" height="272" alt="image" src="https://github.com/user-attachments/assets/7dbca09e-fd71-4c5e-96fe-a5635a9afe00" />

The configured outputs were displayed successfully.

<img width="331" height="41" alt="image" src="https://github.com/user-attachments/assets/be72e3b8-ad89-4b7f-a620-bc6d62dbb1f7" />

The VM name output is:

```text
aoife-dc1
```

The `vnc_display` output provides the required `virsh vncdisplay` command. The VM itself uses SPICE, as confirmed by the domain XML.

---

# Task 11: Verify the copied QCOW2 image

Terraform uses `terraform_data` to copy the course-provided QCOW2 image into the libvirt image directory.

### Check the copied image

```bash
ls -lh /var/lib/libvirt/images/
```

<img width="459" height="54" alt="image" src="https://github.com/user-attachments/assets/feb2d1a8-6e45-4bbb-b0e5-e5c29a5e8e48" />

The copied image is:

```text
aoife-dc1.qcow2
```

### Check the original image

```bash
ls -lh /opt/images/win2k25.qcow2
```

<img width="464" height="36" alt="image" src="https://github.com/user-attachments/assets/ab31849e-98f7-4720-a011-53147f0c37c1" />

The original image remains in `/opt/images/`, while Terraform uses the copied image for the VM.

---

# Task 12: Destroy the Windows Server resources

Terraform can remove the Windows Server VM and the copied QCOW2 image.

### `terraform destroy`

```bash
terraform destroy
```

<img width="604" height="188" alt="image" src="https://github.com/user-attachments/assets/682800c3-c964-40af-8b4d-88721e584372" />

<img width="612" height="195" alt="image" src="https://github.com/user-attachments/assets/fe20f15b-d096-4953-8381-9bda2537f54a" />

The destroy operation removes the Terraform-managed VM. The `terraform_data.disk` destroy provisioner removes the student-specific copied QCOW2 image.


---

# Task 13: GitHub repository

The Windows Server Terraform configuration is stored in the `sys350-infra` repository.

```text
windows-server/
├── main.tf
├── variables.tf
├── outputs.tf
└── terraform.tfvars
```

The `.gitignore` excludes Terraform-generated files while keeping the required Terraform configuration and `terraform.tfvars`.

### Check Git status

```bash
git status
```

### Add the configuration

```bash
git add .
```

### Commit the configuration

```bash
git commit -m "Add Windows Server Terraform configuration"
```


### Push the repository

```bash
git push
```

<img width="613" height="196" alt="image" src="https://github.com/user-attachments/assets/7f4a67fb-269d-4c5c-92ca-b4a3ab54495e" />

The Windows Server portion of the Terraform assignment is documented in the `sys350-infra` repository.
