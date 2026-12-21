# NAS-USB — Samba, Cockpit and server-side file manager

Status: Active
Updated: 2026-12-21

## Goal

Expose the existing dynamic /srv/nas directory to authorized routed VLANs using protocols suited to two primary operator workflows: multimedia consumption (likely through Jellyfin) and reliable large-file uploads. Treat the changing directory contents as normal, not a reason to redesign storage. Select protocols before products; preserve NAS-USB storage and energy semantics. Browser-based administration and server-local file operations are supporting needs, not prerequisites for the primary workflows.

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

- Operator selected SMB and rsync over SSH as the access protocols on 2026-12-20; SSHFS is optional. NFS and other transfer protocols are not needed in the current plan. Samba and OpenSSH/rsync are the natural implementation candidates. Operator selected Cockpit + upstream Cockpit Files + 45Drives cockpit-file-sharing + 45Drives cockpit-scheduler for administration, local files, SMB configuration and server-side rsync/scripts, subject to package and integration validation. Webmin trial was rejected by operator on 2026-12-21. Operator prefers manual Samba configuration over the Webmin UI. Reassess whether a Samba GUI is needed at all; do not install 45Drives merely to supply a GUI. Operator explicitly authorized a disposable trial of all four previously selected Cockpit components on 2026-12-21; final adoption remains open. No custom development without demonstrated need and explicit approval.
- Operator agreed to the installation hierarchy: native Ubuntu APT/Backports, compatible upstream DEB packages, then build from tagged stable sources where required. Prefer building DEBs for final deployment; operator explicitly permits upstream direct make install for this disposable trial to avoid unnecessary packaging work. Exact package candidates and compatibility remain to be verified. No update automation approved. Webmin trial ended; previous hierarchy remains applicable to other packages.
- Run the services on the NAS-USB Ubuntu VM, close to the local filesystems. Proxmox and Home Assistant remain independent. Do not mount the same disks from another VM or a second filesystem manager.
- Existing storage architecture: multiple individual USB disks, independent filesystems mounted under /srv/nas; no pooling, RAID, mergerfs, automatic formatting, repair, relabeling or fstab-based duplicate mounts.
- Retain v0.4.0 CLI, configuration keys, label collision policy, RO default and proven PCI lifecycle. Do not reopen NAS-USB design or alter product code without a concrete integration requirement and operator authorization.
- Preserve operator control of per-volume RO/RW transitions. Do not implicitly grant RW by changing Samba settings, switching mount mode or using a privileged file manager.
- Home Assistant VM power management is already implemented, per explicit operator clarification on 2026-12-20. Smart-plug orchestration was never included and is now considered unnecessary: the powered hub and stopped disks already meet the shutdown objective. The operator can optionally manage the plug independently. No HA implementation, token changes, device discovery or smart-plug task is required. Remove the obsolete TODO; do not reopen it in this task.
- Jellyfin is the likely media consumer and its storage-access behavior is in scope for protocol selection; installation/location of the media server is not yet decided. A bespoke graphical NAS-USB control panel, external/public exposure, storage redesign and automated SMART/power monitoring remain outside scope.
- Operator rejected Webmin on 2026-12-21 because of poor navigation and Samba share creation usability; intends to restore pre-installation VM snapshot. No further Webmin installation or tests. Do not publish production shares or expand network access before permissions and VLAN boundaries are known.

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
8. Authorized source-side rsync push can resume interrupted large-file transfers without exposing partial media; Cockpit Scheduler runs a manual local copy or SSH push/pull job under a verified unprivileged identity, reports status and errors, and stops safely before storage cleanup. No scheduled jobs enabled initially.

## Working design — not yet approved implementation

### Cockpit trial installation (2026-12-21)

