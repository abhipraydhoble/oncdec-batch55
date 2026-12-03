# On-cdec-b55 Linux — Class Notes

**Date:** 30 November 2026  

## Class Agenda

1. Recap of Linux Architecture
2. Linux Booting Process
3. Linux Directory Structure
4. Basic Operational Commands
5. System Information Commands
6. Hands-on Practice and Assignment

## 1. Linux Architecture

Linux is the kernel used by Linux-based operating systems such as Ubuntu and RHEL. 
A Linux distribution combines the kernel with system utilities and other software.

<img width="1404" height="962" alt="image" src="https://github.com/user-attachments/assets/9961adc1-9095-4eab-a519-af9821646b02" />


| Component | Purpose |
|---|---|
| Hardware | Physical components of a computer, such as CPU, RAM, storage and network devices. |
| Kernel | The core of the operating system. It acts as a bridge between software and hardware, manages system resources and enables hardware to execute machine-level instructions. |
| Shell | Accepts commands from the user, interprets them and communicates with the operating system. Bash is an example of a shell. |
| Applications | Software programs used to perform specific tasks, such as editing files, browsing and running programs. |

When a user enters `ls`, the shell resolves the command and launches the executable. 
The program uses system calls to access directory information through the kernel and displays the result.

## 2. Linux Booting Process


Booting is the process of starting a computer and loading the
operating system into memory to make it ready for use.

### Steps of Linux Booting Process

1. Power ON
   - When we press the power button, the computer receives power
     and starts its hardware components.

2. BIOS / UEFI
   - Checks hardware components such as CPU, RAM and storage.
   - This initial check is called POST (Power-On Self-Test).
   - Finds the bootable device and starts the bootloader.

3. Bootloader (GRUB)
   - Locates the Linux kernel.
   - Loads the kernel and initial RAM filesystem into RAM.
   - Passes control to the kernel.

4. Kernel
   - Initializes hardware and device drivers.
   - Sets up memory and system resources.
   - Prepares the root filesystem.
   - Starts the first system process (systemd).

5. systemd (PID 1)
   - Starts essential system services.
   - Starts networking, SSH and other required services.
   - Prepares the system for user access.

6. Login Screen / Terminal
   - Displays the login screen or command-line terminal.
   - The user can log in and start using Linux.


| Term | Meaning |
|---|---|
| BIOS / UEFI | Firmware that initializes hardware and starts the boot process |
| POST | Power-On Self-Test |
| GRUB | Grand Unified Bootloader |
| Kernel | Core component of the operating system |
| systemd | System and service manager used by many Linux distributions |
| PID | Process ID |



## 3. Linux Directory Structure

Linux uses a single directory hierarchy starting from `/` (main). Other disks and filesystems can be mounted within this hierarchy.

<img width="2366" height="1066" alt="image" src="https://github.com/user-attachments/assets/45809834-1747-4740-acd6-e63c13039577" />


| Directory | Description |
|---|---|
| `/` | The main directory of the Linux filesystem. All other directories come under it. |
| `/bin` | Contains basic commands that we use in our daily work, such as ls, cp, mv and cat. |
| `/sbin` | Contains commands mainly used by system administrators to manage and maintain the system. |
| `/usr` | Contains installed software, programs, commands, libraries and documentation. |
| `/var` | Stores data that keeps changing, such as application logs, cache and application data. |
| `/tmp` | Stores temporary files that are not required permanently. These files may be deleted automatically. |
| `/etc` | Stores configuration files that control how the operating system and applications work. |
| `/dev` | Contains special device files through which Linux accesses hardware such as hard disks and USB devices. |
| `/proc` | Provides live information about running processes, CPU, RAM and the kernel. |
| `/sys` | Provides information about hardware devices, device drivers and kernel components. |
| `/lib` | Contains supporting libraries required by programs to run properly. |
| `/boot` | Contains important files required to start the Linux operating system, such as kernel and GRUB files. |
| `/home` | Personal workspace for normal users to store their files, directories and scripts. |
| `/root` | Personal home directory of the root administrator. |
| `/opt` | Used to install additional or third-party software such as SonarQube. |
| `/mnt` | Used to temporarily mount and access additional filesystems. |
| `/media` | Used to access removable storage devices such as USB drives. |
| `/run` | Stores temporary runtime information about running system services. |
| `/srv` | Stores data provided by services running on the server. |


### Important differences

- root is a user, /root is a directory, and / is the starting point of the entire Linux filesystem.




## 4. Basic Operational Commands

