# NAS Server Build

Built a network attached storage server from scratch using Ubuntu Linux and Samba. Full implementation guide covering VMware setup, disk partitioning, Samba configuration, user management, and network access testing.

## Overview

This project documents the end-to-end process of building a functional NAS server. Everything from initial VM setup through final network share testing is covered in the implementation guide. The goal was to learn Linux server administration, networking fundamentals, and file sharing protocols by actually building the thing.

## The guide

**Start here: [docs/GUIDE.md](docs/GUIDE.md)**

The guide walks through:

- **VMware Setup** -- Creating and configuring the virtual machine environment
- **Ubuntu Installation** -- OS install and initial system configuration
- **Disk Partitioning** -- Storage layout and filesystem setup
- **Samba File Server Configuration** -- Setting up network file shares
- **User & Group Management** -- Access control and permissions
- **Network Access Testing** -- Verifying connectivity and share access from client machines

[`docs/NAS-Implementation-Guide.pdf`](docs/NAS-Implementation-Guide.pdf) is the original write-up. `GUIDE.md` follows the same steps with corrected commands (lowercase, current `parted` syntax, a read-only share that is actually read-only) and adds the setup steps the PDF skipped. Its last section lists every change.

## Tech

- Ubuntu Linux
- VMware Workstation
- GNU parted, ext4, `/etc/fstab`
- Samba (SMB file sharing)
- Linux users, groups, and permissions

## Author

**Skyler Watson** · [skylerwatson.io](https://skylerwatson.io) · [GitHub](https://github.com/swattyy)
