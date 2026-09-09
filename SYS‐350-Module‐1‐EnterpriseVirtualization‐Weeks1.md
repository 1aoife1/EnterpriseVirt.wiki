# Task: 
## Create and Document KVM VM, Create a KVM virtual machine with virt-install and capture screenshots showing the VM is operational.

## Initial check:

`### _lsmod | grep kvm_`

###  _`grep -E 'vmx|svm' /proc/cpuinfo | head -5`_


These commands check if the KVM modules are loaded and check the processor's virtualization support.

The next step is to sudo apt update, and install qemu dependencies, libvirt-clients, some other utils, and cockpit.

`_sudo apt install -y qemu-system-x86 libvirt-daemon-system libvirt-clients_`
`_bridge-utils virtinst virt-manager cockpit cockpit-machines_`

Then, you must add your signed in user to the libvirt group, enable the service and verify.

###  Add user to libvirt 
`_sudo usermod -aG libvirt $USER_`
`_sudo usermod -aG kvm $USER_`
###  enable libvirtd service
`_sudo systemctl enable -now libvirtd_`
### Verify installation
`_virsh list -all_`


To create a new virtual machine, one must use the correct syntax when specifying system requirements for said machine. It goes as below;

`virt-install \`
`-name vm-name \`
`-ram 2048 \`
`-vcpus 2 \`
`-disk path=/var/lib/libvirt/images/vm-name.qcow2,size=20 \`
`-cdrom /path/to/install.iso \`
`-os-variant ubuntu22.04 \`
`-network bridge=virbr0 \`
`-graphics vnc,listen=0.0.0.0 \`
`-boot uefi`

The ubuntu server iso and file configuration that we used for this lab was:

ISO:

(wget -P /var/lib/libvirt/images/ \)
`https://releases.ubuntu.com/22.04/ubuntu-22.04.5-live-server-amd64.iso`

Config:

`virt-install \`
`-name ubuntu-server \`
`-ram 4096 \`
`-vcpus 4 \`
`-disk path=/var/lib/libvirt/images/ubuntu-server.qcow2,size=40,format=qcow2 \`
`-cdrom /var/lib/libvirt/images/ubuntu-22.04.5-live-server-amd64.iso \`
`-os-variant ubuntu22.04 \`
`-network bridge=virbr0 \`
`-graphics vnc,listen=127.0.0.1,port=-1 \`
`-boot uefi`

## Proof of installation:

<img width="193" height="54" alt="image" src="https://github.com/user-attachments/assets/534d706f-009e-4bb4-bb0c-80f0786291c1" />

### Stop, start commands:

<img width="280" height="53" alt="image" src="https://github.com/user-attachments/assets/fb2214f9-5b28-432d-a473-3ff7d7768e93" />

### Suspend, resume commands:

<img width="256" height="57" alt="image" src="https://github.com/user-attachments/assets/534d018d-830b-4f9d-bab7-5c567f2cb675" />

## Snapshot creation and Management

<img width="315" height="48" alt="image" src="https://github.com/user-attachments/assets/750bd18e-982a-414b-a891-cbf50325cad3" />

This command creates a snapshot and a description for said snapshot

<img width="266" height="43" alt="image" src="https://github.com/user-attachments/assets/4849fc10-4cae-42b8-9538-8169e0f9a1d1" />

This command lists all snapshots for a VM

<img width="399" height="27" alt="image" src="https://github.com/user-attachments/assets/327f0856-fc8b-4462-ad4d-82d6460dc684" />

This command reverts a VM to a previous snapshot.

# Docker Configuration

Install Docker with 

`sudo apt install docker.io docker-compose-v2`

pull an image from a registry with

`docker pull nginx:latest`

Run a web server container with

`docker run -d \`
`-name web-server \`
`-p 8080:80 \`
`-v /data/nginx/html:/usr/share/nginx/html:ro \`
`nginx:latest`

List of other useful docker commands:

<img width="378" height="376" alt="image" src="https://github.com/user-attachments/assets/056c738d-a2d4-4dac-8eec-31a8350c5310" />


## YML file and container creation

### YML: 

<img width="309" height="299" alt="image" src="https://github.com/user-attachments/assets/3007e521-8ed8-4634-ae3b-d2b6aad2d0bf" />

### Web server Creation / Deletion :
<img width="709" height="28" alt="image" src="https://github.com/user-attachments/assets/2ad12bd8-8604-43bd-ac58-204c9d147a2e" /> 
<img width="262" height="25" alt="image" src="https://github.com/user-attachments/assets/71e4150e-b808-4dd8-b158-d02c5b519fc7" />
<img width="266" height="24" alt="image" src="https://github.com/user-attachments/assets/964f30ca-df90-4458-b73d-3057ba649579" />


### `sudo docker compose up -d`
Use this command to create your docker containers

Proof:
<img width="309" height="63" alt="image" src="https://github.com/user-attachments/assets/cd1d1705-67ce-45b4-b29f-c264d4ea1274" />

## Docker snapshot creation

Save your container image to a tar file with this command


`docker save myimage:latest | gzip > backups/myimage-latest.tar.gz`

Restore a saved image with this command


`docker load < backups/myimage-latest.tar.gz`