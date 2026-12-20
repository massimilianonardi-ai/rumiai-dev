# NAS-USB lifecycle procedures and hardware validation

Status: Active
Updated: 2026-12-20

## Goal

Manage multiple external USB HDDs in an Ubuntu/Proxmox guest with configurable start/stop isolation policies, preserving the proven standalone NAS-USB implementation.

## Current repository revisions

- Product: massimilianonardi-ai/nas-usb, main = 438bfa2b0ea1e719801c4f24535ef49d5d3535ac (documentation only since release); v0.4.0 = c0734202e3a150e557fac78877dc16a68d2465a7 (pinned executable validation target).
- Preserved baseline v0.3.2 = 13aa53ca3fb058cc4871329eee7332f6911a33e7.
- Auxiliary validation branch validation/v0.4.0 = 2c653468dc5fb5b0e5d8f677c46c2c5e1c6413e1; workflow not included in product branches.

## Applicable canonical sources

- rumiai-dev/README.md, RULES.md, CONSISTENCY-GATE.md, handoff/README.md.
- nas-usb/README.md: package-local installation, architecture and operation.
- nas-usb/docs/interface.md: consolidated v0.4.0 CLI, procedures, configuration, defaults and event semantics.
- nas-usb/docs/hardware-shutdown.md: physical topology, commands, findings and evidence provenance; do not reconstruct those details from chat memory.
- nas-usb/test-nas-usb.sh: existing and new permanent tests.

## Fixed task-local choices

Keep independent Linux-specific POSIX sh implementation and native utilities, no Python, BusyBox requirement or new dependencies. Preserve existing mount naming, RO/RW, hard-sleep identity/recovery, release, installer and systemd integration. Only start/stop events, ordered parameter-free procedure names. Do not hardcode the specific Amazon Basics port map in the program. No general refactoring or speculative architecture changes. Current user authorization covers lifecycle extension and its validation, not unrelated redesign.

## Acceptance scenarios

- Old configuration: unchanged v0.3.2 startup and per-disk best-effort shutdown.
- Configure none, per-disk hard sleep/wake, root hub isolation or PCI isolation; start restores the selected scope and discovers/mounts RO; stop safely unmounts and executes selected procedure sequence.
- Manual single procedure via nas-usb procedure NAME; never silently mount, overwrite identity records or disconnect busy disks.
- Hardware-independent controller discovery; configured root/PCI transition refuses mounted/foreign devices, inconsistent topology and outstanding hard-sleep reservations.

## Completed

- Original v0.3.1 hardware validation; v0.3.2 manual release and stale-record recovery implemented and 68 Dash simulated tests passed on operator Ubuntu. Complete raw logs of subsequent v0.3.2 recovery hardware checks not recovered.
- Subsequent physical campaign isolates hub-specific behavior (ports 1–3 regular, 4–10 spin after ordinary shutdown); per-disk hard sleep, direct USB port/cascade/root disable and xHCI unbind reported effective. See product hardware document for exact available commands and provenance; VBUS behavior not measured.
- v0.4.0 implemented by bounded additions to v0.3.2, with only 5 removed lines in nas-usb diff, no installer/unit change. Eight procedures documented in package README.
- GitHub Actions Ubuntu 26.04 validation run 50643079119, job 156267472623, succeeded: 89/89 (68 existing + 21 new), shell syntax checks passed. Verified exact nas-usb blob fb3648e0c081d27637f7daf9f3465a27f0646b81 and test blob 17e289f6165a8cd2e3c27930194468cc5a9f1d5c. Simulated sysfs and I/O; no claim of physical v0.4.0 validation.
- At release publication, main and v0.4.0 were identical. Hardware document committed to product repo.
- Operator explicitly confirmed retaining all v0.4.0 interface names and behavior. Proposed renamings were not approved. Consolidated reference committed in docs/interface.md, linked from README; comparison against release confirms only those two documentation files changed. No implementation, configuration or test changes. Interface consolidation is complete; physical validation is now the only active development step.

