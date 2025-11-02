🗂️ DIY NAS Project | TrueNAS on Old PC

I repurposed an old PC (8 GB RAM, 2 HDDs) into a fully functional Network Attached Storage (NAS) using TrueNAS SCALE. The system allows seamless file sharing, backups, and media storage accessible from Windows, macOS, and other devices on the same network.

It’s connected through my MacBook’s shared internet and configured for SMB access, making it a practical and cost-effective home server setup.

💾 Features:

Local network file sharing (Windows & Mac)

TrueNAS web dashboard access

Storage pool management (Stripe / Mirror)

User and permission setup for secure sharing

Low-cost NAS using recycled hardware

🖥️ DIY NAS Project using Old PC
📌 Overview

This project demonstrates how I repurposed an old desktop PC (8 GB RAM, 2 HDDs) into a fully functional Network Attached Storage (NAS) system.
The NAS allows file sharing, data backup, and media storage across multiple devices — accessible from Windows, macOS, and Linux over a local network.

⚙️ Hardware Setup
Component	Description
Motherboard	Standard desktop board (x64)
Processor	Dual/Quad-Core CPU
Memory (RAM)	8 GB DDR3
Drives	2 × HDD (1 TB + 500 GB)
Network	Ethernet port (connected to MacBook for network sharing)
Boot Drive	120 GB SSD (for TrueNAS OS) (optional)
🧩 Software Used

TrueNAS SCALE – Open-source NAS operating system

macOS Internet Sharing – Used to provide Wi-Fi → Ethernet bridge for NAS network access

Windows SMB – File sharing protocol for connecting from other PCs

Balena Etcher / Rufus – For creating bootable installation USB

🪜 Setup Steps
1️⃣ Prepare the System

Clean install TrueNAS SCALE from USB onto the SSD.

Configure BIOS to boot from the SSD.

2️⃣ Network Configuration

Connect NAS to MacBook Air via Ethernet.

Enable Internet Sharing on MacBook:

Share connection from Wi-Fi → to computers using Ethernet.

NAS receives an IP (e.g. 192.168.2.2); verify with ping or ip a.

3️⃣ Storage Pool Setup

Log in to the NAS Web UI (e.g. http://192.168.2.2
).

Go to Storage → Pools → Add → Create new pool.

Select both HDDs:

Option A: Stripe → max storage, no redundancy.

Option B: Mirror → redundancy, half capacity.

4️⃣ Create a Shared Folder (Dataset)

Storage → Pools → Datasets → Add Dataset → name it shared_files.

Edit Permissions → set your user and enable write access.

5️⃣ Enable SMB Sharing

Sharing → Windows Shares (SMB) → Add Share → select the dataset.

Start the SMB Service (set to auto-start).

6️⃣ Connect from Other Devices

Windows:

Press Win + R, type \\192.168.2.2, press Enter.

Enter NAS username & password.

macOS:

Finder → Go → Connect to Server → smb://192.168.2.2

📂 Folder Structure (example)
/mnt/data_pool/
├── shared_files/
│   ├── documents/
│   ├── media/
│   └── backups/

🧰 Troubleshooting
Issue	Possible Fix
NAS not showing in network	Check SMB service; verify same subnet.
HDD not detected	Run lsblk or re-create pool; check cables.
No internet on NAS	Re-enable macOS Internet Sharing.
Permission denied	Edit dataset permissions and user access.
💡 Future Improvements

Add RAIDZ array for redundancy.

Enable remote access via VPN or dynamic DNS.

Use Docker/Apps on TrueNAS SCALE for media server (Plex, Jellyfin, Nextcloud).

🙌 Credits

TrueNAS SCALE – https://www.truenas.com

AOMEI / DiskGenius – for disk management tools

Sourabh Dey – Project build and documentation
