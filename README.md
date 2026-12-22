# My home security lab

[Mihael Baazov](https://github.com/Agent1b) · [Research portfolio](https://agent1b.github.io/) · [LinkedIn](https://www.linkedin.com/in/michael-baazov-63571b3b6/)

I back up my photos to Nextcloud and use a Samba share on my Windows PC. Both run on the same Ubuntu server. A Raspberry Pi 4 handles DNS for the devices at home.

One of the first things I check when a page won’t load is the Pi-hole query log. Did the Pi block the domain? If the request never reached the Pi, I’d check which DNS server the device is using.

## What runs where

| Machine | What I use it for |
| --- | --- |
| Raspberry Pi 4 · 4 GB | Pi-hole for DNS filtering, Unbound for recursive lookups and FileBrowser for file management |
| Ubuntu Server 24.04 LTS | Nextcloud for sync and backups, Samba for file sharing, Apache and MariaDB for Nextcloud |
| Windows 11 PC | Daily work, security research and access to the Samba share |

The server runs on bare metal. I keep Ubuntu on a 238 GB SSD and the data on a separate 931 GB drive. The 100 GB Samba share shows up as `Z:` on my PC.

## What I check in the logs

| Question | Where I look |
| --- | --- |
| Did a device ask for a blocked domain? | Pi-hole query log on the Pi |
| Did someone repeatedly fail to sign in over SSH? | Authentication logs and Fail2ban on Ubuntu |
| Was there a pattern of connection attempts across ports? | UFW logs and PSAD on Ubuntu |
| Did CrowdSec flag that IP? | CrowdSec on Ubuntu |
| Did a service stop around the same time? | Cockpit and system logs on both hosts |

## Access and filtering

I run UFW on both Linux hosts. The Pi handles local DNS requests and hosts the Pi-hole dashboard. The Ubuntu server accepts local connections to Nextcloud and Samba. I use SSH and Cockpit for administration. Samba requires an account.

For remote access I use Tailscale. I haven’t set up port forwarding on the ISP router.

Pi-hole uses the StevenBlack hosts list and the HaGeZi Pro and Threat Intelligence feeds. Unbound handles recursive DNS queries on the Pi.

## Restoring files from Nextcloud

On November 4, 2026, I restored my project files to my Mac from a backup on Nextcloud. The backup was about 77 GB, split into 577 parts. The download script checked the SHA-256 checksum of each part before I unpacked the files.

## What’s still on the list

- [ ] Add a dedicated router for VLAN segmentation.
- [ ] Automate backups of the Nextcloud server itself with rsync or BorgBackup.
- [ ] Send logs from the home server and Raspberry Pi to Wazuh.
- [ ] Build monitoring dashboards with Prometheus and Grafana.
- [ ] Set up Homepage and Jellyfin.
- [ ] Add a honeypot on the guest network.

## Related work

[Windows detection lab](https://github.com/Agent1b/extrasploit-c2-detection-research) · An experimental Sigma rule for Run and RunOnce with six synthetic Sysmon test cases.

[Email me](mailto:michbz@proton.me) if you’ve built something similar. I’d be interested in how you handle backups and test restores.
