
The project consists of the following VMs:
1. Domain Controller `project-x-dc`, image: `Windows Server 2025.iso`
2. Windows Workstation `project-x-win-client`, image: `Windows 11 Enterprise.iso`
3. Linux Desktop Workstation `project-x-linux-client`, image: `ubuntu-22.04.5-desktop-amd64.iso`
4. Security Playground `project-x-sec-work`, image: `securityonion-2.4.110-20241010.iso`
5. Attacker Environment `project-x-attacker`, image: `kali-linux-installer.iso`
6. Corporate Server `project-x-corp-svr`, image: `ubuntu-22.04.5-live-server-amd64.iso`
7. Dedicated Security Server `project-x-sec-box`, image: `ubuntu-22.04.5-desktop-amd64.iso`

The VMs are setup in a NAT Network. As a hypervisor, I use qemu/KVM on my Manjaro desktop.

This project is inspired by projectsecurity.io Enterprise 101. One key difference: This project uses qemu instead of VirtualBox

# Setup qemu and network

Manjaro uses the `pacman` package manager. 
```shell
sudo pacman -S --needed qemu-desktop libvirt virt-install virt-manager edk2-ovmf swtpm dnsmasq
sudo systemctl enable --now libvirtd.service
sudo usermod -aG libvirt $USER        # log out and back in afterwards
virt-host-validate qemu                # KVM checks should say PASS
```

`dnsmasq` provides `DHCP` and `DNS`.

The packages have different names on debian:
```shell
sudo apt install qemu-system-x86 libvirt-daemon-system virtinst virt-manager ovmf swtpm swtpm-tools
```


This is what we want to set up:

- Name: `project-x-nat` (NatNetwork)
- IP Address Range: `10.0.0.0/24`    
    - Usable Range: `10.0.0.1 – 10.0.0.254`
    - DHCP Dynamic Scope: `10.0.0.100 – 10.0.0.200`

In `project-x-nat.xml`:
```xml
<network>
  <name>project-x-nat</name>
  <forward mode='nat'/>
  <bridge name='virbr-px' stp='on' delay='0'/>
  <ip address='10.0.0.1' netmask='255.255.255.0'>
    <dhcp>
      <range start='10.0.0.100' end='10.0.0.200'/>
    </dhcp>
  </ip>
</network>
```

```shell
sudo virsh net-define project-x-nat.xml
sudo virsh net-start project-x-nat
sudo virsh net-autostart project-x-nat
```

# Setup VMs

```bash
sudo mkdir -p /var/lib/libvirt/images/iso
sudo cp ~/projects/enterprise-101/iso/*.iso /var/lib/libvirt/images/iso/
ls /var/lib/libvirt/images/iso
 kali-linux-installer.iso             ubuntu-22.04.5-desktop-amd64.iso      'Windows 11 Enterprise.iso'
 securityonion-2.4.110-20241010.iso   ubuntu-22.04.5-live-server-amd64.iso  'Windows Server 2025.iso'
```

### 1. Domain Controller `project-x-dc`, image: `Windows Server 2025.iso`

```bash
sudo virt-install --name project-x-dc --osinfo win2k25 \
  --vcpus 2 --memory 4096 --disk size=50,bus=sata \
  --cdrom '/var/lib/libvirt/images/iso/Windows Server 2025.iso' \
  --network network=project-x-nat,model=e1000e \
  --boot uefi --graphics spice --noautoconsole
```

Successful response looks like this:
```
Starting install...
Allocating 'project-x-dc.qcow2'                                                                                                                     |  50 GB  00:00:00
Creating domain...                                                                                                                                  |         00:00:00

Domain is still running. Installation may be in progress.
You can reconnect to the console to complete the installation process.
```

Install the OS normally. Setup user `Administrator` with password `@Deeboodah1!`

Set a static IP:
- IP address: `10.0.0.5`
- Subnet mask: `255.255.255.0`
- Default gateway: `10.0.0.1`

In Server Manager, add these services:
- “Active Directory Domain Services”
- “DHCP Server”
- “DNS Server”
- "File and Storage Services”
- “Web Server (IIS)"

Promote the server to domain controller, root domain name, `corp.project-x-dc.com`. Use `@Deeboodah1!` for the Services Restore Mode (DSRM) password.

