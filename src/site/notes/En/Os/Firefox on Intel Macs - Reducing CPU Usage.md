---
{"dg-publish":true,"dg-permalink":"en/os/firefox-intel-mac-cpu","permalink":"/en/os/firefox-intel-mac-cpu/","dg-note-properties":{"publish":true}}
---


#firefox #macos #intel #cpu #energy

# Firefox on Intel Macs – Reducing CPU Usage

Firefox can consume significant CPU on Intel-based Macs, especially with many open tabs, animated content, or hardware acceleration that does not match the graphics chip. This article collects settings to lower CPU load.

## Measure before you change

Before changing anything, find out what is causing the load:

- **Firefox internal task manager:** Enter `about:performance` and `about:processes` in the address bar → shows tabs, extensions, and web content with high energy impact.
- **macOS:** Activity Monitor → **Energy** tab → columns "Energy Impact" and "12 hr Power".

**Important:** Change only **one setting at a time**, restart Firefox, and then check in Activity Monitor whether the CPU load has improved.

## Firefox settings via the user interface

### Performance
**Settings → General → Performance**
- Uncheck **Use recommended performance settings**
- **Content process limit**: reduce from the default (often 8) to **2 or 4**. Fewer processes mean less CPU and RAM, at the cost of less isolation between tabs.
- **Use hardware acceleration when available**: toggle off and test, then toggle on and test again. On older Intel Macs either direction can win depending on macOS version and GPU.

### Home page
**Settings → Home**
- **New Windows and Tabs**: set to **Blank Page (about:blank)**. The Firefox home page (Activity Stream) reloads on every new tab and generates background CPU load.

### Privacy & Security
**Settings → Privacy & Security → Enhanced Tracking Protection**
- Set to **Strict**. Blocking trackers also blocks many background scripts that would otherwise run and consume CPU.

## about:config

Enter `about:config` in the address bar, accept the risk. Change the following preferences one at a time:

| Preference | Value | Effect |
|---|---|---|
| `dom.ipc.processCount` | `2` or `4` | Fewer content processes (saves CPU/RAM) |
| `browser.tabs.unloadOnLowMemory` | `true` | Unloads inactive tabs automatically |
| `browser.sessionhistory.max_total_viewers` | `0` or `4`–`8` | Keeps fewer already-closed pages in memory |
| `image.animation_mode` | `none` | Stops animated GIFs/APNG |
| `extensions.pocket.enabled` | `false` | Disables Pocket services |
| `toolkit.telemetry.enabled` | `false` | Disables telemetry submission to Mozilla |
| `datareporting.healthreport.uploadEnabled` | `false` | Disables health report upload |
| `datareporting.policy.dataSubmissionEnabled` | `false` | Disables data submission |
| `browser.newtab.url` | `about:blank` | New tabs load nothing |

To revert a change, right-click the preference in `about:config` and choose **Reset**.

## Extensions (optional)

- **uBlock Origin** — blocks ads and tracker scripts, noticeably reducing CPU on many websites.
- **Auto Tab Discard** — unloads background tabs you are not currently using.

## macOS-specific

- Enable **Low Power Mode** (System Settings → Battery) or the older **Energy Saver** options.
- Avoid playing multiple 4K videos at once. On Intel Macs without a modern media engine, VP9/AV1 (YouTube 4K) is often decoded in software and heavily loads the CPU; H.264 up to 1080p usually uses hardware acceleration.

## What was not tested

These settings depend on the macOS version, the exact Intel Mac model, and installed extensions. If Firefox becomes unstable after an `about:config` change, reset the affected preference to its default via the context menu → **Reset**.