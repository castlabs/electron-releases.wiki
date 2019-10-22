# News

The [Widevine News page](https://www.widevine.com/news) has a table depicting when certain CDM versions are available and/or when they will be removed. CDMs that are removed will no longer be able to retrieve licenses, effectively also ending support for `Electron for Content Security` versions that can no longer support more recent CDMs.

As of this writing the last CDM using the older CDM9 interface is about to be removed which will end support for `Electron for Content Security` versions prior to 4.0.0 since they do not support the more recent CDM10 interface. To help keep track of this the table below depicts the `Chromium` and `CDM` versions used by different `Electron for Content Security` release series, and their current CDM removal status.

### Status

| Electron | Chromium | CDM | Delivery | Status | Comment |
| :---: | :---: | :---: | :---: | :---: | :--- |
| `8.x` | `79` | `4.10.x` | `TBD` | ⏳ | *Unreleased / Pending development* |
| `7.x` | `78` | `4.10.x` | `Lorry` | ✅ |
| `6.x` | `76` | `4.10.x` | `Lorry` | ✅ |
| `5.x` | `73` | `4.10.x` | `Lorry` | ✅ |
| `4.x` | `69` | `4.10.x` | `Lorry` | ✅ |
| `3.x` | `66` | `1.4.9.x` | `Lorry` | ⛔️  | *Unsupported since Aug 13, 2019* |
| `1.8` | `59` | `1.4.8.1010` | `Lorry` | ⛔️ | *Unsupported since Jan 8, 2019* |