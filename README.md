# Linux Systems Mastery & Disaster Recovery Suite (v2.0)

An interactive, single-file browser training lab and simulated Linux production environment (`sysadmin@prod-node01`) aligned with **RHCSA**, **LFCS**, and **CompTIA Linux+** objectives. Built with zero external dependencies—open the HTML file in any modern browser to learn, run commands, break and recover simulated production services, and export a working system audit script.

---

## Key Features

- **3-Pane Interactive Workspace:**
  - **Curriculum Navigator:** Tracks completion status across 8 modules and 16 hands-on labs.
  - **Plain-English Lesson Reader:** Breaks down concepts using real-world analogies, flag-by-flag command anatomy, common rookie traps, and step-by-step walkthroughs.
  - **Sandboxed Virtual Filesystem & Pipe Engine:** Supports multi-stage piping (`|`), sequential chaining (`&&`), output redirection (`>`, `>>`, `2>/dev/null`), command history (`↑`/`↓`), `Tab` path autocompletion, and an interactive `vim` modal editor.
- **Production Break-Fix Incident Simulator (4 Scenarios):**
  - **Incident Alpha:** Resolve an Nginx port 80 collision caused by a rogue process.
  - **Incident Beta:** Diagnose and clear 100% inode exhaustion (`df -i`) while disk space (`df -h`) still appears free.
  - **Incident Gamma:** Recover a broken `/etc/fstab` UUID mount using `blkid`, `vim`, and `mount -a`.
  - **Incident Delta:** Hunt down and remediate an unauthorized SUID privilege-escalation binary.
- **Capstone Toolkit & Portfolio Export:**
  - Compiles a runnable `/opt/sysmaster/bin/sysmaster-audit` health and security audit script as you complete labs.
  - Exports both `sysmaster-audit.sh` and a Markdown competency portfolio (`Linux_Mastery_Portfolio.md`).
- **Automatic Local Persistence:** Saves lab progress, virtual filesystem state, and command history automatically via `localStorage`.
- 
## Curriculum Overview (8 Modules / 16 Labs)

| Module | Topics & Core Commands Covered |
| :--- | :--- |
| **01. Navigation, Links & Streams** | Canonical path tracing (`readlink -f`, `realpath`), symbolic vs. hard links (`ln -s`), stream parsing (`sed -i`, `awk`, `cut`) |
| **02. Users, Groups & Permissions** | Octal permissions (`chmod 750`), ownership (`chown`), user provisioning (`useradd`), `sudo -l` auditing, POSIX ACLs (`setfacl`, `getfacl`) |
| **03. Storage, fstab & LVM** | Block device UUID inspection (`lsblk -f`, `blkid`), persistent `/etc/fstab` mounts with `nofail` (`mount -a`), live LVM expansion (`lvextend -r`, `lvs`, `vgs`) |
| **04. Services & Boot (systemd)** | Service lifecycle (`systemctl enable --now`), failure triage (`journalctl -xeu`), writing custom `.service` units and reloading daemons (`daemon-reload`) |
| **05. Process & Memory Forensics** | RAM/swap inspection (`free -h`), port socket tracing (`lsof -i`), graceful vs. forced signals (`kill -15` / `kill -9`), syscall & kernel forensics (`strace`, `dmesg`) |
| **06. Networking, Firewall & SSH** | Modern socket inspection (`ip a`, `ss -tulpn`), lockout-safe firewalling (`ufw allow 22/tcp` before `ufw enable`), SSH hardening (`sshd -t`, `PermitRootLogin no`) |
| **07. Disaster Recovery & Audits** | Live USB rescue mounting (`mount --bind`, `chroot /mnt`, `grub-install`), SUID backdoor detection (`find / -perm -4000`, `chmod u-s`), cron auditing |
| **08. Pipes, Redirection & Containers** | Multi-stage log forensics (`grep` \| `awk` \| `sort` \| `uniq -c`), `$PATH` engineering, Mandatory Access Control (`aa-status`, `getenforce`), rootless containers (`podman ps`) |

---

## Quick Start

1. **Clone or download** this repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   xdg-open linux_mastery_suite_v2.html
   .
├── linux_mastery_suite_v2.html   # Standalone interactive learning lab & virtual Linux sandbox
└── README.md                     # Project documentation