- Operator VM, 2026-12-20: extracted v0.4.0 archive, ran syntax checks and Dash suite; terminal log shows 89 passed, 0 failed. Operator subsequently verified both source blob hashes match the published revision (nas-usb fb3648e0c081d27637f7daf9f3465a27f0646b81, test-nas-usb.sh 17e289f6165a8cd2e3c27930194468cc5a9f1d5c). This is simulated regression evidence on the reference VM, not hardware lifecycle validation.
- Initial inventory: installed 0.3.2, service disabled/inactive, legacy configuration with controller 0000:01:00.0 and default values; no NAS mounts or reported reservations. xhci_hcd bound; USB2 bus 9 and USB3 bus 10, both three-hub chains visible; no USB disks enumerated. Operator confirmed the VM had just booted with powered hub and no disks physically connected.

- Operator VM installation of 0.4.0 succeeded; version 0.4.0, service disabled and inactive. All 26 exposed port disable attributes (12 external-hub ports plus 1 root port per USB speed) are 0. Both three-hub chains visible, NAS inventory empty as expected. Tests 03 and 04 passed.

- Operator VM physical tests 05–08, empty powered hub, service inactive, installed v0.4.0: all four CLI procedures returned 0. usb-root-disable left xHCI and both root hubs present, removed all six external hub instances, both root disable attributes =1. usb-root-enable restored both three-hub chains and all 26 disable attributes =0. pci-unbind removed the driver and both root hubs, PCI BDF remained present in D0; other USB controllers unchanged. pci-bind restored xHCI, buses 9/10, both three-hub chains; status still inactive. Actual disk and event integration remains pending.

- Operator VM physical tests 09–12 passed with default lifecycle config: two ST9500325AS NTFS disks, both label Movie, discovered unmounted while inactive. Physical port 1 usb:9-1.3, sdb diskseq 19 UUID 84682FAB682F9B46 -> /srv/nas/Movie; physical port 10 usb:9-1.4.4.4, sdc diskseq 20 UUID F60CA5DF0CA59ADF -> /srv/nas/Movie--F60CA5DF0CA59ADF. Start exit 0, procedure none, both mounted RO and hdparm timer 241 (30 minutes) logged. Stop exit 0, journal confirms each unmount precedes successful standby command, service inactive, both USB disks remain enumerated. Restart exit 0, same two RO mounts restored. ATA physical spin state not separately measured. Current service active, auto-start still disabled.

- Operator VM physical tests 13–16: port 10 /dev/sdc1 unmount, ATA standby, wake command, mount RO succeeded; hdparm -C reported standby both before and after wake (known bridge-dependent observation, physical wake not independently established). RW/RO remount on same path succeeded; soft disable excluded disk from rescan, enable restored mount. Hard disable removed only target disk from USB topology, retained serial/UUID reservation, rescan preserved hard sleep, wake reconnected as sdc diskseq 21 with disabled/unmounted state, enable restored correct RO mount. Port 1 diskseq 19 and RO mount unchanged. Both disks currently enabled/mounted RO. All logical outcomes passed; wake physical state unverified.
- Proposed deployment preference for this dedicated controller: on_start=pci-bind, on_stop=standby-all pci-unbind, conditional on complete loaded lifecycle and shutdown tests. Not a product default change or guarantee of electrical VBUS cutoff; hub mains power remains HA responsibility after VM stopped.

- Operator VM physical tests 17–19: release of hard-sleep reservation succeeded twice; first immediate udev settle/rescan preceded disk reappearance, but subsequent hard-disable found the disk. Release intentionally does not wait for enumeration. Second release returned 0, both leaf/peer disable attributes 0, no implicit mount; after subsequent settle/rescan disk restored RO with same UUID/path, diskseq 23. Physical unplug/replug during empty-port test not explicitly confirmed in transcript. Stale cleanup returned 0, removed sdc.20/.21/.22, preserved both live mount records and RO mounts. Port 1 remains diskseq 19. No product defect identified. Physical mismatched-disk recovery and stale mount-record deletion covered by automated suite but not established by this terminal log.

