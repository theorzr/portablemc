# Privacy Policy

This policy covers PortableMC: the command line launcher, the `portablemc` Rust crate and
its bindings. It applies to every release distributed from this repository and through
package managers (winget, PyPI, crates.io, Debian, Arch Linux, NixOS, …).

## Summary

PortableMC has no server of its own. The PortableMC project does not collect, receive or
store any data about you, and the launcher contains no telemetry, analytics or crash
reporting. Everything PortableMC stores stays on your computer.

## Data stored on your computer

### Microsoft account database

When you sign in with a Microsoft account (`portablemc auth login`, or `portablemc start --auth`),
PortableMC saves the following to a local JSON file, by default
`<main-dir>/portablemc_msa.json` (the path can be changed with `--msa-db-file` or
`PMC_MSA_DB_FILE`):

- the Azure application ID used to sign in;
- the Microsoft OAuth refresh token (sign-in requests the `XboxLive.signin` and
  `offline_access` scopes);
- the Minecraft access token;
- your Minecraft profile UUID and username;
- your Xbox user ID (XUID).

This lets you launch the game later without signing in again. It works much like the
official Minecraft Launcher, which also keeps your Microsoft sign-in tokens and Minecraft
profile on your computer for the same purpose. Your password is never seen
or stored by PortableMC: you sign in on Microsoft's own page using the device code flow.
Your email address is not requested.

**Retention and deletion.** Entries stay in the file until you remove them. To delete an
account, run `portablemc auth forget <uuid or username>`, or delete the file itself.
Uninstalling PortableMC does not delete this file, since it lives in your Minecraft
directory and not in the install directory.

**Protection at rest.** The file is plain, unencrypted JSON, protected by your operating
system's user account and file permissions. On Linux, macOS and other UNIX systems,
PortableMC denies other users any access to the file. On Windows, the file gets the
default permissions of its directory, which for the default location (your `AppData`
folder) is normally accessible only to your user account. Anyone who can read the file can use the tokens in it to
access your Minecraft account until they expire or are revoked. Keep the file private and
do not share it. You can revoke PortableMC's access at any time from your Microsoft
account at <https://account.live.com/consent/Manage>.

### Game files and cache

PortableMC downloads game files (versions, libraries, assets, Java runtimes) into your
Minecraft directory, and caches some metadata in your system's cache directory
(`portablemc-cache`). These files contain no personal data.

## Data sent to third parties

PortableMC only connects to the services needed for the action you ask for. Each request
identifies itself with the user agent `portablemc/<version>`, and the services receive your
IP address as with any internet connection.

- **Microsoft account sign-in** (`login.microsoftonline.com`), **Xbox Live**
  (`user.auth.xboxlive.com`, `xsts.auth.xboxlive.com`) and **Minecraft services**
  (`api.minecraftservices.com`): only when you use a Microsoft account. PortableMC sends
  the tokens listed above to these services to authenticate you and fetch your Minecraft
  profile. These services are operated by Microsoft and Mojang and governed by the
  [Microsoft Privacy Statement](https://privacy.microsoft.com/privacystatement).
- **Mojang download servers** (`piston-meta.mojang.com`, `libraries.minecraft.net`,
  `resources.download.minecraft.net`, …): to download the game.
- **Mod loader servers** (Fabric, Quilt, Forge, NeoForge, LegacyFabric, Babric, Ornithe and
  Maven Central): only when you install a version using that mod loader.

No account data is sent to mod loader servers.

Once launched, Minecraft itself (and any mods you install) may collect data under its own
terms; that is outside the scope of this policy.

## Changes

Changes to this policy are tracked in the history of this file in the Git repository.

## Contact

Questions about this policy can be asked by opening an issue at
<https://github.com/theorzr/portablemc/issues>.
