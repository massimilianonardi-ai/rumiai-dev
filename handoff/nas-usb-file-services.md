# NAS-USB — Samba, Cockpit and server-side file manager

Status: Active
Updated: 2026-12-20

## Goal

Turn the already validated NAS-USB VM into a usable file server: SMB access from client computers, browser-based host administration with Cockpit, and a browser-based file manager that performs filesystem operations locally on the NAS server. Preserve the existing safe storage lifecycle and energy behavior. Use existing maintained software and native distribution integration wherever practical; avoid developing a new storage stack or file manager.

## Current repository revisions

- Resumption preflight: rumiai-dev main = f438c8be35fc4274825d03aae850e4e7a5fe4dfa before this documentation checkpoint; nas-usb main and executable/test blob hashes independently rechecked and unchanged.
- Product: massimilianonardi-ai/nas-usb, main = 0874c4b433d0ed2dd44dc9efe9afe0d2629f1654 (documentation only relative to the tested release).
- Installed/tested release: v0.4.0 = c0734202e3a150e557fac78877dc16a68d2465a7.
- Exact nas-usb executable source blob: fb3648e0c081d27637f7daf9f3465a27f0646b81; permanent test blob: 17e289f6165a8cd2e3c27930194468cc5a9f1d5c.
- Previous storage task closed in rumiai-dev commit 1e4b5da9d3ce166a318bc2a5d99420565e378ca8; removed from active handoffs in 50b9eb9e2935e6b643124c79dd13b3fca36b759d. Its completed snapshot is historical evidence, not an active task.
- This task activates the former todo/nas-usb-file-services.md; do not retain parallel TODO ownership.
- Recheck current HEADs and actual VM state before deployment; the above hashes are the last known state, not substitutes for fresh retrieval.

## Applicable canonical sources

- rumiai-dev/README.md (mandatory bootstrap), RULES.md, CONSISTENCY-GATE.md, specifications/README.md, handoff/README.md.
- rumiai-dev/TESTING.md and PHYSICAL-TESTING.md for verification scope and evidence; products/README.md if an external product evaluation becomes necessary.
- nas-usb/README.md, docs/interface.md, docs/hardware-shutdown.md: operational reference, interfaces and exact validation evidence.
- nas-usb/nas-usb, nas-usb.service, nas-usb.conf, install.sh, test-nas-usb.sh: actual product behavior. Check implementation rather than assuming a capability from a name.
- Official current Samba, Cockpit, distribution and chosen file-manager documentation before selecting package versions or deploying configuration. Current product research and package availability are not yet established.

## Fixed task-local choices and scope

- Samba and Cockpit are the requested products. File-manager product remains to be selected. Prefer a maintained existing server-side web file manager; no custom development unless a demonstrated gap and explicit decision justify it.
- Run the services on the NAS-USB Ubuntu VM, close to the local filesystems. Proxmox and Home Assistant remain independent. Do not mount the same disks from another VM or a second filesystem manager.
- Existing storage architecture: multiple individual USB disks, independent filesystems mounted under /srv/nas; no pooling, RAID, mergerfs, automatic formatting, repair, relabeling or fstab-based duplicate mounts.
- Retain v0.4.0 CLI, configuration keys, label collision policy, RO default and proven PCI lifecycle. Do not reopen NAS-USB design or alter product code without a concrete integration requirement and operator authorization.
- Preserve operator control of per-volume RO/RW transitions. Do not implicitly grant RW by changing Samba settings, switching mount mode or using a privileged file manager.
- Home Assistant VM power management is already implemented, per explicit operator clarification on 2026-12-20. Smart-plug orchestration was never included and is now considered unnecessary: the powered hub and stopped disks already meet the shutdown objective. The operator can optionally manage the plug independently. No HA implementation, token changes, device discovery or smart-plug task is required. Remove the obsolete TODO; do not reopen it in this task.
- Jellyfin, other media services, a bespoke graphical NAS-USB control panel, external/public exposure, storage redesign and automated SMART/power monitoring are not in the current scope.
- Current authorization is to activate and document the new task, not to install packages, edit the VM or commit implementation changes in this chat. The next chat should begin with a concrete plan and read-only inventory, then implement incrementally within operator-approved choices.

## Validated starting environment

Reference VM named nas-usb, Ubuntu Server 26.04.1 on Proxmox/GMKtec, dedicated AMD USB controller 1022:151e passed through to guest BDF 0000:01:00.0, xhci_hcd. Powered Amazon Basics 10-port USB hub with three cascaded hubs per USB speed. Guest login admino. Do not infer guest IP address, LAN subnet, Proxmox VM ID, firewall rules, current accounts, exact OS package versions or credentials; verify only the facts needed for deployment. No credentials in handoff or repository.