- Operator GUI assessment: Cockpit acceptable; absent ZFS management is not important to current NAS-USB scope. Scheduler rsync UI judged excellent, actual task execution not tested. File Sharing Samba UI judged very good and useful for changing shares, superior to manual CLI in that use case; actual share creation/access not confirmed. Cockpit Files 49 rejected for missing cut/paste and inadequate functionality despite attractive UI. Do not equate GUI approval with functional acceptance. Upstream issue https://github.com/cockpit-project/cockpit-files/issues/1318 corroborates missing move workflow. Candidate replacement: 45Drives cockpit-navigator (original predecessor of Cockpit Files), explicitly supports cut/copy/paste, permissions, symlinks, upload/download, https://github.com/45Drives/cockpit-navigator ; maintenance/security and cross-volume copy/move behavior require evaluation. Standalone copyparty also documents cut/paste, https://github.com/9001/copyparty ; consider only if Navigator unsuitable. New 45Drives cockpit-zfs supersedes archived cockpit-zfs-manager and manages ZFS pools/datasets/snapshots, https://github.com/45Drives/cockpit-zfs ; informational only, no ZFS install or storage redesign authorized. Keep current trial VM for next evaluation. Operator authorized Navigator installation trial; leave Cockpit Files installed during comparison, no removal authorized. Final OCI composition pending replacement file manager and real Samba/rsync tests.

- Operator installation log (2026-12-21) confirms base APT step installed 600 packages, 247 MB download and 1072 MB disk space; Cockpit 360-1 came from resolute/universe despite targeting resolute-backports. Cockpit Files tag 49 built and installed under /usr/local/share/cockpit/files. File Sharing 4.6.4-1jammy checksum matched and APT installation completed, pulling NFS/rpcbind; no functionality tested yet. Node v22.22.1, Yarn bootstrap 4.6.0. Scheduler checkout f5b0d247e516c1428425e02ae11101d4f333d502, houston-common f6497d263479bb37635da5b8b2b62e7ea955b4d7. Scheduler build stopped in houston-common-ui declaration rollup at V8 heap ~1.66 GB (`Reached heap limit`), not a demonstrated package incompatibility. Peer-dependency warnings nonfatal up to that point. Resume in existing checkout, check free memory/swap and allow sufficient VM RAM (6-8 GiB recommended for trial), remove only incomplete houston-common-ui/dist, rerun make with NODE_OPTIONS=--max-old-space-size=4096. Upstream Makefile install depends on phony build prerequisites; after successful unprivileged build use `sudo make -o scheduler/dist/index.html install` to install existing output without rebuilding as root. Then daemon-reload, enable/start cockpit.socket, cockpit-bridge --packages, testparm, nas-usb status, check listeners (NFS pulled as dependency). No new shares or jobs. Recovery succeeded on the existing VM with 3.3 GiB RAM and 3.8 GiB swap (pre-build free -h); no RAM expansion reported. NODE_OPTIONS=--max-old-space-size=4096, cleanup of incomplete UI dist, make and sudo make -o scheduler/dist/index.html install completed. houston-common-ui built in 35.95s; Scheduler built with nonfatal warnings. cockpit-bridge --packages recognizes files, file-sharing and scheduler. cockpit.socket enabled and active/listening on 9090; testparm loaded existing standalone config successfully (printer shares only, default guest-related options and weak crypto notice; not a security acceptance result). nas-usb status reports Service: active only, mounted volumes not verified. smbd listens on 445/139 and NFS/RPC services on 2049/111 and dynamic ports; no NFS export or firewall verification yet. VM IPv4 10.23.10.171. Installation complete, web UI and functional tests pending; restrict access to trusted test clients. For future OCI image, separate build toolchain from runtime; 600 dependency count is evidence of build-environment overhead, not runtime requirements.

- Operator wants one pasteable command sequence, no custom packaging/container/vendor repository or deployment redesign for this trial. Install Samba/smbclient/OpenSSH/rsync and required build/runtime dependencies from Ubuntu; Cockpit via current codename backports, Cockpit Files via APT if candidate >=45, otherwise upstream tag 49 via make and sudo make install (Ubuntu archive observed 39-1; upstream release 45 fixes CVE-2026-91202/91203/91205). File Sharing v4.6.4 Jammy all.deb downloaded directly from official release and installed via APT, SHA256 210f4833e84fa72b7d4dd73e1d1aed1e012cb8c0003a558b0fa75da2fc077598. Scheduler v1.10.1-2 has no attached DEB, clone recursive tagged sources, build with make and Yarn/Corepack and sudo make install, reload systemd and enable Cockpit socket. Scheduler optional Houston notification monitor depends on houston-notify/D-Bus backend not in selected stack; no extra alert infrastructure installed. No automatic scheduled jobs, no production shares, no NAS-USB changes. Restrict services to trusted test network. Upstream docs https://cockpit-project.org/running.html, https://github.com/cockpit-project/cockpit-files/tree/49, https://github.com/45Drives/cockpit-file-sharing/releases/tag/v4.6.4, https://github.com/45Drives/cockpit-scheduler/tree/v1.10.1-2. Build/source installation not tracked by dpkg, acceptable for snapshot-backed trial only; exact Ubuntu package compatibility and live execution untested. File Sharing Jammy package unsupported on Resolute. Source Scheduler does not generate vendor cloud OAuth config; irrelevant for rsync trial.

