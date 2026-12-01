# BDStreamHub — Admin Panel & Channel Data

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

The hosted admin panel and live channel list for **BDStreamHub**, a free IPTV
app focused on Bangladeshi and international live TV. This repo is the app's
single source of truth: edit the channels here and every BDStreamHub desktop
app picks up the change on its next launch — no rebuild, no reinstall.

- **Live admin panel:** https://sifur-mail.com/admin.html (password-gated)
- **Desktop app:** [tunnabri-ops/bdstreamhub-desktop](https://github.com/tunnabri-ops/bdstreamhub-desktop)
  (latest release: v3.5.0)

## What is BDStreamHub?

BDStreamHub is a desktop IPTV player for Windows with a curated playlist of
live TV channels — Bangla channels, news, sports, movies, music, cartoons,
documentaries and international channels. The player loads its playlist from
this repo, so the channel list can be updated centrally at any time.

As of writing, the playlist holds **537 stream entries across 446 channels**
in 20 groups. Some channels have more than one server: if one server goes
down, the player can fall back to another.

## Files in this repo

| File | What it is |
| --- | --- |
| `admin.html` | The admin panel (hosted at sifur-mail.com). Password-gated per-channel editor: add, edit, delete and test channels, import from a playlist URL, download the list as `.m3u`, and save everything back to this repo. |
| `channels.json` | The master channel list. Each entry has a `name`, `group`, `logo` URL and stream `url`. Channels with multiple servers appear once per server (same name, different URL). |
| `channels.m3u` | The same list as a standard M3U playlist — one entry per channel name — generated from `channels.json` by the admin panel. |
| `playlist-config.json` | Points the desktop app at the playlist: `playlistUrl` is the raw GitHub URL of `channels.m3u`. Change it here and every app follows on next launch. |
| `index.html` | Redirects the site root (`https://sifur-mail.com/`) to the admin panel. |
| `CNAME` | Custom domain for the GitHub Pages site: `sifur-mail.com`. |
| `logo-mark.png` | BDStreamHub logo used by the panel and the app. |

> **Note:** `channels.json` and `channels.m3u` are generated and maintained
> through the admin panel. Do not edit them by hand unless you also keep the
> two in sync — the panel's **Save all channels** button does that for you.

## How the desktop app uses this repo

1. On launch, the BDStreamHub desktop app reads `playlist-config.json` from
   this repo and follows its `playlistUrl`.
2. It downloads `channels.m3u` from the raw GitHub URL
   (`https://raw.githubusercontent.com/tunnabri-ops/bdstreamhub-admin/main/channels.m3u`)
   and builds the channel list, groups and logos from it.
3. If the app cannot reach the remote playlist, it falls back to the playlist
   bundled with the app.
4. Pre-roll ads (planned for v3.6, not yet released) will be read from a remote ad list the same way.

That means a channel added here shows up in the app within minutes, with no
new release.

## Using the admin panel

1. Open https://sifur-mail.com/admin.html and enter the admin password.
2. Paste a GitHub personal access token (classic, `repo` scope) in step 1 —
   the panel uses it to save changes back to this repo via the GitHub API.
   The token stays in your browser; it is never sent anywhere else.
3. **Add / Edit / Delete** channels in the list, or use **Filter** to find one.
   Each channel needs a name, a group, a logo URL and a stream URL
   (`.m3u8` / `.mp4`).
4. **Test** checks a stream link before you save it. Note that some stream
   servers block browser requests even when the link plays fine in the app,
   so a failed browser test does not always mean a dead link.
5. **Import from a playlist URL** pulls channels in from any `.m3u` playlist
   and dedupes by URL — the same URL is never added twice.
6. **Download .m3u** exports the current list as a playlist file.
7. **Save all channels** writes `channels.json`, `channels.m3u` and
   `playlist-config.json` back to this repo and applies the change to all
   desktop apps.

## Channel data format

Each entry in `channels.json` looks like this:

```json
{
  "name": "ATN Bangla",
  "group": "Bangla",
  "logo": "https://example.com/logos/atn-bangla.png",
  "url": "https://example.com/streams/atn-bangla/index.m3u8"
}
```

Groups in use include Bangla, Bangla News, Sports, News, International News,
Music, Entertainment, Movies, Documentary, Cartoon, Indian, Indian Bangla,
International, Religious and General.

## Contributing a channel

Found a working stream that is missing, or a dead one? Contributions are
welcome:

1. Open an issue with the channel name, group, logo URL and stream URL —
   or, if you can use the admin panel, add it there directly.
2. Only suggest streams that are freely and legally available
   (free-to-air / official public streams). Do not submit links to paid or
   pirated content.
3. One channel can have several servers — the same name with a different URL
   is kept as a backup server, never removed as a "duplicate". Entries are
   deduped by URL only.
4. A link that fails a sandbox/browser check but plays in the app is kept:
   some servers block automated checks while working fine for real viewers.

## License

MIT — see [LICENSE](LICENSE). Copyright © 2026 tunnabri-ops.