NAS-USB 0.4.0 service installed at /usr/local/sbin/nas-usb; /etc/nas-usb/nas-usb.conf; systemd unit nas-usb.service. Last observed enabled and active, successful automatic boot. Actual deployed config:

```ini
controller=0000:01:00.0
startup_wait=15
standby_minutes=30
wake_timeout=30
gid=0
on_start=pci-bind
on_stop=standby-all pci-unbind
```

This is the deployment configuration, not a change to product defaults. 89/89 simulated tests passed on reference VM and hosted runner; 28/28 functional steps exercised successfully on reference VM. Shutdown with hub still powered: all hub port LEDs and enclosure LEDs off, all HDD platters stationary, explicitly confirmed by operator. VBUS and observation duration not measured. Full automatic startup restored both RO volumes; no executable code changed during validation. No need to repeat the previous hardware campaign.

Last observed inventory, only an example of a previous boot (re-discover live before using device paths):

| Physical port | USB position | Device at last boot | Filesystem | Label | UUID | Last mount |
|---|---|---|---|---|---|---|
| 1 | usb:9-1.3 | /dev/sdb1 | NTFS | Movie | 84682FAB682F9B46 | /srv/nas/Movie |
| 10 | usb:9-1.4.4.4 | /dev/sdc1 | NTFS | Movie | F60CA5DF0CA59ADF | /srv/nas/Movie--F60CA5DF0CA59ADF |

Both disks ST9500325AS. Other test disks and supported filesystems may be attached later. Internal guest disk is excluded. Disk names, diskseq, USB bus IDs and duplicate-label assignment can change across PCI bind or reboot. The two Movie mount paths swapped ownership during validation and later swapped back. The operator deliberately accepted existing discovery-order naming, with stable unique labels/links the operator's responsibility. Do not make a plain label or kernel name a persistent authorization boundary or silently point a named share at a different UUID.

## Acceptance scenarios

1. Authorized LAN client connects via SMB and browses explicitly exposed mounted content; files can be read from RO media; writes fail without altering media or writing to the VM's root filesystem. Unauthorized users cannot access it.
2. Operator explicitly enables RW for a backed-up test volume using the existing NAS-USB interface, and only the authorized account/share can create, rename and delete test files; returning RO or unmounting removes write access. Permissions remain correct for both synthetic and native filesystem ownership.
3. Operator accesses Cockpit over authenticated HTTPS to inspect system health, logs, network and service status. Cockpit remains usable when NAS-USB storage is stopped or missing. No ordinary Cockpit/file-manager workflow automatically mounts, formats, repairs or remounts disks behind NAS-USB.
4. Authorized user opens the web file manager, navigates exposed media, downloads/uploads as permitted, and can copy or move files directly between permitted server-side volumes when appropriate; server-to-server filesystem I/O does not relay a large file through the browser. The UI clearly communicates RO, inaccessible, missing or failed volumes.
5. Disk absent, disabled, in hard sleep, unmounted, or mounted under a different label/UUID: clients do not accidentally see a different protected volume, create files in the bare mount directory, escape their allowed filesystem scope or bypass NAS-USB ownership.
6. With SMB sessions and file-manager operations present, orderly manual storage stop and full VM shutdown quiesce consumers before storage cleanup. If a volume remains busy, fail safely and diagnose; no forced/lazy unmount, forced PCI disconnect or automatic smart-plug cutoff. On subsequent startup, services recover without operator repairing the mount tree.
7. Idle clients/services do not introduce unnecessary periodic reads that prevent the configured 30-minute ATA standby from working. Validate reasonable idle behavior with real clients; do not promise every external bridge reports ATA state correctly.

## Working design — not yet approved implementation

### A. Permissions and volume identity (resolve first)

- Root mount directory /srv/nas is root:root mode 0755. Underlying unmounted volume directories are root-owned mode 000. Never relax those bare-directory permissions to fix client access; never run routine SMB/file operations as root.
- Actual FAT/exFAT/NTFS mount options in current source include uid=0,gid=$gid,fmask=0117,dmask=0007 (nominal files 0660/directories 0770); current gid=0 means an ordinary account may be unable to read the test volumes. Confirm actual modes and mount options via stat/findmnt. Ext/XFS retain native ownership and permissions. Do not add a user to root group or recursively chmod/chown entire disks.
- Candidate: dedicated unprivileged NAS access group with deliberate numeric GID, selected member accounts, configure existing gid setting after approval and remount through NAS-USB. Native-filesystem ACL/permissions require separate deliberate decisions. A shared GID alone does not establish per-user isolation. If per-volume access restrictions are needed, enforce them in both Samba and web file manager and verify against actual mount identity.
- Choose intended access model with operator: single trusted user versus multiple, read-only sharing versus writable shares, all intended media versus explicit volume/subdirectory allowlist; whether technical partitions (e.g. ESP) must be excluded from consumers. Storage discovery and publication are distinct. Avoid assuming every managed mount should be exposed.
- Decide how stable named shares should refer to volumes: unique operator-controlled labels, verified UUID-to-path mapping, or generic browsing if all members are equally authorized. Prefer the least complex safe approach. No new persistent per-disk state in NAS-USB by default.
- SMB write authorization is additional to filesystem permissions and actual mount mode; a RW Samba share cannot override a RO kernel mount. Check stale handles and reconnects when mount identity changes. No bind-mount proliferation, containers with hidden mount namespaces or parallel automounts without verified need.
- Avoid relying on NAS-USB ActiveState alone: startup can succeed with scan errors or zero discovered disks; actual mounted volume and ownership must be verified before publication.