Checking that the domain controller is setup with the right domain and IP:
```powershell
PS C:\Users\Administrator> Get-ADDomainController


ComputerObjectDN           : CN=WIN-TTKE5ALKH6I,OU=Domain Controllers,DC=corp,DC=project-x-dc,DC=com
DefaultPartition           : DC=corp,DC=project-x-dc,DC=com
Domain                     : corp.project-x-dc.com
Enabled                    : True
Forest                     : corp.project-x-dc.com
HostName                   : WIN-TTKE5ALKH6I.corp.project-x-dc.com
InvocationId               : 9c81f6a5-c327-471d-9470-f04d54462819
IPv4Address                : 10.0.0.5
IPv6Address                :
[...]

PS C:\Users\Administrator> nslookup corp.project-x-dc.com
Server:  UnKnown
Address:  ::1

Name:    corp.project-x-dc.com
Address:  10.0.0.5
```

In Server Manager, add a DNS service which forwards to 8.8.8.8 (google)

Add DHCP service with these settings:
- Start IP address: `10.0.0.100`
- End IP address: `10.0.0.200`
- Subnet mask: `255.255.255.0`
- Router IP: `10.0.0.1`

Add users:
- John Doe, `johnd@corp.project-x-dc.com`, password: `@password123!`
- Jane Doe, `janed@corp.project-x-dc.com`, password: `@password123!`
- Sec User, `secuser@corp.project-x-dc.com`, password: `@password123!`
...


Finally, snapshot with 
```shell
sudo virsh snapshot-create-as project-x-dc clean-install --disk-only --atomic
```


### 2. Windows Workstation `project-x-win-client`, image: `Windows 11 Enterprise.iso`

```bash
sudo virt-install --name project-x-win-client --osinfo win11 \
--vcpus 2 --memory 4096 --disk size=80,bus=sata \
--cdrom '/var/lib/libvirt/images/iso/Windows 11 Enterprise.iso' \
--network network=project-x-nat,model=e1000e \
--boot uefi,firmware.feature0.name=secure-boot,firmware.feature0.enabled=yes,firmware.feature1.name=enrolled-keys,firmware.feature1.enabled=no \
--tpm backend.type=emulator,backend.version=2.0,model=tpm-crb \
  --graphics spice --noautoconsole
```

Use the `oobe\bypassnro` method to bypass microsoft account login on installation.

- IP address: `10.0.0.100`
- Subnet mask: `255.255.255.0`
- Default gateway: `10.0.0.1`
- Preferred DNS server: `10.0.0.5`

Change workgroup name to 
- Computer name: `project-x-win-client`.
- Member of: `corp.project-x-dc.com`.
Type in the username and password for `johnd@corp.project-x-dc.com`.

- Username: `johnd@corp.project-x-dc.com`
- Password: `@password123!`

Snapshot with
```shell
sudo virsh snapshot-create-as project-x-win-client clean-install --disk-only --atomic
```

### 3. Linux Desktop Workstation `project-x-linux-client`, image: `ubuntu-22.04.5-desktop-amd64.iso` 

```bash
sudo virt-install --name project-x-linux-client --osinfo ubuntu22.04 \
  --vcpus 2 --memory 4096 \
  --disk size=80,bus=virtio \
  --cdrom '/var/lib/libvirt/images/iso/ubuntu-22.04.5-desktop-amd64.iso' \
  --network network=project-x-nat,model=virtio \
  --graphics spice --noautoconsole
```

After Install finished, eject the CD with

```bash
sudo virsh domblklist project-x-linux-client # find the CD-ROM target, usually sda
sudo virsh change-media project-x-linux-client sda --eject
```

Set manually in a new wired connection:
- IP address: `10.0.0.101`
- Subnet mask: `255.255.255.0`
- Gateway: `10.0.0.1`
- DNS server: `10.0.0.5`

Setup winbind to connect to Active Directory:
```
sudo apt update 
```

```
sudo apt -y install winbind libpam-winbind libnss-winbind krb5-config samba-dsdb-modules samba-vfs-modules 
```

Set default Kerberos to `CORP.PROJECT-X-DC.COM`.

Backup samba config:
```shell
$ sudo mv /etc/samba/smb.conf /etc/samba/smb.conf.org
```

Write into `smb.conf`:
```ini
[global]
  kerberos method = secrets and keytab
  realm = CORP.PROJECT-X-DC.COM
  workgroup = CORP
  security = ads
  template shell = /bin/bash
  winbind enum groups = Yes
  winbind enum users = Yes
  winbind separator = +
  idmap config * : rangesize = 1000000
  idmap config * : range = 1000000-19999999
  idmap config * : backend = autorid
```

