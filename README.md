# Born2beRoot - 42 Project

## Description

Born2beRoot is a system administration project that introduces virtualization concepts. The goal is to set up a secure Linux server (Debian or Rocky Linux) on a Virtual Machine with strict security policies, including LVM partitioning, a robust firewall (UFW), and a monitoring script that broadcasts system statistics to all users.

## Core Concepts

* **Virtualization**: Running an operating system within another using a hypervisor like VirtualBox or UTM.
* **LVM (Logical Volume Manager)**: A method of allocating space on mass-storage devices that is more flexible than conventional partitioning, allowing for dynamic resizing.
* **SSH (Secure Shell)**: A cryptographic network protocol for operating network services securely over an unsecured network.
* **UFW (Uncomplicated Firewall)**: A user-friendly interface for managing iptables firewall rules.
* **Sudo**: A program that allows users to run programs with the security privileges of another user, typically the superuser.
* **Cron**: A time-based job scheduler in Unix-like operating systems used to run scripts at fixed intervals.

## Monitoring Script (`monitoring.sh`)

Your script is designed to collect and display vital system information every 10 minutes. It retrieves the following metrics:

* **Architecture**: System kernel and architecture version using `uname -a`.
* **CPU**: Counts physical IDs and virtual processors from `/proc/cpuinfo`.
* **RAM**: Total, used, and percentage usage calculated via `free --mega`.
* **Disk**: Total and used space (excluding `/boot`) using `df -m`.
* **Load**: CPU utilization rate derived from `vmstat`.
* **Network**: Current IPv4 and MAC addresses.
* **Security**: Checks if LVM is active and counts the number of commands executed with `sudo`.

---

## Evaluation Cheatsheet

### 1. Preliminary Checks

* **Check Signature**: Compare the `.vdi` signature with your `signature.txt`.
* `shasum path_to_your_machine.vdi`


* **Check OS**: Ensure no graphical interface is present.
* `lsb_release -a` or `cat /etc/os-release`



### 2. User & Group Management

* **Check Current User**: Verify the user is not root and belongs to `sudo` and `user42`.
* `groups <username>`


* **Create New User**: The evaluator will ask you to create a user and assign it to a group.
* `sudo adduser <new_user>`
* `sudo addgroup <group_name>`
* `sudo usermod -aG <group_name> <new_user>`



### 3. Hostname & Partitions

* **Check Hostname**: Should be `your_login42`.
* `hostnamectl`


* **Change Hostname**: You must change it to the evaluator's login during defense.
* `sudo hostnamectl set-hostname <new_hostname>`


* **Check Partitions**: Verify LVM structure.
* `lsblk`



### 4. Security Policies

* **Sudo Rules**: Check the sudoers configuration.
* `sudo visudo` (check for log paths and custom error messages)


* **Password Policy**:
* `sudo chage -l <username>` (Check expiration, min days, and warning)
* Verify `libpam-pwquality` settings in `/etc/pam.d/common-password`.



### 5. Services & Firewall

* **UFW Status**: Check active rules (must include port 4242).
* `sudo ufw status numbered`


* **Add/Delete Rule**:
* `sudo ufw allow 8080`
* `sudo ufw delete <rule_number>`


* **SSH Status**: Ensure it runs only on port 4242.
* `sudo service ssh status`
* `grep "Port" /etc/ssh/sshd_config`



### 6. Script & Cron

* **Check Cron**: Verify the script is scheduled.
* `sudo crontab -u root -l`


* **Stop Script**: You must be able to stop the broadcast without deleting the script.
* `sudo systemctl stop cron`



[Born2beRoot Evaluation Walkthrough](https://www.youtube.com/watch?v=VE7X5d19svc)
This video provides a detailed visual guide on the mandatory and bonus configurations required for the Born2beRoot evaluation.
