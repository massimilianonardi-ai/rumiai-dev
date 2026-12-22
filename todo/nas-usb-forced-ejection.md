# NAS-USB forced ejection

## Intent

Offer explicit automatic, progressive release of processes blocking ordinary disk removal, without manual diagnosis.

## Why pending

Operator deferred this feature on 2026-12-22; current busy-volume rejection remains. A lazy detach or transport cutoff must not be reported as a successful unmount.

## Scope

nas-usb: evaluate native process/mount-namespace tools and verified supervisor/runtime ownership; no preconfigured application names. Actual namespace-aware tests on disposable media before implementation.

## Evidence

Current NAS-USB v0.5.2 unmount_volume and disable behavior. Prior design discussion: https://github.com/massimilianonardi-ai/rumiai-dev/commit/b89d1662e119521bb8451908fae18bb32ea1cd78 .
