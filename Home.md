# News

### 2022-05-24 - EVS functionality restored

Full functionality for EVS has been restored. There are still some concerns about the service itself from Widevine which may prompt future changes to the terms of the service. We'll keep you posted.

### 2022-05-20 - EVS temporarily disabled for signing ECS

At the request of Widevine we have temporarily disabled EVS for signing ECS releases while they are investigating possible misuse of ECS. We are hopeful that the situation can be resolved quickly and EVS restored.

<details>
<summary><h4>Show older news</h4></summary>

### 2020-09-04 - Announcing EVS

This week we publicly rolled out a new service, [EVS](https://github.com/castlabs/electron-releases/wiki/EVS), that allows users of Electron for Content Security to VMP-sign their applications for production use without applying for their own VMP certificate. `EVS` is a free service, but requires signup to use, and it supports both streaming-only and offline-capable applications depending on the kind of VMP signature that is requested.

For futher information, and usage instructions, check out the [EVS wiki page](https://github.com/castlabs/electron-releases/wiki/EVS).

</details>

# Supported versions

The [Widevine News page](https://www.widevine.com/news) has a table depicting when certain CDM versions are available and/or when they will be removed. CDMs that are removed will no longer be able to retrieve licenses, effectively also ending support for `Electron for Content Security` versions that can no longer support more recent CDMs.

As of this writing the last CDM using the older CDM9 interface is about to be removed which will end support for `Electron for Content Security` versions prior to 4.0.0 since they do not support the more recent CDM10 interface. To help keep track of this the table below depicts the `Chromium` and `CDM` versions used by different `Electron for Content Security` release series, and their current CDM removal status.

The goal is to mimic the Electron team [policy](https://electronjs.org/docs/tutorial/support#supported-versions) and support the three latest *stable* major versions, but in cases where this happens to be in conflict with CDM version deprecations deviations may occur.

### Status

| Electron | Chromium | CDM | Delivery | Status | Comment |
| :---: | :---: | :---: | :---: | :---: | :--- |
| `28.x` | TBD | TBD | `CUS` | ⏳ | `In development` |
| `27.x` | `118` | `4.10.x` | `CUS` | ✅ |
| `26.x` | `116` | `4.10.x` | `CUS` | ✅ |
| `25.x` | `114` | `4.10.x` | `CUS` | ✅ |
| `24.x` | `112` | `4.10.x` | `CUS` | ⚠️ | `End-of-support` |
| `23.x` | `110` | `4.10.x` | `CUS` | ⚠️ | `End-of-support` |
| `22.x` | `108` | `4.10.x` | `CUS` | ⚠️ | `End-of-support` |
| `21.x` | `106` | `4.10.x` | `CUS` | ⚠️ | `End-of-support` |
| `20.x` | `104` | `4.10.x` | `CUS` | ⚠️ | `End-of-support` |
| `19.x` | `102` | `4.10.x` | `CUS` | ⚠️ | `End-of-support` |
| `18.x` | `100` | `4.10.x` | `CUS` | ⚠️ | `End-of-support` |
| `17.x` | `98` | `4.10.x` | `CUS` | ⚠️ | `End-of-support` |
| `16.x` | `96` | `4.10.x` | `CUS` | ⚠️ | `End-of-support` |
| `15.x` | `94` | `4.10.x` | `Lorry` | ⚠️ | `End-of-support`<br>`CDM >= 4.10.2557.0 not officially supported` |
| `14.x` | `93` | `4.10.x` | `Lorry` | ⚠️ | `End-of-support`<br>`CDM >= 4.10.2557.0 not officially supported` |
| `13.x` | `91` | `4.10.x` | `Lorry` | ⚠️ | `End-of-support`<br>`CDM >= 4.10.2557.0 not officially supported` |
| `12.x` | `89` | `4.10.x` | `Lorry` | ⚠️ | `End-of-support`<br>`CDM >= 4.10.2557.0 not officially supported` |
| `11.x` | `87` | `4.10.x` | `Lorry` | ⚠️ | `End-of-support`<br>`CDM >= 4.10.2557.0 not officially supported` |
| `10.x` | `85` | `4.10.x` | `Lorry` | ⚠️ | `End-of-support`<br>`CDM >= 4.10.2557.0 not officially supported` |
| `9.x` | `83` | `4.10.x` | `Lorry` | ⚠️ | `End-of-support`<br>`CDM >= 4.10.2557.0 not officially supported` |
| `8.x` | `80` | `4.10.x` | `Lorry` | ⚠️ | `End-of-support`<br>`CDM >= 4.10.2557.0 not officially supported` |
| `7.x` | `78` | `4.10.x` | `Lorry` | ⚠️ | `End-of-support`<br>`CDM >= 4.10.2557.0 not officially supported` |
| `6.x` | `76` | `4.10.x` | `Lorry` | ⚠️ | `End-of-support`<br>`CDM >= 4.10.2557.0 not officially supported` |
| `5.x` | `73` | `4.10.x` | `Lorry` | ⚠️ | `End-of-support`<br>`CDM >= 4.10.2557.0 not officially supported` |
| `4.x` | `69` | `4.10.x` | `Lorry` | ⚠️ | `End-of-support`<br>`CDM >= 4.10.2557.0 not officially supported` |
| `3.x` | `66` | `1.4.9.x` | `Lorry` | ⛔️  | `End-of-support`<br>`CDM removed Aug 13, 2019` |
| `1.8` | `59` | `1.4.8.1010` | `Lorry` | ⛔️ | `End-of-support`<br>`CDM removed Jan 8, 2019` |