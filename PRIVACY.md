# Dhyn TV privacy

Last updated: 20 December 2026.

Dhyn TV has **no account, no ads, no analytics and no crash reporting**. The people who make it receive nothing
about you, your TV or what you watch.

## What stays on your TV

- Your provider details (server address, username, password, playlist or portal address).
- Your favourites, recently watched channels, watch progress, settings and parental-control PIN.
- Your API-Sports key, if you add one in Settings › SportHub.
- The TV guides and sports schedules Dhyn TV downloads.

Uninstalling Dhyn TV, or clearing its data in the Fire TV settings, deletes all of it.

## What leaves your TV, and where it goes

Dhyn TV connects to these places to work. Like any website, each of them can see your internet (IP) address.

| What | Where | When |
|---|---|---|
| Channels, films, series and streams | **Your IPTV provider**, with the login you gave | Whenever you use them |
| TV guides | Your provider, and public guide files from epgshare01.online, StarHub and Now TV | In the background, a few times a day |
| Sports schedules | ESPN's public scoreboard | When SportHub updates |
| Sports schedules (optional) | API-Sports, with **your own** key | Only if you add a key |
| Channel logos | GitHub, jsDelivr and iptv-org | When a logo is first shown |
| App updates | This GitHub page | When Dhyn TV checks for updates |
| Film trailers | YouTube (privacy-enhanced mode) | Only when you play a trailer |

Your provider login is sent **only to your provider**. Your API-Sports key is sent **only to API-Sports**.

## Your phone

When you add a provider, back up or restore with your phone, the TV opens a small page on **your home network** for a
few minutes. Your phone talks straight to the TV. Nothing passes through any other server. A backup file is saved on your
phone, and it contains your provider logins, so keep it private.

## Children

Dhyn TV is not aimed at children and does not knowingly collect anything from anyone.

## Changes

If this changes, the new version will be on this page with a new date.
Questions: open an issue as described in [Support](SUPPORT.md).