### Webmin trial outcome and alternative storage access (2026-12-21)

- Webmin rejected by operator. File Manager was satisfactory for ordinary cut/paste/delete of files and directories; no test of identity, mount transitions, large files or cancellation reported. General interface and Samba share creation were judged confusing and less useful than editing Samba configuration manually. Samba functional trial was not performed; no evidence that Webmin generated an invalid configuration. Operator intends to restore prior VM snapshot; completion not confirmed. Snapshot rollback does not revert physical USB disk data. Historical Webmin research and proposed tests remain in Git history, not active implementation instructions.
- Operator requested exploration of iSCSI, NVMe-oF, S3 and SSHFS. Compare use cases, ownership, access concurrency, dynamic mount behavior, energy and security before selecting. iSCSI/NVMe-oF are block protocols; never export a live mounted block device for independent client mounting. Use dedicated exclusive unmounted LUN/namespace or purpose-built file-backed image for experiments. S3 is object semantics, SSHFS file-level SFTP/FUSE. No new service selected or storage contract changed.

### OCI/Podman alternative assessment (2026-12-20, refined 2026-12-21)

- Operator proposes reusing the successful native trial installation recipe to build a fresh immutable OCI image for each update, conditional on product acceptance. Purpose is clean reproducible application deployment and rollback, not workaround of an older distro. Prefer same Ubuntu release as validated native trial; version the Containerfile and upstream inputs, build a candidate with refreshed base and package indexes, test before promotion, stop previous consumers safely, replace container and retain previous image plus compatible state backup. Persist only necessary service configuration, Samba credentials, Unix identities, SSH host keys/authorized keys if container owns SSH endpoint, Cockpit TLS identity and Scheduler definitions/generated units; do not persist entire root filesystem or build toolchain state. Actual state paths to inventory after trial. Separate build from boot (no sudo or live systemctl starts during image build, enable units offline, run systemd at runtime); Podman Quadlet candidate for host lifecycle. Existing mount propagation, RO/RW, privilege and shutdown validation requirements remain decisive. Image rollback alone cannot undo incompatible state migrations or physical data changes. No image or runtime implementation authorized yet; native trial is unchanged. Sources: https://docs.podman.io/en/stable/markdown/podman-build.1.html, https://docs.podman.io/en/stable/markdown/podman-run.1.html, https://docs.podman.io/en/stable/markdown/podman-systemd.unit.5.html.

- Operator asked to evaluate existing OCI images and potential custom image before installation. Official `quay.io/cockpit/ws` supports unprivileged SSH bastion and privileged host-integrated modes; upstream added Cockpit Files in package-less sessions in release 332. See https://github.com/cockpit-project/cockpit/blob/main/containers/ws/README.md and https://cockpit-project.org/blog/cockpit-332.html. Image supplies web entrypoint, not arbitrary 45Drives host backend dependencies. Package-less support and exact current plugin versions require verification. No official complete image including both selected 45Drives plugins was located. Samba project image `quay.io/samba.org/samba-server` uses samba-container/sambacc JSON configuration; compatibility with File Sharing's net conf registry and host service management is not established (https://github.com/samba-in-kubernetes/samba-container/blob/master/README.md).
- A single custom Ubuntu 22.04 or Debian 13 systemd OCI container could package all consumer services on a 45Drives build target while NAS-USB stays on Ubuntu host. This is feasible in principle, not validated or selected. It requires persistent configuration, Samba account database, SSH host keys, scheduler task definitions and systemd services/timers; UID/GID consistency, secure admin access, port routing and host/container service ordering. Cockpit would administer the container rather than the host; host NAS-USB remains separately administered. Never grant container block devices, broad host root mounts or privileged access simply to make UI work. If using a systemd container, test required capabilities and stop behavior rather than assume --privileged is necessary.
- Dynamic /srv/nas mount tree is decisive: test existing and future submount visibility through recursive bind plus host-to-container propagation (candidate rbind,rslave; source mount must have suitable propagation), RO/RW transitions, disk removal and remount while open, no root filesystem fallthrough, numeric user identity mapping, no routine root writer, shutdown ordering and ATA standby. Podman documentation: https://docs.podman.io/en/stable/markdown/podman-pod-create.1.html. Do not treat a container as a new storage owner or rely on bind-mount semantics without physical verification.
- Podman/OCI can instead be used only as disposable build environment to generate Ubuntu-compatible DEBs; no additional production runtime required. This preserves current agreed APT/direct-DEB/tagged-source hierarchy. A runtime container could simplify atomic image replacement and rollback once built, but still requires maintaining/rebuilding the custom image whenever upstream packages change. Recommend native runtime with optional isolated container builds for this single-purpose VM, unless operator prefers an explicit system-container PoC and accepts the integration cost. No new runtime architecture selected, no container built or VM modified.