### B. Samba

- Use standard Ubuntu package/service integration if available. Inventory existing packages and smb.conf before installation; verify distro version and upstream docs. Back up existing configuration before edits.
- Design authenticated SMB2/3 access on intended LAN only; no unauthenticated guest or SMB1 by default, no internet exposure. Resolve accounts/groups, share names, browse behavior, read/write policy, masks, symlink restrictions and relevant client OS with operator. Do not invent passwords or place them in commands/logs/repository.
- Compare a single share rooted at the NAS mount tree against per-volume shares. Generic root share is only appropriate if every exposed volume is intended and equally authorized. Make absent media fail closed. Verify root is not writable by client identities and the inaccessible bare mount directories remain protected.
- Keep configuration minimal and readable; use testparm, authenticated smbclient and at least one real client. Check effective config, listeners/firewall, RO write denial and authorized RW test on backed-up data. Do not change NAS-USB mount policy merely to make SMB work.
- nas-usb.service already has Before=smbd.service nmbd.service. This orders jobs in the same systemd transaction; it does not by itself cause an independent nas-usb stop to stop Samba. Verify actual installed Samba unit names, dependencies, socket activation and session handling. Evaluate native unit drop-ins/PartOf/Requires/BindsTo only as needed and only after checking semantics for manual stop, restart, failed start, no disks and reboot. Do not assume one directive solves per-volume busy operations.

### C. Cockpit

- Install and use the standard distro-supported Cockpit package; verify current packaging, socket, access URL, TLS/trust, firewall and PAM/account policy before exposing it. Keep administrative authentication distinct from ordinary file sharing.
- Cockpit is host administration, not the owner of the storage lifecycle. It should remain available even when nas-usb.service is inactive/failed. Do not tie Cockpit's entire socket/service lifetime to NAS-USB. Evaluate whether storage-management UI or any optional plugin could activate competing operations; avoid using it to mount/reformat disks.
- Determine whether existing Cockpit facilities (system services, terminal, logs) already satisfy administrative control of NAS-USB without a bespoke extension. Do not provide blanket sudo to a file-manager service account.
- Evaluate supported Cockpit file-management extensions if useful, but do not assume one is maintained or supports the required permissions, server-side copy and lifecycle behavior.

### D. Web file manager selection