```shell
sudo sudo vi /etc/nsswitch.conf 
```

Lines `passwd:` and `group:` need the `winbind` value

```shell
$ sudo pam-auth-update
```

Check `Create Home Directory on Login`

Add `nameserver 10.0.0.5` to `/etc/resolv.conf`

```shell
$ sudo net ads join -U Administrator
```

```shell
$ systemctl restart winbind
```

```shell
jand@linux-client:~$ net ads info
Failed to open /var/lib/samba/private/secrets.tdb
LDAP server: 10.0.0.5
LDAP server name: WIN-TTKE5ALKH6I.corp.project-x-dc.com
Realm: CORP.PROJECT-X-DC.COM
Bind Path: dc=CORP,dc=PROJECT-X-DC,dc=COM
LDAP port: 389
Server time: Fr, 27 Nov 2026 08:16:28 CET
KDC server: 10.0.0.5
Server time offset: 32399
Last machine account password change: Do, 01 Jan 1970 01:00:00 CET
```

This was a problem for me, since the server time offset shouldn't be this high. After setting the correct time (which was quite involved) on project-x-dc:

```
jand@linux-client:~$ net ads info
Failed to open /var/lib/samba/private/secrets.tdb
LDAP server: 10.0.0.5
LDAP server name: WIN-TTKE5ALKH6I.corp.project-x-dc.com
Realm: CORP.PROJECT-X-DC.COM
Bind Path: dc=CORP,dc=PROJECT-X-DC,dc=COM
LDAP port: 389
Server time: Do, 26 Nov 2026 23:18:28 CET
KDC server: 10.0.0.5
Server time offset: -1
Last machine account password change: Do, 01 Jan 1970 01:00:00 CET
```

```
jand@linux-client:~$ wbinfo -u
CORP+administrator
CORP+guest
CORP+krbtgt
CORP+johnd
CORP+janed
```

```shell
jand@linux-client:~$ sudo login
linux-client login: CORP+janed
Password: 
Welcome to Ubuntu 22.04.5 LTS (GNU/Linux 6.8.0-149-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

Expanded Security Maintenance for Applications is not enabled.

482 updates can be applied immediately.
413 of these updates are standard security updates.
To see these additional updates run: apt list --upgradable

Enable ESM Apps to receive additional future security updates.
See https://ubuntu.com/esm or run: sudo pro status

New release '24.04.5 LTS' available.
Run 'do-release-upgrade' to upgrade to it.

Last login: Do Nov 26 23:29:38 CET 2026 on pts/

CORP+janed@linux-client:~$ id
uid=2001105(CORP+janed) gid=2000513(CORP+domain users) groups=2000513(CORP+domain users),2001105(CORP+janed)

```





### 4. Security Playground `project-x-sec-work`, image: `securityonion-2.4.110-20241010.iso`

```bash
sudo virt-install --name project-x-sec-work --osinfo linux2022 \
  --vcpus 2 --memory 4096 \
  --disk size=100,bus=virtio \
  --cdrom '/var/lib/libvirt/images/iso/securityonion-2.4.110-20241010.iso' \
  --network network=project-x-nat,model=virtio \
  --graphics spice --noautoconsole
```

During Installation:

- **Username:** `project-x-sec-work`
- **Password:** `@password123!`
  
- **IP Address:** `10.0.0.103/24`
- **Default Gateway:** `10.0.0.1`

- **DNS entry:** `corp.project-x-dc.com`

```shell
$ sudo virsh shutdown project-x-sec-work
Domain 'project-x-sec-work' is being shutdown

$ sudo virsh snapshot-create-as project-x-sec-work clean-install --disk-only --atomic
Domain snapshot clean-install created
```


###  5. Attacker Environment `project-x-attacker`, image: `kali-linux-installer.iso`

```bash
sudo virt-install --name project-x-attacker --osinfo linux2022 \
--vcpus 1 --memory 2048 --disk size=55,bus=virtio \
--cdrom '/var/lib/libvirt/images/iso/kali-linux-installer.iso' \
--network network=project-x-nat,model=virtio \
--graphics spice --noautoconsole
```

Install normally.
Username: `attacker`
Password: `attacker`
Wired connection, set to DHCP

### 6. Corporate Server `project-x-corp-svr`, image: `ubuntu-22.04.5-live-server-amd64.iso`

