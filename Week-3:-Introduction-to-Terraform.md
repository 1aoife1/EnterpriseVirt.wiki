# Task 1: Create and apply Terraform configuration

Terraform follows a consistent three-step workflow that you will use for every resource you manage:

## 1. Plan

* Read the configuration files

* Compare desired state to current state

* Show what will be created, modified, or destroyed

* No changes are made

## 2. Apply

* Execute the plan

* Create, modify, or destroy resources

* Update the state file

* Report any errors

## 3. Destroy

* Remove all managed resources

* Clean up the state file

* Use for teardown or disaster recovery

* The opposite of apply


***


First, ensure that terraform and other dependencies needed for this assignment are installed.

### Dependency check:

<img width="509" height="146" alt="image" src="https://github.com/user-attachments/assets/46befd77-482a-4364-95c9-1194aaed5f79" />

Then, you must create a file called terraform.tfvars. This file will define port assignments and other user-specific details. This file should be listed in .gitignore with 

## .gitignore:
```
.terraform/
terraform.tfstate
terraform.tfstate.backup
terraform.tfstate.*.backup
*.tfvars
!example.tfvars
crash.log
override.tf
override.tf.json
*_override.tf
*_override.tf.json
```
* ## terraform.tfvars

<img width="327" height="138" alt="image" src="https://github.com/user-attachments/assets/aab4df95-ece0-485d-9cbf-fdb8cc4f630a" />

***


### Config syntax for main-libvert.tf: 
```

variable "student_name" {
  type        = string
  description = "Your student identifier"

  validation {
    condition     = can(regex("^[a-z]{2,10}$", var.student_name))
    error_message = "Student name must be 2-10 lowercase letters."
  }
}

variable "network_bridge" {
  type        = string
  description = "Unique libvirt bridge for this student"
}

variable "network_address" {
  type        = string
  description = "Gateway address for the student's libvirt network"
}

variable "dhcp_start" {
  type        = string
  description = "DHCP starting address"
}

variable "dhcp_end" {
  type        = string
  description = "DHCP ending address"
}

variable "pool_path" {
  type        = string
  description = "Unique storage directory for the student's libvirt pool"
}

variable "vm_memory" {
  description = "VM memory in KiB"
  type        = number
  default     = 1048576
}

variable "vm_vcpu" {
  description = "Number of virtual CPUs"
  type        = number
  default     = 4
}

resource "libvirt_network" "lan" {
  name      = "${var.student_name}-lan"
  autostart = true

  bridge = {
    name = var.network_bridge
  }

  forward = {
    mode = "nat"
  }

  ips = [
    {
      address = var.network_address
      prefix  = 24
      family  = "ipv4"

      dhcp = {
        ranges = [
          {
            start = var.dhcp_start
            end   = var.dhcp_end
          }
        ]
      }
    }
  ]
}

resource "libvirt_pool" "default" {
  name = "${var.student_name}-default"
  type = "dir"

  target = {
    path = var.pool_path

    permissions = {
      owner = 64055
      group = 64055
      mode  = "0750"
    }
  }
}

resource "libvirt_volume" "ubuntu_base" {
  name = "${var.student_name}-ubuntu-base.qcow2"
  pool = libvirt_pool.default.name

  target = {
    format = {
      type = "qcow2"
    }
  }

  create = {
    content = {
      url = "https://cloud-images.ubuntu.com/noble/current/noble-server-cloudimg-amd64.img"
    }
  }

  depends_on = [libvirt_pool.default]
}

resource "libvirt_volume" "ubuntu_disk" {
  name     = "${var.student_name}-ubuntu-server.qcow2"
  pool     = libvirt_pool.default.name
  capacity = 42949672960

  target = {
    format = {
      type = "qcow2"
    }
  }

  backing_store = {
    path = libvirt_volume.ubuntu_base.path

    format = {
      type = "qcow2"
    }
  }
}

resource "libvirt_domain" "ubuntu_server" {
  name   = "${var.student_name}-ubuntu-server"
  memory = var.vm_memory
  vcpu   = var.vm_vcpu
  type   = "kvm"

  os = {
    type         = "hvm"
    type_arch    = "x86_64"
    type_machine = "q35"
  }

  devices = {
    disks = [
      {
        source = {
          volume = {
            pool   = libvirt_pool.default.name
            volume = libvirt_volume.ubuntu_disk.name
          }
        }

        target = {
          bus  = "virtio"
          dev = "vda"
        }

        driver = {
          type = "qcow2"
        }
      }
    ]

    interfaces = [
      {
        type  = "network"
        model = {
          type = "virtio"
        }

        source = {
          network = {
            network = libvirt_network.lan.name
          }
        }
      }
    ]

    graphics = [
      {
        vnc = {
          auto_port = true
          listen    = "127.0.0.1"
        }
      }
    ]
  }

  running = true
}

output "network_address" {
  value = "Network '${libvirt_network.lan.name}' CIDR: 192.168.101.0/24, Gateway: ${var.network_address}"
}

output "vm_name" {
  value = libvirt_domain.ubuntu_server.name
}
```
* ### Config syntax for main.tf:

