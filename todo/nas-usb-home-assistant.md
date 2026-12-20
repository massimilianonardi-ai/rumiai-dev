# NAS-USB Home Assistant power orchestration

## Intent

Coordinate the powered USB hub and NAS-USB VM from Home Assistant: power the hub before starting the VM; request orderly shutdown and confirm VM stopped before cutting external hub power.

## Why pending

NAS-USB v0.4.0 storage lifecycle is validated. HA orchestration remains a separate integration task; no need to change the storage implementation. Do not equate VM stopped alone with successful disk cleanup.

## Scope

Home Assistant, Proxmox and the hub power switch; verify failure handling and timing on the actual installation.

## Evidence

https://github.com/massimilianonardi-ai/nas-usb/blob/main/docs/hardware-shutdown.md
