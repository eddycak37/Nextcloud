# Nextcloud: A Historical Homelab Installation

> [!NOTE]
> This repository documents a previous Nextcloud installation. It is not a guide to a currently running service: I have since retired Nextcloud from my homelab and use Copyparty for file sharing.

## How to read this README

The background sections explain Nextcloud and the responsibilities that come with self-hosting. The first-person sections describe what I installed, tried, and learned. Setup values, problems, and workarounds are historical notes from my own installation, not current instructions or universal recommendations; consult the official documentation before planning a new deployment.

## Contents

- [How to read this README](#how-to-read-this-readme)
- [My personal cloud experience](#my-personal-cloud-experience)
- [What is Nextcloud?](#what-is-nextcloud)
- [Historical installation environment](#historical-installation-environment)
- [Historical installation](#historical-installation)
  - [Default installation](#default-installation)
  - [TurnKey Linux installation](#turnkey-linux-installation)
  - [Initial Nextcloud configuration](#initial-nextcloud-configuration)
  - [Problems I encountered](#problems-i-encountered-with-the-default-installation)
  - [Advanced installation](#advanced-installation)
- [Post-installation notes](#post-installation-configuration-and-troubleshooting)
- [Applications and features I explored](#applications-and-features-i-explored)
- [Storage, backups, and security lessons](#storage-backups-and-security-lessons)
- [Historical dashboard](#historical-dashboard)
- [What I learned and why I retired Nextcloud](#what-i-learned-and-why-i-retired-nextcloud)
- [Other homelab projects](#other-homelab-projects)
- [References](#references)

## My personal cloud experience

I wanted a self-hosted alternative to services such as Dropbox: a place where my files would live on infrastructure under my control, rather than relying entirely on an external cloud provider. My goal was to access files from my devices, upload scans directly from my phone, and keep personal documents together without emailing them to myself or moving them around on USB drives.

I have used USB drives for years to transfer and back up files. I even had two drives stolen, both containing personal files. Clumsy Eddy, indeed. That experience reinforced how important it is to store files reliably and securely. A self-hosted cloud seemed like a convenient way to keep my files accessible in one place, but I still needed proper backups; convenience and synchronization are not a backup plan.

## What is Nextcloud?

[Nextcloud](https://nextcloud.com/) is an open-source, self-hosted file and collaboration platform. It provides file storage, synchronization, and sharing through a web browser and supported desktop and mobile apps. Additional apps can add features such as calendars, contacts, photo management, and document editing.

With a third-party cloud provider, that provider operates the storage infrastructure. With self-hosting, you operate the server and choose where its data is stored. That gives you more direct control, but also makes you responsible for updates, backups, security, and availability. Self-hosting does not automatically make data private or secure; those depend on how the service and its infrastructure are managed.

```mermaid
flowchart LR
    Devices["Mobile and desktop devices"] <-->|"Authorized access and synchronization"| Server["Nextcloud server"]
    Server <-->|"Manages file access"| Storage["Server storage"]
```

The server mediates access to stored files and synchronizes them with authorized devices. If the server or its storage is unavailable, that convenience can be unavailable too.

## Historical installation environment

I originally installed Nextcloud on a virtual machine in [Proxmox VE](https://www.proxmox.com/en/products/proxmox-virtual-environment/overview), using a community helper script. The VM booted a [TurnKey Linux](https://www.turnkeylinux.org/) appliance, a Debian-based ready-to-use foundation for applications such as Nextcloud.

This is the method I used at the time, not necessarily the best choice for a new installation today. Community scripts, TurnKey images, and their installation workflows can change. Before deploying anything, review the current script and the official Nextcloud installation documentation.

## Historical installation

The values below record the configurations I chose during my installation. They are historical examples, not current recommendations or universal requirements.

| Component | Default installation | Advanced installation |
|---|---:|---:|
| Machine type | i440fx | q35 |
| Virtual disk size | 12 GB | 115 GB |
| CPU cores | 2 | 2 |
| Memory | 2048 MB | 4096 MB |
| MTU | Default | Default |

### Default installation

The community script created the VM with its default resource allocation. My process was:

1. Sign in to the Proxmox host and review the current [Nextcloud VM helper script](https://community-scripts.github.io/ProxmoxVE/scripts?id=nextcloud-vm).
2. Read the available installation modes and select the default configuration.
3. Review the proposed VM resources before creating the VM.
4. Open the VM console after creation and continue through the TurnKey Linux installer.
5. Configure the operating system and Nextcloud foundation in the guest.
6. Complete the initial Nextcloud setup, then access it using the configured address.

The current script describes an installer image that is completed from the VM console. Its options and workflow may differ from what I saw.

### TurnKey Linux installation

The installer offered guided disk partitioning. I chose **Guided - use entire disk and set up LVM** because that was the approach in a tutorial I followed. LVM (Logical Volume Manager) manages storage as flexible logical volumes rather than requiring every filesystem to map directly to a fixed partition.

The installer then asked which disk to use, whether to write the partition changes, and whether to install the GRUB bootloader. I completed the initial system configuration and rebooted the VM.

In my original setup, the VM showed two virtual disks. My old notes identified the installation target as `sda` and a secondary disk of about 828 MB as `sdb`—that was my interpretation of that particular VM layout, not a general rule. I detached and removed the secondary disk after installation because I believed it was needed for the VM to boot from the installed system.

> [!WARNING]
> Do not detach, delete, or repartition a disk based on this historical note. Appliance and installer layouts vary. Back up important data, identify each disk, and confirm where the operating system and data live before changing virtual hardware.

> [!TIP]
> Read each installer prompt and verify the selected disk before confirming changes. Understanding what a step will modify is safer than following a tutorial blindly.

### Initial Nextcloud configuration

After rebooting, I set the administrator credentials, completed the initial system setup, and configured the address used to reach Nextcloud. The trusted domain must match the hostname or IP address through which you actually access the service. For documentation examples only, an address might look like `192.0.2.10`; do not publish your real private address or administration URL.

The setup also offered optional API-key and email configuration, security updates, and a final reboot. I applied the offered updates and then accessed the service using its configured address. Your installation may present different prompts depending on its versions and deployment method.

### Problems I encountered with the default installation

#### Limited storage

My default installation showed about **8.10 GB** of total available storage. About **3.30 GB** was already occupied, leaving roughly **4.81 GB** free. These are historical observations from my installation, not Nextcloud's storage requirements. That amount of remaining space was too little for the files and applications I wanted to keep there.

#### Unreliable router-connected external storage

I hoped to use an SSD attached to my TP-Link router through its USB-sharing feature. I configured Nextcloud's external storage support to connect to it over FTP. The mount initially appeared and I could access it, but the connection repeatedly dropped. Those disconnects interrupted synchronization from my other devices and generated errors.

I then connected the SSD to my ThinkPad and tried mounting it directly to the VM. The disconnections continued. I suspected the enclosure at the time, but I never established the actual cause. The practical lesson for me was that a drive being reachable over FTP is not necessarily reliable enough for continuous synchronization.

#### Why I reinstalled

I eventually removed the original VM and chose the advanced configuration so I could allocate more storage directly to it. This was the choice I made after my own troubleshooting; it is not a universal fix for external-storage problems.

### Advanced installation

I kept the same general TurnKey Linux installation process and changed the VM resources to suit my intended use.

#### Storage allocation

I allocated a **115 GB** virtual disk, hoping to make more room for files and applications. My original notes recorded about **65.32 GB used out of 97.38 GB** at that time. The Proxmox `local-lvm` pool showed about **148.77 GB available** before accounting for the Nextcloud VM, so this allocation also reduced room for other VMs and containers. I estimated that my then-current files would use around 50 GB.

These figures describe that installation at that point in time; they are not current measurements. Storage has several layers:

- **Virtual disk size** is the capacity presented to the VM.
- **Proxmox storage** is the pool backing that virtual disk and is shared with other workloads.
- **Filesystem capacity** is the portion of the guest disk configured for its partitions and filesystems.
- **Free space for Nextcloud** is what remains on the filesystem after the operating system, applications, and data use their space.

Increasing a VM's virtual disk does not necessarily expand its partition or filesystem. Check the current Proxmox and guest layout, and complete any required expansion steps before expecting Nextcloud to use additional space.

#### Memory allocation

I increased RAM from **2 GB to 4 GB** because I had seen relatively high use during updates and wanted more headroom for the apps and integrations I planned to try. My notes recorded roughly **1.55–1.60 GB** of continuous use. That is a historical observation from my VM, not a benchmark or a universal Nextcloud memory requirement.

### Post-installation configuration and troubleshooting

The original README referred to a [Hake Hardware Nextcloud post-installation guide](https://wiki.hakedev.com/docs/proxmox/nextcloud-post-install/), a third-party resource rather than official Nextcloud documentation. I could not verify that URL during this update, so treat it as an unverified historical reference. The guide had covered SSH access, updates, and troubleshooting; I also used Termius as my SSH client at the time.

#### Finding the PHP configuration

The guide's `php.ini` path did not match my installation. I investigated and found that my PHP configuration layout differed. My historical workaround was to change the service reference from `fpm` to `apache2` while locating the relevant configuration file.

That was specific to my deployment and the command I was following, not a universal command or fix. PHP configuration paths depend on the PHP version, web server, and installation method. Identify the configuration files used by your own system before editing them. Nextcloud's [Administration Manual](https://docs.nextcloud.com/server/latest/admin_manual/) is the appropriate starting point for current server guidance.

#### AppAPI administration warning

I also encountered an AppAPI daemon warning in the Nextcloud administration settings. Community discussions led me to a workaround for my installation: disabling the AppAPI app removed the warning I was seeing.

This is a historical workaround, not a general recommendation. First determine whether AppAPI is required by your deployment, then consult current Nextcloud documentation before changing or disabling an app.

### Applications and features I explored

I tried these apps and integrations to see how Nextcloud could support my files and day-to-day tasks. This list records what I explored; it does not mean they are still installed, supported, or compatible with current Nextcloud releases.

| Application or feature | Purpose and how I used or considered it |
|---|---|
| External storage support | Connect external storage locations. I hoped to keep my music library outside the VM's main storage, but the router-connected drive continued to disconnect. |
| Calendar | Keep appointments, tasks, and important dates available across devices. I also explored importing calendar files. |
| Audio Player | Play audio files that were not part of my main music library. |
| Automated media conversion | Convert supported uploaded media using FFmpeg support. |
| Camera RAW Previews | Generate previews for supported camera RAW files. |
| DeepL Translation | Add translation integration using a DeepL API key. I also considered its connection to Nextcloud Assistant. |
| G DATA Antivirus | Scan files for potentially malicious content. |
| LibreSign | Explore electronic signing for documents, including PDFs. |
| Maps | Display supported location information from photos when geolocation data was present. |
| Memories | Add photo-management features. |
| Music | Use a dedicated music player for my main music library, separate from the Audio Player. |
| ONLYOFFICE | Edit documents, spreadsheets, and presentations. |
| PDF Viewer | View PDF files within Nextcloud. |
| Passwords | Explore password management in Nextcloud alongside Bitwarden, which I used and recommended at the time. I had previously used 1Password, though I no longer remember why I switched. |

Application compatibility depends on the Nextcloud server version and each app's maintenance status. Check the current [Nextcloud App Store](https://apps.nextcloud.com/) and app documentation before installing anything.

## Storage, backups, and security lessons

My external-storage experience showed me that a storage mount can appear to work while still being unreliable for regular synchronization. Plan storage capacity before deployment, and monitor the Proxmox pool as well as the guest filesystem; they are related but not interchangeable.

Synchronization keeps copies aligned across devices, but it can also synchronize accidental changes or deletions. It is not a substitute for an independent backup. A self-hosted Nextcloud deployment still needs recoverable backups of its data, database, and configuration, stored separately from the service. Test that you can restore them. The [Nextcloud backup documentation](https://docs.nextcloud.com/server/latest/admin_manual/maintenance/backup.html) describes the components to preserve.

The following are general recommendations, not claims about measures I implemented in my historical setup:

- Keep independent backups of important files and test restoration regularly.
- Use strong administrator credentials and protect administrative interfaces.
- Keep Nextcloud and its apps updated; check compatibility before upgrading.
- Protect API keys and passwords rather than publishing or reusing them.
- Use HTTPS when accessing services across networks where traffic could be intercepted.
- Do not expose administrative services publicly without appropriate security controls.

Keeping a single USB drive is not a complete backup strategy. My own stolen drives were a reminder that backups need to be both independent and protected.

## Historical dashboard

This is the dashboard from my previous installation. I redacted the browser details and personal media list visible in the original screenshot before retaining it here.

![Historical Nextcloud dashboard with browser details and personal media list redacted](nextcloud_dashboard.PNG)

*A redacted screenshot from the historical Nextcloud installation; it does not indicate that the server is still running.*

## What I learned and why I retired Nextcloud

Having a personal cloud made it convenient to access files across devices, and the range of apps made Nextcloud interesting to experiment with. I also learned that reliable storage, enough capacity, tested backups, and ongoing maintenance matter just as much as the application itself.

Nextcloud is no longer part of my active homelab. I eventually replaced its file-sharing role with [Copyparty](https://github.com/eddycak37/Docker-Media-Server/blob/main/docs/applications/copyparty.md), which is part of my current Docker-based infrastructure. This is an evolution of my setup, not a criticism of Nextcloud. This repository remains a record of the installation and the lessons I learned; the configuration above is historical, and the old server should not be assumed to be running.

## Other homelab projects

- [Homelab Journey](https://github.com/eddycak37/Homelab-Journey) — An overview of my homelab and how it evolved.
- [Proxmox VE](https://github.com/eddycak37/Proxmox-VE) — My virtualization platform documentation.
- [AdGuard Home](https://github.com/eddycak37/Adguard-Home) — DNS filtering installation and configuration.
- [Tailscale](https://github.com/eddycak37/Tailscale) — Remote-access documentation.
- [Docker Media Server](https://github.com/eddycak37/Docker-Media-Server) — Documentation for my current Docker services, including Copyparty. See its [Copyparty guide](https://github.com/eddycak37/Docker-Media-Server/blob/main/docs/applications/copyparty.md) for the current file-sharing configuration; this README does not duplicate that guide.

## References

- [Nextcloud](https://nextcloud.com/)
- [Nextcloud Documentation](https://docs.nextcloud.com/)
- [Nextcloud Administration Manual](https://docs.nextcloud.com/server/latest/admin_manual/)
- [Nextcloud User Manual](https://docs.nextcloud.com/server/latest/user_manual/)
- [Nextcloud App Store](https://apps.nextcloud.com/)
- [Proxmox VE](https://www.proxmox.com/en/products/proxmox-virtual-environment/overview)
- [Proxmox VE Community Scripts](https://community-scripts.github.io/ProxmoxVE/)
- [TurnKey Linux](https://www.turnkeylinux.org/)

These resources can change over time. In particular, do not assume my historical installation steps match current Nextcloud releases or deployment recommendations.