```bash
sudo virt-install --name project-x-corp-svr --osinfo ubuntu22.04 \
--vcpus 1 --memory 2048 --disk size=25,bus=virtio \
--cdrom '/var/lib/libvirt/images/iso/ubuntu-22.04.5-live-server-amd64.iso' \
--network network=project-x-nat,model=virtio \
--graphics spice --noautoconsole
```

Clone the client to  make the server:

```bash
sudo virt-clone --original project-x-linux-client --name project-x-corp-svr --auto-clone
sudo virsh start project-x-corp-svr
```

In the clone,  change IP `10.0.0.101` to `10.0.0.8`.

```shell
sudo hostnamectl set-hostname corp-svr
```

```bash
sudo adduser project-x-admin
sudo usermod -aG sudo project-x-admin
```

```bash
sudo userdel janed
```

**Join as the AD Administrator, password `@Deeboodah1!`:**

```bash
ping corp.project-x-dc.com
sudo net ads join -U Administrator
sudo systemctl restart winbind
sudo systemctl status winbind
sudo login
```

- On the DC, `CORP-SVR` should now appear in Active Directory Users and Computers → Computers. 
- At the `sudo login` prompt, log in as `CORP+Administrator`. The prompt then shows `CORP+administrator@corp-svr`. Type `logout` to leave. [docs.projectsecurity.io](https://docs.projectsecurity.io/e101/setupcorporateserver/)

**Install Docker:**

The ubuntu repo contains docker:

```bash
sudo apt update
sudo apt install docker.io
sudo docker run hello-world
```

**Snapshot**
Back on the host, take a snapshot.

```bash
sudo virsh shutdown project-x-corp-svr
sudo virsh snapshot-create-as project-x-corp-svr clean-install --disk-only --atomic \
  --diskspec vda,snapshot=external,file=/var/lib/libvirt/images/project-x-corp-svr.clean-install
```

The `--diskspec` option is necessary since virsh runs into a naming conflict due to corp-svr being a clone from linux-client.

### 7. Dedicated Security Server `project-x-sec-box`, image: `ubuntu-22.04.5-desktop-amd64.iso`

```bash
sudo virt-install --name project-x-sec-box --osinfo ubuntu22.04 \
--vcpus 2 --memory 4096 --disk size=80,bus=virtio \
--cdrom '/var/lib/libvirt/images/iso/ubuntu-22.04.5-desktop-amd64.iso' \
--network network=project-x-nat,model=virtio \
--graphics spice --noautoconsole
```

Clone the linux-client, just like for the corporate server. 

```bash
$ sudo virt-clone --original project-x-linux-client --name project-x-sec-box --auto-clone
sudo virsh start project-x-sec-box
```

In the clone,  change IP `10.0.0.101` to `10.0.0.103`.

```shell
sudo hostnamectl set-hostname sec-box
```

Set the new user `sec-user`'s password to `@password123!`
```bash
sudo adduser project-x-admin
sudo usermod -aG sudo project-x-admin
```

After a logout/login
```bash
sudo userdel janed
```

Check pings:

```bash
jand@sec-box:~$ ping 10.0.0.5
PING 10.0.0.5 (10.0.0.5) 56(84) bytes of data.
64 bytes from 10.0.0.5: icmp_seq=1 ttl=128 time=0.504 ms
64 bytes from 10.0.0.5: icmp_seq=2 ttl=128 time=0.472 ms
^C
--- 10.0.0.5 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1055ms
rtt min/avg/max/mdev = 0.472/0.488/0.504/0.016 ms

jand@sec-box:~$ ping corp.project-x-dc.com
PING corp.project-x-dc.com (10.0.0.5) 56(84) bytes of data.
64 bytes from 10.0.0.5 (10.0.0.5): icmp_seq=1 ttl=128 time=0.265 ms
64 bytes from 10.0.0.5 (10.0.0.5): icmp_seq=2 ttl=128 time=0.555 ms
```

```bash
$ sudo net ads join -U Administrator
```

Login as the AD user created with the domain controller.
```bash
sec-user@sec-box:~$ wbinfo -u
CORP+administrator
CORP+guest
CORP+krbtgt
CORP+johnd
CORP+janed
CORP+secuser
```

The password is, again, `@password123!`.
```shell
sec-user@sec-box:~$ sudo login
sec-box login: CORP+secuser
Password: 
```

Take snapshot.
```bash
sudo virsh shutdown project-x-sec-box
sudo virsh snapshot-create-as project-x-sec-box clean-install --disk-only --atomic \
  --diskspec vda,snapshot=external,file=/var/lib/libvirt/images/project-x-sec-box.clean-install
```