| Command | Purpose | Example |
|---|---|---|
| `cd /` | Go to root directory |
| `cd ~` | Go to current user's home |
| `cd ..` | Go to previous working directory |
| `pwd` | Print current directory | `pwd` |
| `ls` | List files | `ls /` |
| `cd` | Change directory | `cd /etc` |
| `mkdir` | Create directory | `mkdir Linux` |
| `mkdir -p` | Create nested directories | `mkdir -p DevOps/Linux` |
| `touch` | Create an empty file or update timestamps | `touch notes.txt` |
| `cp` | Copy a file | `cp notes.txt backup.txt` |
| `cp -r` | Copy a directory recursively | `cp -r Linux Linux_backup` |
| `mv` | Move or rename files | `mv notes.txt linux_notes.txt` |
| `rm` | Remove a file | `rm backup.txt` |
| `rmdir` | Remove an empty directory | `rmdir Test` |
| `cat` | Display file contents | `cat /etc/os-release` |
| `head` | Display first lines | `head -n 5 /etc/passwd` |
| `tail` | Display last lines | `tail -n 5 /etc/passwd` |
| `clear` | Clear terminal display | `clear` |
| `history` | View command history in Bash | `history` |



## 6. System Information Commands

| Command | Purpose |
|---|---|
| `hostname` | System hostname |
| `whoami` | Current effective username |
| `uname -a` | Kernel and system information |
| `uname -r` | Kernel release |
| `cat /etc/os-release` | (OS) Linux distribution and version |
| `date` | Current date and time |
| `cal` | Calendar, if installed |
| `lscpu` | CPU architecture and logical CPU count |
| `free -h` | Total, used and available memory |
| `df -h` | Mounted filesystem capacity and usage |
| `du -sh .` | Disk usage of current directory |
| `lsblk` | Storage block devices |
| `top` | Live process and resource monitoring (press `q` to exit) |




#

## Linux vs Windows

| Feature               | Linux                                | Windows                              |
|-----------------------|---------------------------------------|---------------------------------------|
| Interface             | CLI (Command Line Interface)         | GUI (Graphical User Interface)        |
| Usability             | Difficult to use                     | Easy to use                           |
| Source Code           | Open Source                          | Closed Source                         |
| Licensing             | No Licensing Required                | Licensing Required                    |
| Cost                  | Free                                 | Paid                                  |
| Resource Usage        | Lightweight (Consumes Less Resources)| Heavy (Consumes More Resources)       |
| Security              | More Secure                          | Less Secure                           |



## 🧩 Different Types of Operating Systems

- **Batch OS** – Executes batches of jobs with minimal or no user interaction.
- **Time-Sharing OS** – Allows multiple users to share system resources simultaneously.
- **Distributed OS** – Manages a group of independent computers as a single system.
- **Embedded OS** – Designed to run on embedded systems like smartwatches or appliances.
- **Real-Time OS** – Provides immediate response and is used in time-critical environments.
- **Network OS** – Enables communication and resource sharing across a network.
- **Mobile OS** – Optimized for mobile devices like smartphones and tablets.

## 🖧 What is a Server?

A **server** is a powerful computer or system that provides data, services, or resources to other computers (clients) over a network. Examples include web servers, file servers, and database servers.

---

## 🖥️ Desktop OS vs Server OS

| Feature             | Desktop OS                          | Server OS                            |
|---------------------|--------------------------------------|---------------------------------------|
| **Purpose**         | Designed for personal daily use     | Designed to manage network resources  |
| **Users**           | Typically one user at a time        | Supports multiple users simultaneously|
| **Performance**     | Optimized for user interface & apps | Optimized for stability & performance |
| **Uptime**          | Can afford restarts or downtime     | Requires high uptime (24/7)           |
| **GUI**             | GUI-focused for easy use            | Often CLI-based for efficiency        |
| **Examples**        | Windows 10/11, Ubuntu Desktop       | Windows Server, Ubuntu Server, CentOS |
| **Security**        | Basic security                      | Advanced security and access control  |
| **Price**           | Usually cheaper                     | Can be more expensive (licensed)      |







## Linux Basic Commands:

**shows username**
````
whoami
````
**shows hostname**
````
hostname
````
**shows present working dir**
````
pwd
````
**display os informaton**
````
cat /etc/os-release
````
**display kernel information**
````
uname -a
````
**display memory information**
````
free -h
````
**display disk information**
````
df -h
````

**list files and dir's**
````
ls
````

**change directory**
````
cd <dirname>
````
**back to previous dir**
````
cd ..
````
- check current shell
````
echo $SHELL
````
- exit the terminal
```bash
exit
```
- check live processes
````
top
````
- check CPU information
```bash
lscpu
```
- check disk/storage information
````
df -h
````
- list block devices
```bash
lsblk
```
- check size of file/dir
````
du -sh file/dirname
````
---

