# arc-repo

[English](README.md) | [Русский](README.ru.md)

[![License](https://img.shields.io/badge/license-GPLv3-blue)](https://github.com/novaca1n/arc/blob/main/LICENSE)
![Platform](https://img.shields.io/badge/Nothing_OS_4.1-Android_16-262626)
![Signatures](https://img.shields.io/badge/Ed25519-Signed-226d56)
![Injection](https://img.shields.io/badge/Xposed-Vector-5365a2)

The official signed `.arc` catalog for [arc](https://github.com/novaca1n/arc) on Nothing OS 4.1 / Android 16.

In arc, open **Plugins → Catalog** and refresh. To add the catalog manually, enter `novaca1n/arc-repo` or the [direct index URL](https://novaca1n.github.io/arc-repo/repo.json).

## Plugins

| Plugin | ID | Version | Target processes | Description |
| --- | --- | --- | --- | --- |
| Lockscreen Clocks | `dev.novacain.arc.clocks` | [1.0.2](plugins/dev.novacain.arc.clocks-1.0.2.arc) | `com.android.systemui` | Adds 67 crDroid lockscreen clock faces, including OOS, with customizable scale, color, alignment, time format, and AOD brightness. |
| Adaptive Color Engine | `dev.novacain.arc.color-engine` | [1.0.0](plugins/dev.novacain.arc.color-engine-1.0.0.arc) | `com.android.systemui`, `com.nothing.launcher` | Applies dynamic Material You wallpaper color palettes across SystemUI, Nothing Launcher, and Nothing widgets. |
| Lockscreen Depth Clipping | `dev.novacain.arc.depth` | [1.0.0](plugins/dev.novacain.arc.depth-1.0.0.arc) | `com.android.systemui` | Clips the lockscreen depth-effect foreground cutout cleanly above the clock with adjustable overlap and custom PNG mask support. |
| Glass Shade & Drawer | `dev.novacain.arc.glass` | [1.0.0](plugins/dev.novacain.arc.glass-1.0.0.arc) | `com.android.systemui`, `com.nothing.launcher` | Adds frosted transparency, blur, and subtle grain to the notification shade, volume panel, app drawer, and notification cards. |
| Home Screen Gravity | `dev.novacain.arc.home-screen-gravity` | [1.0.0](plugins/dev.novacain.arc.home-screen-gravity-1.0.0.arc) | `com.nothing.launcher` | Turns home screen icons, folders, and widgets into interactive falling objects driven by shake and tilt sensors. |
| Icon Resize | `dev.novacain.arc.icon-resize` | [1.0.0](plugins/dev.novacain.arc.icon-resize-1.0.0.arc) | `com.nothing.launcher` | Lets you drag-resize home screen icons to custom grid spans and turns 2×1 folders into blurred capsules. |
| Lucent Folders & Widgets | `dev.novacain.arc.lucent` | [1.0.0](plugins/dev.novacain.arc.lucent-1.0.0.arc) | `com.nothing.launcher` | Styles Nothing Launcher folders and widgets with translucent frosted glass, blurred wallpaper backdrops, and surface grain. |
| Arc Motion Engine | `dev.novacain.arc.motion` | [1.0.0](plugins/dev.novacain.arc.motion-1.0.0.arc) | `com.nothing.launcher`, `com.android.systemui` | Replaces launcher open/close animations, workspace scale and blur, edge stretch, and window or shade transitions with tunable spring physics. |
| Gesture Bar Style | `dev.novacain.arc.nav` | [1.0.0](plugins/dev.novacain.arc.nav-1.0.0.arc) | `com.android.systemui`, `com.nothing.launcher` | Customizes gesture navigation bar width, thickness, opacity, and Material You accent color across SystemUI and the taskbar. |
| Settings Entry | `dev.novacain.arc.settings-entry` | [1.0.0](plugins/dev.novacain.arc.settings-entry-1.0.0.arc) | `com.android.settings` | Adds a customizable Arc shortcut row at the top of Android Settings. |
| Settings Entry Style | `dev.novacain.arc.settings-entry-style` | [1.0.0](plugins/dev.novacain.arc.settings-entry-style-1.0.0.arc) | `com.android.settings` | Applies a ready-made primary-accent styling preset to the Arc shortcut row in Android Settings. |
| Shade Warm-Up | `dev.novacain.arc.shade-warm` | [1.0.0](plugins/dev.novacain.arc.shade-warm-1.0.0.arc) | `com.android.systemui` | Pre-warms the notification shade on initial status bar touch to eliminate first-frame pull-down stutter. |
| SideKey / Essential Key | `dev.novacain.arc.sidekey` | [1.0.1](plugins/dev.novacain.arc.sidekey-1.0.1.arc) | `android`, `com.android.systemui`, `com.nothing.launcher` | Remaps Essential Key gestures and adds side-button edge pulse feedback, a mini media/battery pill, and launcher return animations. |
| iOS-Style Unlock Animation | `dev.novacain.arc.unlock-anim` | [1.0.0](plugins/dev.novacain.arc.unlock-anim-1.0.0.arc) | `com.android.systemui` | Lifts, scales, and fades the lockscreen clock and widgets smoothly upward during swipe and fingerprint unlock. |
| Vertical QS Sliders | `dev.novacain.arc.vertical-qs-sliders` | [1.0.0](plugins/dev.novacain.arc.vertical-qs-sliders-1.0.0.arc) | `com.android.systemui` | Adds 1×2 vertical brightness and media volume sliders to Quick Settings tiles with an option to hide the stock brightness bar. |
| Volume Capsule | `dev.novacain.arc.volume-capsule` | [1.0.0](plugins/dev.novacain.arc.volume-capsule-1.0.0.arc) | `com.android.systemui` | Replaces the stock volume panel with a spring-animated, touch-draggable frosted volume capsule. |

## Ed25519 public key

These commands convert the Base64 SPKI (DER) key to PEM and verify an archive with the packer from arc.

```sh
ARC_SPKI='MCowBQYDK2VwAyEAWfjS5NEhY2IWaAJQ4Bq4twjerEPRQyk18lWi0ZSJVPA='
printf "%s" "$ARC_SPKI" | base64 -d | openssl pkey -pubin -inform DER -out arc-signing.pub
python3 tools/arc-packer.py verify plugin.arc --public-key arc-signing.pub
```
