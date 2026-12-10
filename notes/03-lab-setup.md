# Lab setup: virtual machines and Vagrant

I need more than one Linux machine, and I need to be able to break them. A virtual machine (VM) is a computer made of software, running on my laptop. I can snapshot it, clone it, and delete it.

## Two kinds of hypervisor

The hypervisor is the program that runs the VMs.

**Type 1** sits directly on the bare metal server. The VMs are the only operating systems a user sees. This is what data centers use.

**Type 2** sits on top of an operating system I already have. My laptop runs Windows, macOS, or Linux, and VirtualBox runs inside it, and the VMs run inside VirtualBox. This is the kind I use for learning.

```text
Type 2, which is my lab:

  [ VM ] [ VM ] [ VM ]
  [ Hypervisor: VirtualBox ]
  [ My laptop's operating system ]
  [ Physical laptop ]
```

## VirtualBox is my default choice for this lab

I compared the two desktop products the material walks through:

| | VirtualBox | VMware Workstation / Player |
| --- | --- | --- |
| Cost for learning | Free and open source | Workstation is commercial. Player is free with limits |
| Where it installs | Windows, Linux, macOS | Workstation on Windows and Linux. Fusion on Mac |
| Several VMs at once | Yes | Player runs one VM at a time |
| Snapshots and clones | Yes | Player has no snapshots |

VirtualBox’s published minimum is small (an x86 CPU, about 512 MB of RAM, about 30 MB of disk for the program itself). That minimum is for VirtualBox, not for a comfortable lab. I aim for a dual-core or quad-core CPU, 4 GB of RAM or more, and plenty of disk, on the order of 100 GB free if I will keep several machines. Each VM needs its own RAM and disk out of that pool.

I download VirtualBox from the project’s own site, then I either create a VM and install Linux, or I import a ready-made image. OSBoxes is one place the material points to for pre-built images.

## Host and guest

Words I refuse to mix up:

- **Host** is my laptop.
- **Guest** is the VM.

I talk to the guest in two ways:

- The VM’s own window (a console on the guest).
- A remote client on the host: a terminal and `ssh` on Linux or macOS, PuTTY on Windows, or Remote Desktop if the guest is Windows.

For a Linux lab I use SSH.

## Getting SSH working, the checklist

On the guest I need an address and a running SSH server.

Show the address:

```bash
ip addr show
```

I look for a NIC such as `eth0` or `enp0s3` and a line like `inet 192.168.1.10/24`. The `lo` interface, `127.0.0.1`, is the machine talking to itself. I do not SSH to `127.0.0.1` from my laptop and expect to land in the VM. From the laptop, `127.0.0.1` is the laptop.

If the guest has no useful address yet, I can add one while I am on its console:

```bash
ip addr add 192.168.1.10/24 dev eth0
```

Then I make sure SSH is running:

```bash
systemctl status sshd
systemctl start sshd
```

The unit is `sshd`, the OpenSSH daemon. Once it is `active (running)`, from the host:

```bash
ssh 192.168.1.10
```

If that hangs or says “connection refused,” I do not reinstall Linux. I check, in order: is `sshd` running, does `ip addr` show the address I typed, and is the VM’s network mode one that lets the host see the guest? The network mode is the usual surprise.

## VirtualBox network modes

A VM has a virtual network adapter. The mode of that adapter decides who can talk to whom.

I picture four modes. The addresses below are the examples I use so the story stays concrete. My laptop is on the home LAN `192.168.1.0`. A private host-only network might be `192.168.5.0`.

### NAT

The guest can go out to the internet. VirtualBox translates the guest’s address, the same way a home router hides every phone behind one public address. Other machines on my LAN do not see the guest as a neighbour. The host does not reach the guest’s own IP directly.

Good when the VM only needs outbound internet.

### NAT Network

Same outbound idea, and the VMs on that NAT network can talk to each other. They still are not visible as machines on my home LAN, and the host still does not reach them by their private IP unless I add port forwarding.

### Host-only

VirtualBox creates a private network that exists only between my laptop and the VMs, often on an interface named like `vboxnet0` with an address such as `192.168.5.1`. The VMs can reach each other and the host. They do not reach the internet, and nobody else on my home LAN can see them.

This is the mode I want when I am building a closed lab.

### Bridged

The VM joins my real LAN and gets an address in the same range as my laptop, such as `192.168.1.12` next to my laptop’s `192.168.1.10`. Every machine on the LAN can see it, and it can see them, and it can reach the internet.

This is the mode I want when the VM should look like a normal computer on the network.

### Which one I pick

| I need | Mode I choose |
| --- | --- |
| VM reaches the internet | NAT |
| VM is visible to other computers on my LAN | Bridged |
| VMs stay private, and they do not reach the internet | Host-only |
| VMs reach each other | Host-only, or NAT Network |
| VMs reach each other and the internet, and stay hidden from the LAN | Host-only plus a second NAT adapter, or a NAT Network |