```
terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0"
    }

    libvirt = {
      source  = "dmacvicar/libvirt"
      version = "~> 0.9"
    }
  }
}

provider "docker" {}

provider "libvirt" {
  uri = "qemu:///system"
}

variable "student_name" {
  type        = string
  description = "Your student identifier"

  validation {
    condition     = can(regex("^[a-z]{2,10}$", var.student_name))
    error_message = "Student name must be 2-10 lowercase letters."
  }
}

variable "host_port" {
  type        = number
  description = "Port on the host (coordinate with your partner)"
  default     = 8080
}

resource "docker_image" "nginx" {
  name = "nginx:latest"
}

resource "docker_network" "lan" {
  name = "${var.student_name}-sys350-lan"
}

resource "docker_volume" "web_data" {
  name = "${var.student_name}-nginx-html"
}

resource "docker_container" "web_server" {
  name  = "${var.student_name}-web-server"
  image = docker_image.nginx.image_id

  ports {
    internal = 80
    external = var.host_port
  }

  networks_advanced {
    name = docker_network.lan.name
  }

  volumes {
    volume_name    = docker_volume.web_data.name
    container_path = "/usr/share/nginx/html"
    read_only      = false
  }
}

output "container_ip" {
  value = docker_container.web_server.network_data[0].ip_address
}
```


***


Next, run these commands before applying your configuration to avoid conflicts:

```
# Check what already exists on the server
terraform state list

# Preview changes (look for name collisions)
terraform plan

# Check Docker containers (manual inspection)
docker ps -a

# Check libvirt VMs (manual inspection)
virsh list --all
```
* ### terraform state list:

<img width="362" height="65" alt="image" src="https://github.com/user-attachments/assets/e6ef3601-e5e0-4f2a-b18e-c0c474eed37f" />

* ### terraform plan:

<img width="625" height="298" alt="image" src="https://github.com/user-attachments/assets/3e610e51-5808-45e4-9c3d-0bab63b5b770" />

* ### docker ps -a:

<img width="614" height="55" alt="image" src="https://github.com/user-attachments/assets/252b9397-e556-46e8-82e7-c9b3f1af9e87" />

(My partner's containers are visible)

* ### virsh list --all

<img width="285" height="59" alt="image" src="https://github.com/user-attachments/assets/a6577442-41fd-4cfa-a4e2-4f6f7b3588d6" />

(My partner's VM is visible)


***

# Task 2: Verify correct Terraform application

Key Commands:

```
# Initialize the working directory (download providers)
terraform init

# Preview changes without applying them
terraform plan

# Apply the changes (creates/modifies/destroys resources)
terraform apply

# Destroy all managed resources
terraform destroy

# Show the current state
terraform show

# List all resources in the state
terraform state list
```

After applying the terraform plan, you can see the ubuntu server running using
`virsh list --all`

<img width="617" height="305" alt="image" src="https://github.com/user-attachments/assets/2c87e60f-205c-4383-812d-c035d186d6ee" />

Then, verify the network creation with `virsh net-list` and ` virsh net-dumpxml (name)-lan`:

* ### virsh net-list

<img width="292" height="91" alt="image" src="https://github.com/user-attachments/assets/200a941e-414c-4bfb-a0a9-c29bdc3a0e83" />

* ### virsh net-dumpxml aoife-lan

<img width="373" height="183" alt="image" src="https://github.com/user-attachments/assets/691864b4-6698-463b-9f64-4bdf4d8de58e" />

Proceed by verifying the storage pool with `virsh pool-list --all` and `virsh pool-dumpxml aoife-default`

* ### virsh pool-list --all

<img width="272" height="74" alt="image" src="https://github.com/user-attachments/assets/b09a9804-a1aa-490a-8117-db20782f39fd" />

* ### virsh pool-dumpxml aoife-default

<img width="394" height="189" alt="image" src="https://github.com/user-attachments/assets/8ba77fa6-f39f-4516-a0b6-5e2a78655052" />

Finally, verify terraform state with `terraform state list`

<img width="311" height="113" alt="image" src="https://github.com/user-attachments/assets/0e1f22c9-e2e9-4897-883d-940335c9432f" />

Optional: You can view further details about the active VM with `virsh dominfo (name)-ubuntu-server`

<img width="370" height="177" alt="image" src="https://github.com/user-attachments/assets/ac4fcedb-767c-4810-8281-5f00f5917de1" />

Finally, Initialize git, add gitignore and commit like so:

<img width="461" height="237" alt="image" src="https://github.com/user-attachments/assets/b4035158-a99b-4b66-84b4-9dbc3cec41e1" />




