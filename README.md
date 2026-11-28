# DistroDrop data

Public data used by [DistroDrop Flash Tool](https://github.com/xjps99/distrodrop-flash-tool), the app that finds, downloads and flashes Linux/BSD images to USB drives.

The app ships with a copy of these files and downloads newer versions at most once a day, so it never needs to scrape DistroWatch or other sites at startup.

| File | What it is | Updated |
|---|---|---|
| `catalog.json` | Every distribution: name, popularity rank, base, desktops, latest version, category, description, homepage and download mirror links | Weekly |
| `links.json` | Download links that DistroDrop's weekly check found working, per distro, with size and checksum where available | Weekly |
| `manual-sources.json` | Reviewed "where to look" rules for distros the automatic search misses (download page, mirror folder, GitHub or SourceForge project) | When a fix is approved |
| `logos/<slug>.png` | Distribution logos | Weekly |

## Found a broken or missing download?

In the app, use **Find it on the project's download page**, paste the page address, and click **Share this fix**. That opens a pre-filled issue here. You can also [open one directly](../../issues/new?template=link-fix.yml).

Shared fixes are tested automatically and reviewed before they're added to `manual-sources.json`, because these links decide what gets written to people's USB drives.

## manual-sources.json format

```json
{
  "built": "2026-11-28",
  "distros": {
    "examplelinux": {"page": "https://example.org/download/"},
    "someos":       {"github": "owner/repo"},
    "otheros":      {"sourceforge": "project-name"},
    "mirroros":     {"folder": "https://mirror.example.org/mirroros/iso/"},
    "fixedos":      {"direct": "https://example.org/fixedos-latest.iso"}
  }
}
```

Prefer `page`, `folder`, `github` or `sourceforge` over `direct`: they keep working when a new version is released.

## DistroDrop release signing key

DistroDrop's release checksums are signed with this SSH key (also in the app's repo). Use `allowed_signers` with `ssh-keygen -Y verify`.

`ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAILTgOBy8EspQCz9B6789IxTFdVJ/Uwi+1r/d+iZvwPvu releases@distrodrop`
Fingerprint: `SHA256:7JAiY2+jmM8jZL70a8PViylhuyL05iFz4uvpx6kivDU`

## Credits

Distribution details and popularity are compiled from [DistroWatch.com](https://distrowatch.com) with a polite weekly crawl. Logos are trademarks of their respective projects. Image metadata for some distributions comes from [osinfo-db](https://gitlab.com/libosinfo/osinfo-db) (GPL-2.0-or-later).
