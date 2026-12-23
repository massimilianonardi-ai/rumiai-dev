# Immich

Status: Non-normative product evaluation; adoption approved, deployment deferred pending access/identity validation.
Evaluated: 2026-12-23
Upstream: https://immich.app/ | https://github.com/immich-app/immich
Revision: v4.0.1 (276e3c4, published 2026-12-21), latest stable observed on evaluation date.
Modes: reuse, integration.

## Purpose and capabilities

Self-hosted AGPLv3 photo/video archive and mobile backup. Web, Android/iOS, timeline, albums, per-user ownership/sharing, EXIF/location, hierarchical tags, duplicate suggestions, local face clustering, semantic image retrieval and image OCR. Multilingual search models available. Semantic retrieval does not necessarily assign durable descriptive tags or reorganize original files. A face cluster requires user identification/verification; similarity and duplicate suggestions are not authoritative. Distinct from Jellyfin's film/TV focus and Paperless-ngx's document workflow.

Optional product keys support development without unlocking additional self-hosted features. Optional FUTO cloud backup is a separate service; not required for local processing. No cloud backup adoption proposed.

## Deployment and dependencies

The exact v4.0.1 upstream Compose source defines four services:
- immich-server, port 2283, REST API/web, background jobs, writable /data and /cache;
- immich-machine-learning, internal port 3003, model cache, CPU or supported accelerator;
- Valkey 9 (redis-compatible queue/cache);
- Immich PostgreSQL 19 image with VectorChord 1.5.0 (minimum supported VectorChord 0.4 in v4).

Upstream recommends Docker Compose. Podman community experience exists but the proposed equivalent Podman/systemd deployment is not validated on our VM. Reuse official release OCI images, pin matched versions/digests, private application network, expose only web/API, preserve native service lifecycle; no Docker daemon, custom OCI or orchestrator introduced solely by this evaluation. Prefer independent database and queue for Immich, not reuse Paperless instances. Dedicated local persistent SSD-backed state (native Linux filesystem; DB not NTFS/exFAT or network share). Upstream minimum 6 GB RAM/2 CPU cores, recommended 8 GB/4 cores, amd64 ML requires x86-64-v2 or later; these are Immich requirements, not a budget for all existing VM applications. Check actual free resources and storage before deployment. Thumbnail/previews, transcodes, model caches and mobile uploads consume space; size on a representative sample rather than assume a fixed overhead. Remote native Immich ML service is supported; optional later if local resources insufficient. Do not send private photos to untrusted remote ML.

## Integration with NAS-USB

Two distinct storage models:
- External library: references existing files in place, multiple import roots, no original-file copy required. Use curated photo/video folders, not entire Movie/NAS root. A library has one chosen owner; use normal sharing for other users. Keep originals authoritative on NAS disks and DB/generated data on persistent local storage.
- Managed library: uploads/mobile backups stored in Immich's own writable tree. Requires persistent available storage, no hard-sleep removable dependency and no manual rearrangement behind its database. Initially use separate test data, not existing original directories.

Critical mismatch: USB filesystem availability changes. Upstream documentation describes missing external assets moved to trash on scan, default 30-day removal and loss of app metadata if purged. Moving paths can create new assets and lose app-managed metadata. In v4.0.1 library.service.ts, handleQueueSyncFiles excludes invalid import paths from disk walk but streams the entire library database, diffLibrary emits Offline for missing assets, and the handler calls setOffline. This is source-level evidence of risk, not executed proof of behavior for all missing-mount conditions. v4.0.1 contains a returning-library-file fix (#34243); does not establish offline-catalog preservation during prolonged disconnection. Do not assume safe removable-media semantics or auto-wake support.
- Disable experimental watching and periodic library scans for initial test (v4.0.1 library.watch.enabled/library.scan.enabled; recheck configuration before adoption).
- Test independent library per photo disk with stable unique UUID-associated path (not a collision-prone unsuffixed Movie name or sdX). Retain existing NAS-USB naming contract; choose unique photo-volume labels or explicit verified publication path if needed; no new NAS-USB mount backend/registry proposed. Avoid symlink assumptions.
- Run a manual scan only while expected originals are available and no detach or conflicting maintenance can occur; avoid introducing automatic orchestration before observed need.
- Current operator decision: host mount mode is common for consumers; a volume explicitly switched RW may propagate RW and actual writes depend on identity/permissions. No independent permanent RO requirement for external libraries at present. Preserve default RO, validate effective access on disposable data and configure application writes deliberately. Internal metadata/album changes may remain DB-only. No RW changes to real media now.
- Even RO background jobs can hold references, delay ordinary unmount and wake standby disks. Use existing NAS-USB isbusy and controlled observation; no process killing or forced unmount.
- Backup original media separately plus database and required managed media/config. Derived previews/transcodes can be regenerated; database holds irreplaceable catalog state. Restore test with same external paths. Do not rely on mobile upload as sole backup.

## Home Assistant and integration surfaces

Official Home Assistant Immich integration (introduced 2025.6): API key/account, media browser for albums/people/tags, contextual search with Smart Search enabled, storage/statistics and update sensors, upload action. Useful for dashboards and photo frames; not a disk controller. The native integration is local polling (60 seconds according to current documentation). Use only necessary API permissions and normal LAN/TLS boundary; no connection from public network or administrative key assumption. Compatibility with installed HA and v4.0.1 to test. NAS-USB remains sole storage/energy authority. No automatic wake/scan bridge proposed.

## Assessment and acceptance

Good candidate for a separate photo service on the existing NAS VM, conditional on storage and removable-media behavior. Complement, do not replace, Jellyfin, Paperless or file-management services. Initial experiment with copied disposable photo/video set on persistent storage, then separate RO external test disk. Verify original hashes/paths unchanged; recognition and Italian search; album/tag/person metadata and previews; backup/restore; disconnect/hard sleep (with no jobs) and wake with unchanged UUID/path; compare catalog IDs, albums, faces, tags and trash before/after, with no scan and then deliberately controlled absent/present scans in test-only library. Check default read-only behavior, propagated host RW and effective identity/permission policy, normal idle and lifecycle with services, concurrent jobs and busy handling. No production photo import until these pass. No code change, container deployment, DB migration or physical test performed in evaluation.

## Upstream references (retrieved 2026-12-23)

- https://github.com/immich-app/immich/releases/tag/v4.0.1
- https://immich.app/blog/v4.0.0-release
- https://immich.app/blog/v4-migration
- https://github.com/immich-app/immich/blob/v4.0.1/docker/docker-compose.yml
- https://github.com/immich-app/immich/blob/v4.0.1/server/src/services/library.service.ts
- https://github.com/immich-app/immich/pull/34243
- https://docs.immich.app/features/libraries/
- https://docs.immich.app/administration/system-settings/
- https://docs.immich.app/features/searching/
- https://docs.immich.app/features/tags/
- https://docs.immich.app/features/mobile-app/
- https://docs.immich.app/install/requirements/
- https://docs.immich.app/guides/remote-machine-learning/
- https://docs.immich.app/administration/backup-and-restore/
- https://github.com/immich-app/immich/discussions/1912 (community Podman discussion, not official deployment validation)
- https://www.home-assistant.io/integrations/immich/
- https://buy.immich.app/
