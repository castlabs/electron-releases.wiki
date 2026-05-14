The Widevine Content Decryption Module (CDM) implements Widevine DRM support as a module to the standardized EME APIs and is required to play back content protected by Widevine DRM. More information is available on the official [Widevine homepage](https://www.widevine.com).

# Migrating from an earlier CDM version

Due to changes in the key system id used between major and/or certain vulnerable versions of the Widevine CDM, previously persisted licenses cannot be automatically migrated when such a CDM upgrade occurs. The recommended workaround is to detect when a CDM update has been applied and then trigger a manual re-fetch of all persisted licenses (or at least verify their loadability). Also, the first request for a new license, temporary or persistent, after such an upgrade will fail with the CDM error `Rejected with system code (75)` (the same error as when trying to load a session persisted with the previous CDM). This happens because the CDM needs to update the storage to match the new system id. The suggested solution is to simply retry the request in such cases, as all subsequent requests should work as usual.

How to detect a CDM update depends on the ECS version:

- **ECS v15 and earlier (Lorry CDM delivery):** Listen for the `widevine-ready` event and check if `lastVersion` is not `null` and not equal to `version` to determine if an update was applied.
- **ECS v16 and later (CUS CDM delivery):** Use the [components API](https://github.com/castlabs/electron-releases/blob/HEAD/docs/api/components.md) to detect CDM readiness and updates.

# Secure storage

The `PLATFORM_SECURE_STORAGE_SOFTWARE_VERIFIED` VMP status indicates that VMP signatures are valid for both streaming and persistent licenses. This status may be required by certain Widevine proxies to allow distribution of persistent licenses, depending on their configuration. To obtain this status your application needs to be signed with persistent licenses in mind, which is supported by our [EVS service](EVS).

> **Notice:** Support for persistent licenses in the browser has been [deprecated in Chromium M140](https://issues.chromium.org/issues/423458074) (ECS v38) and subsequently removed by Google. As of Chromium M148 (ECS v42) even the browser CDM support for persistent licenses is a thing of the past for the latest compatible CDM versions. This does not affect temporary licenses, i.e. the kind of license you typically use when streaming directly from a streaming service.
