# Changelog

## 1.0.1 (2 Dec 2026): Shizuku access
- **ADB access asks Shizuku correctly.** Tapping Tap to allow now opens Shizuku's Allow/Deny
  dialog; the page updates to Ready after the grant.
- **Galaxy S24 Ultra verified.** Look scroll 0% jank, tabs 0%, idle CPU 0% with media paused.
- **Included from 1.0:** the expanded-only one-shot Glow, static Settings previews, software
  Liquid Glass fallback, and the ADB option gate.

## 1.0 (1 Dec 2026): Genessis;iLand
- **First public release.** The app is Genessis;iLand everywhere it is shown: launcher label,
  permission prompts, onboarding, settings, updater, quick-settings tile and the website.
- **The Orbit mark.** A tilted satellite ring around a gradient capsule, cut as an adaptive icon
  with a monochrome layer for themed icons.
- **Long names fit the pill.** A name that fits is drawn at full size; a wider name follows
  Look and fit -> Long names: Scroll (default), Shrink and fade (HyperOS) or Marquee (ColorOS).
  Reduce motion uses the static shrink-and-fade. No ellipsis.
- **Camera hole.** The pill reads the hole the phone reports, with a live preview and size/position
  controls for phones whose cutout is padded or scaled.
- **On the island.** Music, calls, timers, messages, downloads, navigation, live activities,
  volume, tools and an encrypted notification inbox.
- **Themes.** iPhone Black, One UI, ColorOS and HyperOS styles, with adjustable width, height,
  roundness, opacity and animation speed. Bloom and Bounce change motion only; Glow is a separate
  toggle and Liquid Glass stays available with them.
- **ADB options wait for ADB.** Hide status bar clutter is greyed out until Shizuku is running
  and access is granted.
- **Liquid Glass has a safe fallback.** A software-composed window uses the frosted surface
  instead of crashing.
- **Lighter on low-end phones.** The Look preview stops after six seconds and stays stopped after a
  scroll, its demo seek bars are static, Glow draws only while expanded, and tabs are created on
  demand. On a 4 GB Galaxy A14: Look scroll 0.35% jank, idle 0% CPU, release cold start ~1.1 s.
