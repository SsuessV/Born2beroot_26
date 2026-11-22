*This project has been created as part of the 42 curriculum by suyoun.*

# Born2beroot

## Description

**Born2BeRoot** is a system administration and virtualization project that focuses on setting up and securing a Linux virtual machine.

The **objective** is to create a virtual machine with a secure operating system configuration while learning about system administration, virtualization, user management, networking, security, and monitoring.

This project introduces important concepts such as:

- Virtual machines and virtualization
- Linux system administration
- User and group management
- SSH and sudo
- Password policies
- Firewall configuration
- Disk partitioning and LVM
- AppArmor
- Cron jobs and system monitoring
- Security practices

The virtual machine is configured according to the requirements of the Born2beroot subject and provides a secure and controlled Linux environment.

---

## Operating System Choice: Debian vs Rocky Linux

The Born2beroot project allows the use of either Debian or Rocky Linux. Both are Linux distributions, but they have different package management systems, release models, and administration tools.

### Debian

**Advantages:**
- Stable and reliable operating system.
- **Large community and extensive documentation.**
- Uses `APT` and `.deb` packages for software management.
- Relatively straightforward installation and configuration.
- Large software repository (a lot of source codes and contributions)

**Disadvantages:**
- Stable releases may include older software versions.
- Some newer features may take longer to become available.
- Uses AppArmor by default rather than SELinux.

### Rocky Linux (a successor to CentOS Linux)

**Advantages:**
- `Enterprise`-oriented Linux distribution.
- Compatible with Red Hat Enterprise Linux.
- Uses `DNF` and RPM packages.
- Uses SELinux for mandatory access control.
- Long-term support and stability.

**Disadvantages:**
- Some software packages may be older due to its enterprise stability focus.
- Certain configurations may require more knowledge of the Red Hat ecosystem.
- Smaller general-purpose desktop software ecosystem compared with Debian.

### Why Debian?

I chose Debian because of its `stability`, extensive documentation, and straightforward package management using APT.

It provides all the necessary tools for this project, including SSH, UFW, AppArmor, sudo, and cron, making it suitable for learning Linux system administration and security.

---

## Main Design Choices

### 1. Partitioning and LVM

The virtual machine uses encrypted partitions and Logical Volume Management (LVM).

Disk encryption protects the data stored on the virtual machine, when the VM is powered off. 

LVM makes storage management flexible.

LVM has 3 components:

- **Physical Volume (PV):** The physical storage device or partition used by LVM.
- **Volume Group (VG):** A storage pool made up of one or more PVs.
- **Logical Volume (LV):** A virtual partition created from a volume group.

Using LVM makes storage management more flexible because logical volumes can be **resized** and reorganized without directly modifying physical partitions/disk.

Disk encryption adds another layer of protection by preventing unauthorized access to stored data when the virtual machine is powered off. You need the encryption passphrase to access it.

### 2. Security Policies

Several security mechanisms are configured to protect the VM.

**Password Policy**

A password policy is configured through PAM to enforce stronger passwords and password expiration rules.

`sudo vim /etc/pam.d/common-password`

The requirements include:

- Minimum password length of 10 characters. `minlen=10`
- At least one uppercase letter. `ucredit=-1`
- At least one lowercase letter. `lcredit=-1`
- At least one digit. `dcredit=-1`
- Maximum of 3 consecutive identical characters. `maxrepeat=3`
- Rejection of passwords containing the username. `reject_username`
- At least 7 characters different from the previous password. `difok=7`
- Enforcement of the policies for the root user. `enforce_for_root`

Password **expiration** is configured through `/etc/login.defs`:

- Maximum password age: 30 days.
- Minimum password age: 2 days  
(password cannot be changed unless 2 days have passed)
- Password expiration warning period: 7 days  
(Linux warns you 7 days before your password expires.)

**Sudo**

Sudo allows authorized users to execute administrative commands without logging in directly as root.

The sudo configuration includes:

- Limited authentication attempts. `passwd_tries=3`
- A custom error message for incorrect passwords. `badpass_message="Wrong password!"`
- A restricted PATH using `secure_path`.
- Logging of sudo commands.
- Logging of sudo input and output.

**SSH (Secure Shell)**

SSH provides secure remote access to the VM.

- Use port `4242` by default `sudo ufw allow 4242`  
(other ports are blocked).
- Prevent direct root login `PermitRootLogin no` 
(if someone gaines access to root, they immediately have full control over the machine.)

**Firewall**

UFW is used to control incoming network connections.

The firewall is configured to allow the required SSH port while blocking unnecessary incoming connections.

A firewall filters traffic based on rules such as IP addresses, ports and protocols (TCP/UDP).

**AppArmor**

AppArmor restricts what applications can do, limiting their access to system resources.

### 3. User and Group Management

A regular user is created for daily use `suyoun` and belongs to the required groups.

