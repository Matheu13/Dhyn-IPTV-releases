# Dhyn TV

**Downloader code: 5564250**

An IPTV player for **Amazon Fire TV** and **Android TV**, made for the remote.

Dhyn TV comes with **no channels, films or subscriptions**. It plays the service you already have:
an Xtream Codes login, an M3U playlist or a Stalker portal from your IPTV provider.

![The Dhyn TV welcome screen](docs/welcome.jpg)

## What it does

- **Live TV** by category, with what's on now and next.
- **TV Guide** for your channels, loaded in the background.
- **SportHub**: today's games and every channel showing them, in one place.
- **Multiview**: up to three channels on screen at once.
- **Movies and Series** from your provider, with favourites and "Continue watching".
- **Add your provider from your phone**: scan a code on the TV and type the details on your phone instead of with the remote.
- **Backup and restore** your providers, favourites and settings through your phone.
- Updates itself from this page (Settings › About).

## Install on a Fire TV

1. On the Fire TV, install **Downloader** (by AFTVnews) from the Amazon Appstore.
2. Allow it to install apps: **Settings › My Fire TV › Developer options › Install unknown apps › Downloader › On**.
   If you can't see Developer options, open **Settings › My Fire TV › About** and press OK on your Fire TV's name seven times.
3. Open Downloader and type the code **5564250**. Or type the full address:

   ```
   https://github.com/Matheu13/Dhyn-IPTV-releases/releases/download/stable/dhyn-tv.apk
   ```

4. Choose **Install**, then **Open**. Dhyn TV's welcome screen shows you how to add your provider.

On another Android TV (Android 6 or newer), install the same file with any app that installs APKs.

## Downloads

| | Link | Who it's for |
|---|---|---|
| **Dhyn TV, Stable** | [dhyn-tv.apk](https://github.com/Matheu13/Dhyn-IPTV-releases/releases/download/stable/dhyn-tv.apk) | Everyone. Only versions that have been used for a while. |
| Dhyn TV, Test | [dhyn-tv.apk](https://github.com/Matheu13/Dhyn-IPTV-releases/releases/latest/download/dhyn-tv.apk) | People who want new versions first and don't mind the odd problem. |

Once installed, Dhyn TV checks this page for updates. Choose Stable or Test versions in **Settings › About › App updates**.
Every version's changes are on the [Releases](https://github.com/Matheu13/Dhyn-IPTV-releases/releases) page.

![After adding a provider](docs/provider-added.jpg)

## Good to know

- **Bring your own service.** Dhyn TV does not provide, sell or recommend any IPTV service or content.
  You are responsible for using a service you are allowed to use.
- **Your logins stay on your TV.** No account, no ads, no tracking. See [Privacy](PRIVACY.md).
- **Questions or problems?** See [Support](SUPPORT.md).
- Dhyn TV versions older than 0.5.28 were signed with a different key and cannot update in place.
  Back up through your phone (Settings › Backup), uninstall, install the new version, then restore.

---

<sub>This page also hosts *Dhyn IPTV* (`dhyn-iptv.apk`, `dhyn-iptv-legacy.apk`): older apps that only work with the
maintainer's own home server. They are not meant for general use.</sub>
