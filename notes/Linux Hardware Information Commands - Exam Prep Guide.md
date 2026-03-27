# Linux Hardware Information Commands - Exam Prep Guide

A comprehensive reference for Linux commands used to gather hardware and system information.

---

## Hardware Overview Commands

### hwinfo

```bash
hwinfo
```

**Purpose:** Provides comprehensive hardware information detection. Shows detailed information about all hardware components including CPU, memory, storage, network devices, and more.

**Use Case:** When you need a complete hardware inventory of the system.

---

### lshw (List Hardware)

```bash
lshw                    # Full hardware listing
lshw -c display         # Display/graphics card info only
```

**Purpose:** Lists detailed information about hardware configuration. Can filter by class (display, network, storage, etc.).

**Key Options:**

- `-c <class>` - Show specific hardware class
- `-short` - Compact output format
- `-html` - Generate HTML output

**Use Case:** Detailed hardware configuration for specific components.

---

## CPU Information

### /proc/cpuinfo

```bash
cat /proc/cpuinfo
```

**Purpose:** Displays detailed CPU information including model, cores, frequency, cache size, and flags.

**Key Information:**

- Processor model and vendor
- Number of cores
- CPU MHz (frequency)
- Cache sizes
- CPU flags/features

---

## Storage & Disk Information

### /proc/partitions

```bash
cat /proc/partitions
```

**Purpose:** Shows partition table information including major/minor device numbers, block counts, and partition names.

---

### lsblk (List Block Devices)

```bash
lsblk
```

**Purpose:** Displays block devices in a tree structure showing disks, partitions, and mount points.

**Key Features:**

- Shows device hierarchy
- Mount points
- Size information
- Device types

---

### df (Disk Free)

```bash
df -h
```

**Purpose:** Reports file system disk space usage.

**Options:**

- `-h` - Human-readable format (GB, MB)
- `-T` - Show file system type

**Use Case:** Check available disk space on mounted partitions.

---

### hdparm (Hard Disk Parameters)

```bash
sudo hdparm -Tt /dev/sda
```

**Purpose:** Performs disk read performance tests and shows hard disk parameters.

**Options:**

- `-T` - Cached reads test
- `-t` - Buffered disk reads test
- `-I` - Detailed disk information

---

### iostat (I/O Statistics)

```bash
iostat -dx /dev/sdb
```

**Purpose:** Reports CPU and I/O statistics for devices and partitions.

**Options:**

- `-d` - Display device utilization only
- `-x` - Extended statistics

**Key Metrics:** Read/write rates, I/O wait times, utilization percentage.

---

## PCI Devices

### lspci

```bash
lspci
```

**Purpose:** Lists all PCI devices (graphics cards, network adapters, USB controllers, etc.).

**Useful Options:**

- `-v` - Verbose output
- `-vv` - Very verbose
- `-k` - Show kernel drivers handling devices

---

## Memory Information

### free

```bash
free
free -h    # Human-readable format
```

**Purpose:** Displays amount of free and used memory (RAM and swap).

**Key Information:**

- Total memory
- Used/free memory
- Shared memory
- Buffer/cache
- Swap usage

---

### dmidecode (DMI/SMBIOS Data)

```bash
sudo dmidecode --type memory
```

**Purpose:** Reads system DMI table to display hardware information including DIMM modules.

**Common Types:**

- `memory` - RAM modules
- `processor` - CPU details
- `bios` - BIOS information
- `system` - System information

**Use Case:** Detailed memory module information (size, speed, manufacturer, slots).

---

## Graphics & OpenCL

### clinfo (OpenCL Information)

```bash
clinfo
```

**Purpose:** Displays detailed information about OpenCL platforms and devices available on the system.

**Use Case:** Check GPU compute capabilities, OpenCL version support, and available compute devices.

---

## Power Management

### upower

```bash
upower -i /dev/device_path    # Device info
upower -d                      # Dump all info
```

**Purpose:** Shows power management information for devices, especially batteries.

**Key Information:**

- Battery state and percentage
- Time to empty/full
- Power consumption
- Device statistics

---

## Network Information

### ifconfig (Legacy - Deprecated)

```bash
ifconfig
```

**Purpose:** Configure and display network interface parameters.

**Note:** Now replaced by `ip` command in modern systems.

---

### ip (Modern Alternative)

```bash
ip addr show          # Show IP addresses
ip link show          # Show network interfaces
ip route show         # Show routing table
```

**Purpose:** Modern replacement for ifconfig with more capabilities.

---

## GUI Tools

### hardinfo

```bash
hardinfo
```

**Purpose:** Graphical system information and benchmark tool. Provides a user-friendly interface to view hardware details, system information, and run benchmarks.

**Features:**

- Hardware overview
- Benchmarking tools
- Sensors monitoring
- Network information

---

## Quick Reference Summary

|Task|Command|
|---|---|
|Complete hardware scan|`hwinfo` or `lshw`|
|CPU information|`cat /proc/cpuinfo`|
|Memory (RAM) usage|`free -h`|
|Memory module details|`sudo dmidecode --type memory`|
|Block devices & partitions|`lsblk`|
|Disk space usage|`df -h`|
|Disk performance|`sudo hdparm -Tt /dev/sda`|
|I/O statistics|`iostat -dx`|
|PCI devices|`lspci`|
|GPU/Display card|`lshw -c display`|
|OpenCL capabilities|`clinfo`|
|Power/Battery info|`upower -d`|
|Network interfaces|`ip addr show`|

---

## Exam Tips

1. **Root Privileges:** Many commands require `sudo` (dmidecode, hdparm, etc.)
2. **Output Formats:** Know the `-h` (human-readable) flag for commands like `free` and `df`
3. **Filtering:** Commands like `lshw` support class filtering with `-c`
4. **Modern vs Legacy:** Know that `ip` replaces `ifconfig` in modern Linux
5. **proc Filesystem:** `/proc/` contains runtime system information
6. **Device Naming:** Understand `/dev/sda`, `/dev/sdb` conventions for storage devices

---

## Additional Notes

- Most commands can be combined with `grep` for filtering specific information
- Use `man <command>` to access detailed manual pages
- Many commands support `-v` or `-vv` for verbose output
- JSON/XML output options available in many modern tools