Administrative operations are performed using `sudo` rather than directly logging in as the root user.

This follows the principle of least privilege, which means users should only have the permissions necessary to perform their tasks.

### 4. Services and System Management

The virtual machine uses several services to manage system functionality and security.

- **SSH:** Provides secure remote access.
- **Cron:** Schedules recurring tasks and executes the monitoring script every 10 minutes and at system startup.
- **AppArmor:** Enforces mandatory access control.
- **UFW:** Manages firewall rules.
- **Sudo:** Controls administrative privileges and logs privileged commands.

**Monitoring**

A monitoring script is located at `/usr/local/bin/monitoring.sh`.

It provides information about:

- Operating system and kernel version.
- CPU architecture.
- Number of physical CPUs.
- Number of virtual CPUs.
- RAM usage.
- Disk usage.
- CPU utilization.
- Last system boot time.
- LVM status.
- Number of active TCP connections.
- Number of logged-in users.
- Network IP address.
- MAC address.
- Number of commands executed using sudo.

Cron is configured to execute the monitoring script automatically every 10 minutes and at system startup.

---

## Comparisons

### 1. AppArmor vs SELinux

AppArmor and SELinux are Linux security modules that implement Mandatory Access Control (MAC).

They restrict what processes can access, providing additional security beyond traditional user and file permissions.

| AppArmor | SELinux |
|---|---|
| Uses path-based security profiles. | Uses labels and security contexts. |
| Generally easier to configure and understand. | Has a more complex configuration model. |
| Profiles define what resources an application can access. | Policies define what subjects can access specific objects. |
| Commonly enabled by default on Debian and Ubuntu. | Commonly enabled by default on Rocky Linux and other RHEL-based distributions. |

**Main difference:**

AppArmor identifies resources mainly through their file paths, whereas SELinux uses security labels and contexts to determine access permissions.

AppArmor is generally considered easier to learn and manage, while SELinux provides a highly flexible and fine-grained security policy system.

### 2. UFW vs firewalld

UFW (Uncomplicated Firewall) and firewalld are firewall management tools used to control network traffic.

Both provide a way to configure firewall rules without directly managing low-level packet filtering rules.

| UFW | firewalld |
|---|---|
| Designed to simplify firewall configuration. | Provides dynamic firewall management. |
| Uses straightforward commands to manage rules. | Uses zones and services to organize firewall rules. |
| Commonly used on Debian and Ubuntu. | Commonly used on Rocky Linux and other RHEL-based distributions. |
| Uses a relatively simple rule-based approach. | Supports dynamic changes without requiring a firewall restart. |

**Main difference:**

UFW focuses on simplicity and ease of use, whereas firewalld provides a more flexible configuration through zones and services.

For this project, UFW was selected because it provides a straightforward way to manage firewall rules and restrict incoming connections.

### 3. VirtualBox vs UTM

VirtualBox and UTM are virtualization applications that allow users to create and run virtual machines.

| VirtualBox | UTM |
|---|---|
| Available on Windows, macOS, and Linux. | Primarily designed for macOS. |
| Supports x86 and x86_64 virtualization, as well as other architectures depending on the host. | Supports virtualization on compatible hardware and emulation of different architectures. |
| Provides extensive virtual machine configuration options. | Provides a graphical interface built around QEMU and Apple's virtualization framework. |
| Uses VirtualBox-specific virtual machine management tools. | Uses QEMU and Apple's virtualization framework for virtual machine management. |

**Main difference:**

VirtualBox is a cross-platform virtualization solution, while UTM is primarily designed for macOS and offers both virtualization and emulation.

VirtualBox was selected for this project because it provides cross-platform compatibility, extensive configuration options, and a convenient environment for managing Debian virtual machines.

---

## System Configuration Overview

The configuration process can be summarized as follows:

1. Create and install the Linux virtual machine.
2. Configure the hostname and system settings.
3. Create the required users and groups.
4. Configure the password policy.
5. Configure sudo with the required restrictions and logging.
6. Configure SSH for secure remote access.
7. Configure and enable the firewall.
8. Partition the disk using encrypted LVM.
9. Configure AppArmor.
10. Create the monitoring script.
11. Configure cron to execute the monitoring script every 10 minutes and at reboot.
12. Test and verify each configuration.

### Security Approach

The main security principle of the project is to minimize unnecessary access and privileges.

Administrative access is controlled through sudo, network access is restricted using the firewall, SSH access is configured explicitly, and password policies are used to enforce stronger authentication requirements.

Disk encryption protects stored data, while LVM organizes storage into logical volumes. AppArmor provides an additional layer of application security.

---

## Verification

The following commands can be used to inspect and verify the virtual machine configuration during evaluation.

### 1. System Information