Research current maintained options against official documentation and repository release/security activity. No product chosen yet. First candidate to assess: upstream Cockpit Files (https://github.com/cockpit-project/cockpit-files); check package availability, copy/move semantics and whether the administrative filesystem scope is acceptable. A restricted standalone file manager remains an alternative. This is a candidate, not an adoption decision. Evaluate a few concrete candidates, including Cockpit-integrated versus standalone local web service where appropriate, rather than installing several competing products blindly.

Criteria: installability on current Ubuntu, maintenance/security and licensing; authentication and least privilege; local filesystem paths and explicit permitted roots; ability to use effective Unix identity/group or reliably enforce access boundaries; RO/RW behavior; path traversal and symlink protection; server-side copy/move between local volumes, progress/error handling for large files, cancel and partial failure handling; browser upload/download, rename/delete, usability; no mandatory full-tree indexing, previews or idle scans that continually wake HDDs; lifecycle/session quiescence and systemd integration; resource usage, upgrade/backup and ease of operation. Prefer native package/binary/systemd where practical. Existing third-party implementation language is not a reason to reject a suitable product. Do not introduce a container or application stack solely for fashion; if needed, explicitly validate mount propagation and namespace safety.

Start with read-only browsing, then approved writable tests. Use test data for copy/move/delete; cross-filesystem moves are not assumed atomic. Never let privileged file-manager operations write to /srv/nas when the target volume is unmounted. Keep application state on the VM system disk, not a removable NAS volume. Ensure UI doesn't expose OS root or arbitrary paths to file-only users.

### E. Integrated lifecycle and safety

Proposed responsibility split:

```text
Home Assistant / Proxmox — existing VM power control
         |
Ubuntu VM / systemd
    NAS-USB — exclusive owner of disk mount and power lifecycle
         |
    /srv/nas — actual mounted filesystems and RO/RW semantics
         |
    Samba + unprivileged file manager — consumer access only
    Cockpit — independent host administration
```

Resolve ordering and readiness before relying on boot or shutdown with consumers. For VM shutdown, stop or quiesce file services and release open handles/jobs before NAS-USB unmount; preserve the already validated temporary mount-unit ordering (Before=nas-usb.service) and PCI stop policy. Verify with actual journals, not just unit declarations. Manual stop/restart and individual disable/remount may encounter busy clients: decide practical maintenance workflow, disconnect/finish jobs deliberately and retry, never force the disk off. Starting consumers while a disk is absent must be safe and usable according to chosen policy. Do not require stopping Cockpit just to shut down disks.

Known systemd caveat from physical test: nas-usb stop returned 0 while ExecStopPost returned 1 and ActiveState was failed because a volume was busy; other volume unmounted, no standby-all or pci-unbind executed, both devices remained connected. Inspect status, Result, actual mounts and journal. VM stopped is not in general proof of successful cleanup. Do not assume an exit code or service state proves physical disk safety.

## Completed

- Prior NAS-USB storage task formally closed; exact revision and hardware evidence retained in product docs.
- Operator clarified Home Assistant VM power management already implemented; smart-plug control not required. Obsolete Home Assistant TODO removed, not activated.
- User requested this new independent task and a detailed handoff for another chat.
- No package installation, product changes, Samba share configuration, Cockpit setup, file-manager selection, account/group changes or new physical integration tests have been performed in this work unit.

## Current state

Storage validated and installed; last known service active and enabled with PCI policy. Actual live software inventory, IP/subnet, users/groups, backups, client requirements and share model are unknown. All three file-service workstreams remain to be designed and deployed. Resumption preflight confirmed the source baseline; live VM inventory remains pending because no direct VM session is available in this chat. Operator will run the non-mutating storage/service inventory. No deployment or new validation has occurred. Use this one handoff for the integrated acceptance lifecycle unless a genuinely independent workstream needs splitting later.

## Next action

Perform fresh mandatory preflight, then a short read-only baseline inventory on the NAS VM and resolve the access/share model before installation. Start with existing Samba/Cockpit status and native package candidates, current effective mount modes/identity and group ownership. Suggested diagnostic commands (adapt to actual host; no mutating commands, credentials or private keys):

```sh
cat /etc/os-release
uname -m
nas-usb --version
sudo cat /etc/nas-usb/nas-usb.conf
sudo nas-usb list
sudo nas-usb status
lsblk -o NAME,MODEL,TRAN,FSTYPE,LABEL,UUID,MOUNTPOINTS
findmnt -rn -o TARGET,SOURCE,FSTYPE,OPTIONS
ls -ld /srv/nas /srv/nas/*
id
ip -br address
ip route
systemctl list-unit-files 'smbd*' 'nmbd*' 'samba*' 'cockpit*'
systemctl cat nas-usb.service
systemctl show nas-usb.service -p ActiveState -p SubState -p Result -p UnitFileState -p Before -p After
sudo ss -lntup
apt-cache policy samba smbclient cockpit cockpit-files
```

Limit shared output to relevant LAN/config facts; never request passwords or token material. Only read existing smb.conf/testparm if installed; redact any sensitive values before sharing. Establish whether existing file services already run rather than assuming a pristine VM.

Suggested execution sequence once requirements are settled:
1. Baseline and agreed permissions/share model; backup config; verify safe group access and actual RO state.
2. Samba minimal deployment and client tests.
3. Cockpit administrative deployment and access/security checks.
4. File-manager shortlist, explicit selection and isolated deployment; read-only then controlled RW test.
5. Integration of readiness, stop/start and manual maintenance behavior; test absent/duplicate volume, busy file operation and consumer quiescence.
6. Full orderly Proxmox VM shutdown/start with services enabled and hub powered, preserving prior disk-stop result; validate real client reconnects and logs.
7. Publish concise reproducible setup/configuration, rollback and operating notes at the appropriate owner; record actual versions, revision-specific tests and operator VM evidence; close handoff only after acceptance. Avoid modifying the validated product repo to hold deployment-specific secrets or unrelated setup.

## Blockers / open questions

- Who should have access, which client OS/devices, which shares/volumes and who may write? Is a single trusted user/group sufficient?
- Whether duplicate labels will remain in production; for per-volume stable shares choose identity policy with operator before publication.
- Current package availability, any existing Samba/Cockpit configuration, firewall/LAN scope, HTTPS trust and actual Unix permissions/GID. Verify read-only before making changes.
- File manager product not selected; research current options and verify required server-side operation and authorization behavior.
- Exact consumer quiescence mechanism and safe behavior for missing disks, manual stop/restart and per-volume disable/remount must be designed and tested. No known blocker in base storage implementation.