The fuller picture, which I keep next to the lab:

| Mode | VM reaches the internet | VMs reach each other | Host reaches the VM without port forwarding | Other LAN machines reach the VM |
| --- | --- | --- | --- | --- |
| NAT | yes | no | no | no |
| NAT Network | yes | yes | no | no |
| Host-only | no | yes | yes | no |
| Bridged | yes | yes | yes | yes |
| Host-only + NAT | yes | yes | yes | no |

Internet through a host-only adapter alone does not work. The material notes that internet from a private VM network is possible when IP forwarding is set up on the machine that has a foot in both networks. I treat that as the routing topic, not as a checkbox in the VirtualBox UI.

## Port forwarding, when the host cannot see the guest IP

With NAT, my laptop cannot SSH to `192.168.x.x` of the guest. I publish a port on the host that VirtualBox forwards into the guest.

Example: guest SSH is port `22`. I forward host port `2222` to guest port `22`. Then, on the laptop:

```bash
ssh 127.0.0.1 -p 2222
```

`127.0.0.1` here is the laptop. VirtualBox accepts the connection on port 2222 and hands it to the guest’s port 22.

The same idea works for a web app. If the app listens on guest port `5000` and I forward host port `8080` to it, I open `http://127.0.0.1:8080` on the laptop.

## Vagrant, so I stop clicking through the wizard

Doing this by hand every time is: download an image, create the VM, create networks, configure adapters, configure port forwarding, boot. Vagrant turns that into a file and two commands.

Install Vagrant, then in an empty folder:

```bash
vagrant init centos/7
vagrant up
```

`vagrant init` writes a `Vagrantfile`. `vagrant up` downloads the `centos/7` box if I do not have it, creates a VirtualBox VM, attaches a NAT adapter, forwards guest port 22 to some host port (often `2222` or `2200`), boots, and waits until SSH works.

Then:

```bash
vagrant ssh
```

I am inside the guest, usually as the `vagrant` user, and that user can `sudo`.

Boxes live in the public catalog (app.vagrantup.com). `centos/7` is the box name, not a file I have to hunt for.

### Commands I actually use

| Command | What it does |
| --- | --- |
| `vagrant init` | write a new Vagrantfile |
| `vagrant up` | create and boot, and run provisioning |
| `vagrant ssh` | shell into the guest |
| `vagrant status` | is it running? |
| `vagrant halt` | shut it down |
| `vagrant suspend` | freeze it in memory |
| `vagrant resume` | unfreeze it |
| `vagrant reload` | reboot and apply Vagrantfile changes |
| `vagrant destroy` | delete the VM |
| `vagrant snapshot` | save or restore a snapshot |

`destroy` deletes the machine. I run it only when I want a clean start.

### A Vagrantfile, line by line

```ruby
Vagrant.configure("2") do |config|
  config.vm.box = "centos/7"
  config.vm.network "forwarded_port", guest: 80, host: 8080
  config.vm.synced_folder "../data", "/vagrant_data"
  config.vm.provider "virtualbox" do |vb|
    vb.memory = "1024"
  end
  config.vm.provision "shell", inline: <<-SHELL
    yum install -y httpd
  SHELL
end
```

I changed the sample’s `apt-get install apache2` in my head to `yum install httpd`, because this box is CentOS. The original example in many Vagrant docs assumes Ubuntu. The box and the install command have to match.

- `config.vm.box` is the image.
- `forwarded_port` publishes guest port 80 on host port 8080.
- `synced_folder` shares a folder from my laptop into the guest, so I can edit files on the laptop and see them in the VM.
- `vb.memory` gives the VM 1024 MB of RAM.
- `provision` runs once on the first `up`, as root, to install software. After I change it, `vagrant reload --provision` runs it again.

Vagrant can drive other providers too: VMware, Hyper-V, Docker, or a custom one. I stay on VirtualBox until I have a reason to move.

## My lab bring-up, written as a recipe

1. Install VirtualBox and Vagrant.
2. `mkdir lab && cd lab`
3. `vagrant init centos/7`
4. Edit the Vagrantfile if I need a forwarded port or more RAM.
5. `vagrant up`
6. `vagrant ssh`
7. Inside: `ip addr show`, `cat /etc/*release*`, `whoami`.

If `vagrant up` cannot download the box, the laptop has no internet or the download was blocked. If `vagrant ssh` fails after the VM booted, I read the port Vagrant printed (`22 (guest) => 2222 (host)`) and try `ssh -p 2222 vagrant@127.0.0.1` from the project directory, using the insecure key Vagrant already set up. Most of the time `vagrant ssh` is enough and I do not do that by hand.