- Operator VM physical tests 20–23 passed for all four configured event policies with two NTFS disks: none/none (unmount without explicit standby; start restores RO), wake-all/hard-sleep-all (two reservations, disks removed, external hubs retained, start restores diskseq 24/25 and RO), usb-root-enable/standby-all usb-root-disable (root hubs and driver retained, external hubs removed, start restores diskseq 26/27 and RO), pci-bind/standby-all pci-unbind (driver and root hubs removed, PCI still present, start restores diskseq 28/29 and RO). Journals confirm unmount before configured stop procedures and successful service transitions. Approximate stop/start durations from second-resolution journal: none <1/19 s, hard sleep 6/33 s, USB root 1/20 s, PCI 1/18 s. No physical LED/spindle observations reported for these cycles. After PCI bind the enumeration order reversed: port 10 usb:9-1.4.4.4 sdb diskseq 28 UUID F60CA5DF0CA59ADF mounted /srv/nas/Movie; port 1 usb:9-1.3 sdc diskseq 29 UUID 84682FAB682F9B46 mounted /srv/nas/Movie--84682FAB682F9B46. Expected existing label-collision policy, no code change. Current service active, auto-start not yet enabled, PCI strategy configured.

- Operator VM physical tests 24–25 passed: all three direct procedures standby-all, usb-root-disable, pci-unbind rejected mounted filesystems with exit 1. Busy mount /srv/nas/Movie prevented stop cleanup; other volume unmounted, no stop procedure ran, both devices and xHCI remained connected. ExecStopPost exited 1, unit result exit-code and ActiveState failed, while systemctl stop wrapper returned 0. This observed distinction is documented in docs/interface.md, no source changes. Subsequent start restored both RO mounts with diskseq 28/29 unchanged. Service active, PCI policy configured.

- Operator VM tests 26–28: verified configured PCI policy, enabled and active unit; previous boot journal 16:38:14–15 UTC shows both filesystems unmounted, standby-all, standby of each disk, pci-unbind and successful stop; next boot 16:38:53–16:39:13 UTC shows pci-bind, both RO mounts, timers 241 and successful automatic start. Final sdb diskseq 11 UUID 84682FAB682F9B46 port 1, sdc diskseq 18 UUID F60CA5DF0CA59ADF port 10; xHCI and both external chains restored. Operator reports “shutdown tutto spento e riavvio”; whether hub remained powered throughout and whether spindles stayed stopped after settling not explicit. Functional VM lifecycle passed. Consolidated evidence and actual deployment configuration saved in product docs/hardware-shutdown.md; README and interface validation statements updated. Compare against exact release shows only three documentation files changed.

## Current state / next action

All 28 planned functional steps exercised successfully, with physical observation limitations recorded in product hardware document. Installed service enabled and active, PCI policy retained. Await only clarification of operator's reported all-off condition: was hub still powered during VM shutdown, and did both disks remain stopped? No further code changes or repeated tests needed if confirmed. Then close handoff following closure rules. HA power orchestration and Samba/Cockpit/file manager remain separate future work.

## Blockers / open questions

- Functional reference-VM validation passed. Final sustained spindle-stop observation with hub powered not explicit; electrical VBUS cutoff unmeasured and not part of software guarantee.
- Controller-wide transitions currently refuse outstanding per-disk hard-sleep reservations rather than risk bypassing identity checks after reenumeration. Strategies are alternatives; do not automatically discard reservations. Revisit only if an actual mixed-strategy requirement is established.
- Electrical VBUS/reset cause remains unproven; no need to change existing standby behavior to investigate it.
- After validation, continue separately with Home Assistant orchestration, Samba/Cockpit/file manager as directed by the operator.
