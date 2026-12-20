# NAS-USB lifecycle procedures and hardware validation

Status: Active
Updated: 2026-12-20

## Goal

Manage multiple external USB HDDs in an Ubuntu/Proxmox guest with configurable start/stop isolation policies, preserving the proven standalone NAS-USB implementation.

## Current repository revisions

- Product: massimilianonardi-ai/nas-usb, main = b8af1a0cd98248bc276e5a9f8095ca9ff82eeab1 (documentation only since release); v0.4.0 = c0734202e3a150e557fac78877dc16a68d2465a7 (pinned executable validation target).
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

## Current state / next action

Operator is ready for physical validation. First obtain exact v0.4.0 release, run Dash suite (89/89 expected) and inspect current service, controller, mounts, reservations and configuration before installing. Start with default configuration; verify Dash suite and service state. Test alternative strategies one at a time: hard-sleep/wake, root disable/enable, PCI unbind/bind (same boot stop/start, then full VM shutdown/start with hub kept powered). Verify no mounted disks are disconnected after a failed cleanup. Use observed current USB identifiers, not old bus/disk names. Preserve old version for rollback. Update hardware evidence with exact revision and observed outcomes.

## Blockers / open questions

- Physical validation of new v0.4.0 integration pending; existing manually verified kernel commands do not prove new implementation.
- Controller-wide transitions currently refuse outstanding per-disk hard-sleep reservations rather than risk bypassing identity checks after reenumeration. Strategies are alternatives; do not automatically discard reservations. Revisit only if an actual mixed-strategy requirement is established.
- Electrical VBUS/reset cause remains unproven; no need to change existing standby behavior to investigate it.
- After validation, continue separately with Home Assistant orchestration, Samba/Cockpit/file manager as directed by the operator.