```bash
# hash/checksum calculation & extraction of the 1st field
sha1sum /sgoinfre/Born2BeRoot_final/Born2BeRoot.vdi | awk '{print $1}' > current.txt

diff signature.txt current.txt

# OS, hostname info
hostnamectl
uname -a

# versions of Debian
cat /etc/os-release

# displays the current acc
whoami

# login to root temporarily
sudo -i (+normal user passwd)
su - (+root passwd)

# Check service status
sudo systemctl status ufw
sudo systemctl status ssh
```

### 2. Users and Groups

```bash
# Group membership of a user
groups suyoun
id suyoun

# Check group member
getent group sudo
getent group user42

# Create a new user
sudo adduser <username>

# Add user to groups
sudo usermod -aG <groupname> <username>

# Create a new group
sudo groupadd <groupname>

# Add user to a group
sudo usermod -aG <groupname> <username>

# Verify
getent group <groupname>
id <username>
```

### 3. Hostname

```bash
# Check hostname
hostname
hostnamectl

# Change hostname
sudo hostnamectl set-hostname <new_hostname>

# Restart
sudo reboot
```

### 4. Sudo

```bash
# Check sudo installation
sudo --version

# Check sudo permissions
sudo -l

# Validate sudoers configuration
sudo visudo -c

# Inspect sudo configuration
sudo cat /etc/sudoers.d/sudo_config

# Check sudo log directory
sudo ls -lah /var/log/sudo/

# List log files
sudo find /var/log/sudo/ -maxdepth 1 -type f -print

# Read a log file
sudo cat /var/log/sudo/<log-file>

# Check sudo logs through journal
sudo journalctl _COMM=sudo

# Execute a command to generate a sudo log entry
sudo ls /root
```

### 5. Firewall (UFW)

```bash
# Check UFW installation
dpkg -l | grep ufw
sudo systemctl status ufw

# Check UFW status and the rules
sudo ufw status verbose
sudo ufw status numbered

# Check port 4242
sudo ufw status | grep 4242

# Add port 8080
sudo ufw allow 8080

# Verify the new rule
sudo ufw status numbered

# Delete port 8080 rule
sudo ufw delete allow 8080
```

### 6. SSH

```bash
# Check SSH service
sudo systemctl status ssh

# Validate SSH configuration
sudo sshd -t

# Check SSH port and root login settings
sudo sshd -T | grep -E '^(port|permitrootlogin)'

# Check listening ports
sudo ss -tlnp | grep ssh

# Inspect SSH configuration files
sudo grep -RniE '^[[:space:]]*(Port|PermitRootLogin)' /etc/ssh/sshd_config /etc/ssh/sshd_config.d/ 2>/dev/null

# Connect from the host terminal
ssh -p 4242 suyoun@127.0.0.1
ssh -p 4242 suyoun@localhost

# Test that root login is denied from the host terminal
ssh -p 4242 root@127.0.0.1
```

### 7. Password Policy

```bash
# Password expiration settings
sudo vim /etc/login.defs
grep -E 'PASS_MAX_DAYS|PASS_MIN_DAYS|PASS_WARN_AGE' /etc/login.defs

# Check PAM password quality settings
sudo vim /etc/pam.d/common-password
sudo grep -nE 'pam_pwquality|minlen|ucredit|dcredit|lcredit|maxrepeat|reject_username|difok|enforce_for_root' /etc/pam.d/common-password

# Check password expiration for a user
sudo chage -l <username>
```

### 8. Partitions and LVM

```bash
# Display partitions
lsblk
```

### 9. Sudo

```bash
# Check if sudo is installed
dpkg -l sudo

# Check the sudo log
sudo ls -la /var/log/sudo/
sudo cat /var/log/sudo/sudo.log



### 9. AppArmor

```bash
# Check AppArmor status
sudo aa-status

# Check AppArmor service
sudo systemctl status apparmor
```

### 10. Monitoring Script and Cron

```bash
# Check cron service
sudo systemctl status cron

# Check monitoring script location and permissions
ls -l /usr/local/bin/monitoring.sh

# Execute monitoring script manually
sudo vim /usr/local/bin/monitoring.sh

# Edit crontab
sudo (EDITOR=vim) crontab -e

# Check root crontab
sudo crontab -u root -l
```

## Resources

- Debian documentation
- Linux manual pages
- VirtualBox documentation
- UFW documentation
- AppArmor documentation
- 42 Born2beroot subject
- [Vikingu-del Born2beRoot Guide](https://github.com/Vikingu-del/Born2beRoot)
- Discussions with 42 peers

### AI Usage

AI tools (such as ChatGPT) were used in this project for:

- Clarifying Linux and system administration concepts.
- Understanding SSH, sudo, firewall, and LVM configuration.
- Understanding password policies and security requirements.
- Debugging configuration issues.
- Explaining Linux commands and their output.
- Reviewing the README structure and documentation.

No AI-generated configuration was used without understanding and manually verifying it. All system configurations were tested and validated manually on the virtual machine.

---