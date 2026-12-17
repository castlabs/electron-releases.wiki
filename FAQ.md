# Widevine CDM

### Can I bundle the Widevine CDM to avoid downloading it on first start?
<details><summary>It is possible, but not recommended because of both legal and technical implications.</summary>
<br>
<dl><dd>

We do not recommend bundling the Widevine CDM with the application, and neither does Google, since it has both legal and technical implications.

The legal implications exist because the CDM contains decoders for certain audio and video codecs. Some of these require you to be an MPEG-LA licensee if you distribute them, which you effectively do by bundling the CDM. When the end user instead installs the CDM by downloading it from Google servers, this is covered by Google's MPEG-LA license for the relevant decoders.

The technical implications come from the CDM being updated periodically. Old versions are eventually disabled and can then no longer retrieve Widevine licenses, so a bundled CDM requires your application to be updated often enough to avoid this. ECS instead installs and updates the CDM using the Component Updater, once the app starts it with the components API.

If bundling is still the right choice for you, e.g. as an MPEG-LA licensee, ECS v46 and later use a bundled CDM as a pre-installed version, which the Component Updater keeps updated. See [Widevine CDM sources](https://github.com/castlabs/electron-releases/blob/HEAD/docs/api/components.md#widevine-cdm-sources) for details.

</dd></dl>
</details>

# VMP signing

### How do I verify the VMP status of my build?
<details><summary>Open the Castlabs Widevine VMP Lab in your application and check the log output.</summary>
<br>
<dl><dd>

You can use the Castlabs [Widevine VMP Lab](https://castlabs.github.io/wv-vmp-lab/) to verify the VMP status of your ECS build. Open the VMP Lab in your ECS application, leave the backend set to UAT, and click **Load Content**. The VMP status will appear in the log output once the license response is received. See the [VMP wiki page](VMP#verifying-vmp-status) for details.

</dd></dl>
</details>

### How can I VMP-sign my application during development?
<details><summary>Sign the distribution in <code>node_modules/electron/dist</code> with EVS, or your own VMP certificate, after each install or update.</summary>
<br>
<dl><dd>

To VMP-sign your application during development you can use [EVS](EVS) to sign the distribution installed by `npm` in `node_modules/electron/dist`:

```console
% python3 -m castlabs_evs.vmp sign-pkg node_modules/electron/dist
Signing: node_modules/electron/dist/electron.exe
 - Checking existing signature
 - Existing signature invalid: Certificate is valid for development only
 - Requesting signature: streaming
 - Signature request successful: streaming, 1348 days left
```

Alternatively, if you have a VMP certificate of your own, you can use the [`vmp-resign.py` script](VMP#signing-with-a-vmp-certificate) to do the same. In both cases you would need to do this each time you reinstall or update the distribution.

</dd></dl>
</details>

### Can I use `@electron/fuses` with the free version of ECS and EVS?
<details><summary>Partially, from version 35 a fixed set of fuses is supported by EVS.</summary>
<br>
<dl><dd>

There is partial support for using fuses with ECS. Starting with version 35.0.0 a static set of fuses (in addition to the build-time default fuse wire) is supported by the VMP signing service. This effectively means that you can VMP-sign builds using this pre-defined set of fuses:

```js
// Example @electron/fuses configuration
{
  version: FuseVersion.V1,
  [FuseV1Options.RunAsNode]: false,
  [FuseV1Options.EnableCookieEncryption]: true,
  [FuseV1Options.EnableNodeOptionsEnvironmentVariable]: false,
  [FuseV1Options.EnableNodeCliInspectArguments]: false,
  [FuseV1Options.EnableEmbeddedAsarIntegrityValidation]: true,
  [FuseV1Options.OnlyLoadAppFromAsar]: true,
  [FuseV1Options.LoadBrowserProcessSpecificV8Snapshot]: false,
  [FuseV1Options.GrantFileProtocolExtraPrivileges]: true,
}
```

Fuses that are not part of this set, including fuses added in later Electron versions (such as `WasmTrapHandlers`), must be left at their default values.

Versions prior to 35 do not support this, and can't successfully be VMP-signed with any change of the fuse wire. Going through a 3PL certification and building your own fork would make using any fuses possible, for any release, but comes associated with additional contractual concerns and costs.

Additional details and context can be found in the discussion of Electron Fuses in the related ticket: [#152](/castlabs/electron-releases/issues/152)


</dd></dl>
</details>

### Why does VMP-signing fail with "Binary signature denied"?
<details><summary>The binary has been modified in a way the free version of EVS does not accept.</summary>
<br>
<dl><dd>

The free version of EVS only VMP-signs binaries it recognizes. These are the unmodified ECS release binaries, and release binaries where only the [supported set of fuses](#can-i-use-electronfuses-with-the-free-version-of-ecs-and-evs) has been changed. If a binary has been modified in any other way, the signing request may be rejected with the following error.

```console
HTTPError: Signing request failed: 400 Bad Request
 <- ValidityError: Binary signature denied
```

Some known causes are listed below.

- **Unsupported fuse settings:** Only the fuses in the [supported set](#can-i-use-electronfuses-with-the-free-version-of-ecs-and-evs) can be changed. All other fuses, including ones added in later Electron versions such as `WasmTrapHandlers`, must keep their default values.

- **ASAR integrity digest written by `@electron/packager`:** Since version 20.3.0 (used by Electron Forge 8), `@electron/packager` writes an ASAR integrity digest into the `Electron Framework` binary when packaging Electron 41 or later for macOS with `asar` enabled. Disable it with `asarIntegrityDigest: false` in your packager options, which is `packagerConfig` when using Electron Forge. ASAR integrity is then still validated through `Info.plist`.

  ```js
  // forge.config.js
  module.exports = {
    packagerConfig: {
      asarIntegrityDigest: false,
    },
  }
  ```

  See ticket [#240](/castlabs/electron-releases/issues/240) for the original investigation.


</dd></dl>
</details>

# Packaging

### How can I use `electron-builder` with ECS?
<details><summary>Point it to an installed distribution with <code>electronDist</code>, or to the ECS releases with <code>electronDownload</code>.</summary>
<br>
<dl><dd>

To be able to use [`electron-builder`](https://www.electron.build) with ECS you have two options with different pros and cons. Option one is to use the `electronDist` [configuration](https://www.electron.build/configuration/configuration#configuration) in your `package.json` to point to an already downloaded distribution, such as the one installed in `node_modules` by `npm`:

```json
"build": {
  "electronDist": "node_modules/electron/dist"
}
```

Using this option lets `electron-builder` skip the download step but, as a consequence, only works on the platform that matches your installed distribution. The second option is to use the `electronDownload`/`mirror` [configuration](https://www.electron.build/configuration/configuration#configuration) instead:

```json
"build": {
  "electronDownload": {
    "mirror": "https://github.com/castlabs/electron-releases/releases/download/v"
  }
}
```

This allows `electron-builder` to automatically select and download the package for the requested platform, which makes it possible to build a package regardless of your native platform.

</dd></dl>
</details>

### What kind of notarization is necessary on macOS Catalina (10.15) and later?
<details><summary>Library validation must be disabled with an entitlement for the Widevine CDM to load.</summary>
<br>
<dl><dd>

With the stricter [notarization](https://developer.apple.com/documentation/xcode/notarizing_macos_software_before_distribution) requirements for macOS Catalina, 10.15, and later, you need to [disable library validation](https://developer.apple.com/documentation/bundleresources/entitlements/com_apple_security_cs_disable-library-validation) in order for Electron to be able to load the Widevine CDM. You can do this by adding the following entitlement:

```
<key>com.apple.security.cs.disable-library-validation</key>
<true/>
```

</dd></dl>
</details>

### Can ECS be packaged for the Windows Store?
<details><summary>It is not recommended, since the Store sandboxing conflicts with Chromium and breaks the Widevine CDM.</summary>
<br>
<dl><dd>

This is not recommended because of inherent conflicts between the sandboxing done by the Desktop Bridge and Chromium itself, which causes issues with the Widevine CDM. The only reliable workaround is to disable the Chromium sandbox entirely, by passing the `--no-sandbox` command-line option to ECS, but this comes with serious security implications and is thus not something we can generally recommend.

</dd></dl>
</details>

### Can ECS be packaged as a Universal binary on macOS?
<details><summary>Yes. For releases before December 2026, the development VMP signature must be removed before the architectures are merged.</summary>
<br>
<dl><dd>

Yes, this is possible. However, when `@electron/universal` is used under the hood it requires an extra step (see ticket [#105](/castlabs/electron-releases/issues/105) for original investigation into this).

The reason for the extra step is that the pre-generated development VMP signature that is part of ECS releases can't be automatically merged by `@electron/universal` - leading to an error. To fix this, e.g. when using `electron-builder` to generate a `macOS` package, you can add something along the lines of the snippet below in the `afterPack` hook to remove the conflicting file prior to the merge. A new signature file will be generated when the merged universal package is then VMP signed using EVS (our VMP signing service), just make sure that the newly generated signature is not also removed by your hook implementation.

```js
const fs = require('fs')

exports.default = async function(context) {
  fs.unlinkSync(context.appOutDir + '/My.app/Contents/Frameworks/Electron Framework.framework/Versions/A/Resources/Electron Framework.sig')
}
```

For other packagers using a corresponding hook should allow achieving the same result, the key being that the file is removed prior to the packager reaching the universal binary merging step (and that a new VMP signature is generated after the merge).

Releases published from December 2026 on have no VMP signature, so the extra step is not needed for them.

</dd></dl>
</details>
