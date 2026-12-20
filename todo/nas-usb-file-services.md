# NAS-USB file services and administration

## Intent

Integrate Samba file sharing, Cockpit administration and a suitable server-side web file manager with the validated NAS-USB storage service.

## Why pending

The storage lifecycle has been validated independently; these consumers need separate permission, mount identity, startup/shutdown ordering and error-handling decisions. No file-service configuration was changed during validation.

## Scope

NAS-USB VM, Samba, Cockpit and file manager evaluation/configuration. Preserve safe RO defaults and avoid sharing unintended filesystems.

## Evidence

https://github.com/massimilianonardi-ai/nas-usb/blob/main/docs/interface.md