### Installation and update channels checkpoint (2026-12-20)

- Prefer native APT-managed packages; Ubuntu repositories for Samba, OpenSSH and rsync, official Ubuntu backports for Cockpit and Cockpit Files when available and suitable. Cockpit upstream recommends `apt install -t ${VERSION_CODENAME}-backports cockpit` for installation/updates (https://cockpit-project.org/running.html). Actual VM APT candidates and origins not checked yet. Backports do not guarantee same-day upstream releases.
- Upstream stable releases checked through official GitHub release API: Cockpit Files 49 (2026-12-16; source tarballs, not DEBs), 45Drives File Sharing v4.6.4 (2026-11-02; Jammy/Focal/Bookworm/Trixie DEBs, no Resolute), Scheduler v1.10.1-2 (2026-12-16; no attached binary assets; exact tag manifest builds Focal, Jammy, Bookworm, Trixie, Rocky 8/9, no Resolute). Cockpit upstream 375 announced 2026-12-16. Sources: https://github.com/cockpit-project/cockpit-files/releases/tag/49, https://github.com/45Drives/cockpit-file-sharing/releases/tag/v4.6.4, https://github.com/45Drives/cockpit-scheduler/releases/tag/v1.10.1-2, https://cockpit-project.org/blog/cockpit-375.html. Recheck before deployment.
- Published 45Drives setup.sh currently rejects unsupported Ubuntu codenames and lists Focal/Jammy/Bookworm (https://github.com/45Drives/scripts/blob/main/setup.sh); live repo/setup endpoint could not be inspected from web tooling. Do not pipe setup into root shell, spoof distro or enable older Ubuntu repositories globally. Determine actual vendor repository package availability; if a signed Jammy vendor repository is usable, consider isolated download or strictly allowlisted APT pinning of only required plugins, with Ubuntu-native dependencies, explicit unsupported compatibility acceptance and disposable VM validation. Otherwise install exact verified compatible vendor DEB via APT, or build missing packages from tagged source outside production VM. No automatic Git HEAD builds or unreviewed root updates. No bespoke updater unless needed and approved.
- Cockpit Files upstream 45 fixes security issues CVE-2026-91202/91203/91205; Ubuntu resolute base archive lists 39-1 and Ubuntu CVE tracker still indicates needs evaluation (https://cockpit-project.org/blog/cockpit-368.html, https://packages.ubuntu.com/resolute/all/cockpit-files, https://ubuntu.com/security/cves?package=cockpit). Verify actual fixed package/changelog before exposing; prefer fixed backport or packaged upstream stable version if needed. Do not assume version alone proves patch status.
- Operational preference proposed: notify on new stable upstream releases, install reviewed compatible packages in a maintenance window, preserve configs/job definitions and test upgrade/rollback. Security updates according to Ubuntu policy; no unattended third-party upgrade/restart during file transfers. Operator agreed to the installation hierarchy recorded under fixed choices. Exact package provenance and version selection still pending; no VM modifications. Locally installed DEBs are tracked by dpkg but new upstream releases must be explicitly fetched/rebuilt and installed unless a compatible APT repository is later configured.

### Rsync management checkpoint (2026-12-20)

- Selected 45Drives cockpit-scheduler: upstream guide v1.4.8 documents local rsync, SSH push/pull, saved jobs, manual run/stop, scheduling, options/extra arguments, logs and JSON export/import; backend scripts generate systemd services/timers. Sources: https://github.com/45Drives/cockpit-scheduler and https://github.com/45Drives/cockpit-scheduler/blob/main/docs/Task_Scheduler_User_Guide.md. Ubuntu packaging lists Focal/Jammy, not 26.04. Before deployment verify exact packaged version, dependencies, job execution identity, credential handling, partial-file semantics, stop behavior and no writes to unmounted paths. Keep optional automatic jobs disabled initially. Do not equate JSON task export with shell-script generation.
- Browser on NAS can start local copy or pull from SSH-reachable source host running rsync; it cannot rsync arbitrary files from the browser computer unless that computer exposes an SSH/rsync endpoint. Normal client-to-NAS upload uses rsync on source (push), without any scheduler on NAS. Avoid enabling SSH on clients merely for GUI convenience.
- Candidate source-side tools: RsyncUI on macOS (https://rsyncui.netlify.app/docs/; exact command and copy feature https://rsyncui.netlify.app/docs/shortcuts/verify-and-allow/), Grsync on Linux (saved sessions and command display), itefix Rsync Client Helper GUI on Windows (https://itefix.net/rsync-client-helper-gui/; generated command), Rsyncinator (https://www.rsyncinator.app/; command generator, no execution; detailed current functionality not independently verified). Standalone Rsync UI (https://github.com/floriandejonckheere/rsync-ui) provides web jobs and progress but adds Docker/Rails/PostgreSQL; not preferred for this VM absent concrete need. Source-side rsync GUI remains optional; no client product selected or required for the initial NAS deployment.
- For media upload prefer non-root, existing verified RW target, explicit source and destination, partial-dir and progress, no default deletion or inplace; avoid automatic ownership/permission replication across synthetic filesystems. Use a staged directory excluded from media scanning where needed. Server-side scheduler jobs must be quiesced before NAS-USB cleanup and must not wake disks on schedules unless deliberately chosen. Native OpenSSH and rsync alone remain sufficient for client push.

### Samba administration checkpoint (2026-12-20)

- Separate SMB client access, Samba configuration/monitoring, and local file operations. Retain native smb.conf/testparm/smbstatus/smbpasswd/pdbedit and systemd for diagnostics and validation; Cockpit standard provides services, logs, accounts and terminal but not native detailed Samba share administration.
- Selected third-party 45Drives cockpit-file-sharing provides share/global settings and uses Samba net conf registry; manually defined smb.conf shares are not shown unless imported. Import can replace smb.conf with include = registry. Do not mix configuration ownership or enable GUI directory creation, permission changes or ACL presets on NAS mountpoints without explicit review. Upstream README advertises Ubuntu 20.04/22.04; direct .deb on other versions is unsupported, so Ubuntu 26.04 compatibility not established. Source: https://github.com/45Drives/cockpit-file-sharing (README references v4.6.1). Webmin Samba module is another possible administration UI but adds a separate administration stack: https://webmin.com/docs/modules/samba-windows-file-sharing/.
- Cockpit Files is a distinct local filesystem browser (copy/paste, permissions, upload/download), not an SMB client or Samba settings editor. Ubuntu 26.04 source package is listed at https://packages.ubuntu.com/source/resolute/cockpit-files; verify VM package availability and copy/stop behavior. Selected Cockpit + Cockpit Files for administrator use alongside cockpit-file-sharing. No routine root file operations. Upstream: https://cockpit-project.org/blog/first-cockpit-files-release.html.
- Candidate single [NAS] share rooted at /srv/nas with authenticated access, read only = yes and optional write list for approved SMB writers. If uploads exclusively use rsync, SMB can remain read-only for everyone. Samba permissions cannot authorize writes through SSH or override actual RO mount; enforce Linux identity and filesystem mode for all access. Existing NAS-USB gid configuration may need a dedicated group after inventory and approval. No VM changes yet.

### Protocol-first checkpoint (2026-12-20)

- Treat /srv/nas as one dynamic namespace. Do not require per-volume shares, persistent aliases or an inventory service merely because disks change. If access differs by volume, verify the identity boundary explicitly; all-volume access is the simplest candidate, not an authorization grant. Preserve root-owned inaccessible bare mount directories, existing RO-by-default policy and explicit RW transitions.
- Media: Jellyfin reads a filesystem path; on a separate host use SMB3 or NFSv4 mounted by the OS, preferably RO. Jellyfin streams HTTP(S) to players, which need no NAS file access. Keep database/cache/transcoding local to Jellyfin. Same-host Jellyfin can read local paths directly if later selected. Missing storage can cause library/playlist cleanup; configure/test scan/maintenance behavior and idle disk wakeups. SMB naturally exposes the dynamic tree with account authentication; NFSv4 is a candidate for Linux-only trusted clients but nested filesystems, crossmnt/implicit exports, client credentials and stale handles on removal require testing. Do not assume NFS is faster or export all volumes blindly. Official sources: https://jellyfin.org/docs/general/administration/storage/ and https://man.archlinux.org/man/exports.5.
- Upload: compare SMB3 with client-side restartable copy, SFTP over OpenSSH (GUI clients and resume), rsync over SSH (partial-dir, repeatable CLI and incremental copy). rsync daemon is an alternative only with a demonstrated need; it lacks native transport encryption. Prefer SSH transport when already available; restricted file-only SFTP and rsync shell/forced-command permissions are different. Do not default to --inplace or --delete. Partial files must not be published as completed media; use staging on the target filesystem, then rename on completion and verify actual RW mount/permissions. No write to the system disk on mount loss. Official sources: https://rsync.samba.org/ftp/rsync/rsync.html and https://man.openbsd.org/sftp.1.
- Optional browser upload: HTTP(S) with a genuine resumable protocol such as tus if needed, not a generic web uploader assumption. WebDAV is optional and ordinary PUT does not ensure resumability. No additional application stack unless it solves a real workflow. https://tus.io/protocols/resumable-upload/1-0-x.
- Candidate minimal baseline: SMB3 (TCP 445) for authenticated general access/media and existing OpenSSH (TCP 22) plus rsync for large files; SFTP may be sufficient for GUI upload clients. NFSv4 (TCP 2049) only if Linux media deployment benefits from it. All protocols are routed unicast, with explicit firewall source/destination rules between actual VLANs, not discovery or bridging. No assumed VLAN names, CIDRs or open firewall rules. NAS RO/RW remains authoritative across every protocol. For local disk-to-disk copies, use server-side execution (SSH or file manager); do not rely on client-side SMB copy offload.
- Establish origin/client OS for large-file uploads and likely Jellyfin host placement, then decide minimum protocols before installing products. Validate real transfer interruption/resume, throughput, storage disappearance and shutdown with actual consumers. Earlier workstream designs below are conditional candidates, not instructions to install every service.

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

- Navigator trial authorized. Verified latest upstream stable release v0.5.14-1 (2026-07-14), no attached DEB; source README and makefile support direct `sudo make install` (copies static plugin to /usr/share/cockpit/navigator; no compilation). Manifest dependencies cockpit, python3, rsync, zip, file, coreutils, inotify-tools; install missing dependencies through Ubuntu APT, clone stable tag under ~/cockpit-build, install, verify via cockpit-bridge --packages, restart cockpit.socket and reload browser. No extra vendor repository. Source https://github.com/45Drives/cockpit-navigator/tree/v0.5.14-1. Compatibility and functional evaluation pending operator execution.

Operator rejected upstream Cockpit Files 49 because it lacks the required cut/paste workflow. Evaluate 45Drives Navigator first as candidate replacement, with standalone file manager fallback; require server-side multi-file/directory cut/paste and safe cross-volume move. No replacement selected yet.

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
- Cockpit, Cockpit Files, Cockpit File Sharing and Cockpit Scheduler selected by operator; no package installation, product changes, Samba share configuration, Cockpit setup, account/group changes or new physical integration tests performed.

## Current state

Webmin trial ended with operator rejection; basic File Manager satisfactory, Samba UI rejected before functional tests. Snapshot restore intended but not confirmed. No direct VM shell available. All four Cockpit components installed per operator logs; native trial ready for GUI evaluation. Source inspection at Scheduler tag v1.10.1-2 established a recursive submodule, make/Yarn build, DESTDIR staging and native packaging assets. Actual trial installed Cockpit 360-1, Files 49, File Sharing 4.6.4-1jammy and Scheduler v1.10.1-2; initial Node heap failure resolved by increasing heap limit to 4096 MiB. Operator GUI assessment accepts Cockpit, rates Scheduler and File Sharing positively, rejects Cockpit Files. Actual Samba/rsync execution and final adoption not yet validated.

Storage validated and installed; last known service active and enabled with PCI policy. Actual live software inventory, IP/subnet, users/groups, backups, client requirements and share model are unknown. Webmin is excluded; Cockpit trial authorized; final GUI selection and alternative storage architecture are open; configuration, compatibility and integrated deployment remain pending. Resumption preflight confirmed the source baseline; live VM inventory remains pending because no direct VM session is available in this chat. Partial live inventory received; mounted volume details and effective network policy remain unverified. No production share deployment or integrated validation established. Use this one handoff for the integrated acceptance lifecycle unless a genuinely independent workstream needs splitting later.

## Next action

**Immediate next action:** operator installs Navigator v0.5.14-1 from stable source with upstream make install, then tests cut/paste and usability; standalone alternatives if unsuitable. Keep Cockpit, File Sharing and Scheduler as positive candidates; run disposable system-disk Samba and rsync functional checks before adoption. No ZFS installation or NAS-USB storage changes. No production shares or automatic jobs until validated. Final OCI composition and alternative protocol exploration remain open.

Perform the read-only baseline inventory on the NAS VM. Resolve SMB RO/RW policy, upload identities, VLAN boundaries and applicable package compatibility before installation; client-side rsync GUI and Jellyfin placement are not blockers to basic NAS deployment. Start with existing Samba/Cockpit status and native package candidates, current effective mount modes/identity and group ownership. Suggested diagnostic commands (adapt to actual host; no mutating commands, credentials or private keys):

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
apt-cache policy samba smbclient openssh-server rsync cockpit cockpit-files cockpit-file-sharing cockpit-scheduler
```

First operational package check: run `sudo apt update` (refresh existing metadata only; no upgrade), then `apt-get -s install samba smbclient openssh-server rsync` and `apt-get -s -t resolute-backports install cockpit` (only after confirming Ubuntu 26.04 codename), plus a separate simulation for cockpit-files. Use actual APT results to choose exact versions; do not assume backports exists or exposes every package. No need to install or change firewall rules until the baseline is reviewed.

Limit shared output to relevant LAN/config facts; never request passwords or token material. Only read existing smb.conf/testparm if installed; redact any sensitive values before sharing. Establish whether existing file services already run rather than assuming a pristine VM.

Suggested execution sequence once requirements are settled (only selected products; omit unnecessary services):
1. Baseline and agreed permissions/share model; backup config; verify safe group access and actual RO state.
2. Samba minimal deployment and client tests.
3. Cockpit administrative deployment and access/security checks.
4. Deploy selected Cockpit Files, Cockpit File Sharing and Cockpit Scheduler after compatibility checks; read-only then controlled RW test, manual rsync jobs, no automatic schedules initially. Verify ordinary source-side rsync push via OpenSSH.
5. Integration of readiness, stop/start and manual maintenance behavior; test absent/duplicate volume, busy file operation and consumer quiescence.
6. Full orderly Proxmox VM shutdown/start with services enabled and hub powered, preserving prior disk-stop result; validate real client reconnects and logs.
7. Publish concise reproducible setup/configuration, rollback and operating notes at the appropriate owner; record actual versions, revision-specific tests and operator VM evidence; close handoff only after acceptance. Avoid modifying the validated product repo to hold deployment-specific secrets or unrelated setup.

## Blockers / open questions

- Webmin rejected; snapshot rollback pending confirmation. Evaluate alternate file/object/block architecture and remaining GUI choices; no iSCSI/NVMe-oF/S3 deployment authorized.
- Protocols fixed: SMB and rsync over SSH, optional SSHFS. Initial product selection under reassessment. Pending: upload identity and client platforms, Jellyfin placement, VLAN routing/firewall policy, actual VM inventory. Webmin rollback intended; current package state not confirmed.
- Who should have access, which client OS/devices, which shares/volumes and who may write? Is a single trusted user/group sufficient?
- Whether duplicate labels will remain in production; for per-volume stable shares choose identity policy with operator before publication.
- Current package availability, any existing Samba/Cockpit configuration, firewall/LAN scope, HTTPS trust and actual Unix permissions/GID. Verify read-only before making changes.
- Selected Cockpit extensions require package compatibility and server-side operation/authorization verification, especially Scheduler job identity, cancellation and safe quiescence.
- Exact consumer quiescence mechanism and safe behavior for missing disks, manual stop/restart and per-volume disable/remount must be designed and tested. No known blocker in base storage implementation.
