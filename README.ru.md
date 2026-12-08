# arc-repo

[English](README.md) | [Русский](README.ru.md)

[![License](https://img.shields.io/badge/license-GPLv3-blue)](https://github.com/novaca1n/arc/blob/main/LICENSE)
![Platform](https://img.shields.io/badge/Nothing_OS_4.1-Android_16-262626)
![Signatures](https://img.shields.io/badge/Ed25519-Signed-226d56)
![Injection](https://img.shields.io/badge/Xposed-Vector-5365a2)

Официальный каталог подписанных `.arc` для [arc](https://github.com/novaca1n/arc) на Nothing OS 4.1 / Android 16.

В arc откройте **Plugins → Catalog** и обновите список. Для ручного подключения введите `novaca1n/arc-repo` или [прямой URL индекса](https://novaca1n.github.io/arc-repo/repo.json).

## Плагины

| Плагин | ID | Версия | Целевые процессы | Описание |
| --- | --- | --- | --- | --- |
| Lockscreen Clocks | `dev.novacain.arc.clocks` | [1.0.2](plugins/dev.novacain.arc.clocks-1.0.2.arc) | `com.android.systemui` | 67 циферблатов crDroid, включая OOS, с настройками масштаба, цвета, формата времени и яркости AOD. |
| Adaptive Color Engine | `dev.novacain.arc.color-engine` | [1.0.0](plugins/dev.novacain.arc.color-engine-1.0.0.arc) | `com.android.systemui`, `com.nothing.launcher` | Динамические палитры Material You по обоям для SystemUI, Nothing Launcher и виджетов Nothing. |
| Lockscreen Depth Clipping | `dev.novacain.arc.depth` | [1.0.0](plugins/dev.novacain.arc.depth-1.0.0.arc) | `com.android.systemui` | Управляет перекрытием часов передним планом на экране блокировки. Поддерживает собственную PNG-маску. |
| Glass Shade & Drawer | `dev.novacain.arc.glass` | [1.0.0](plugins/dev.novacain.arc.glass-1.0.0.arc) | `com.android.systemui`, `com.nothing.launcher` | Матовое стекло, размытие и зерно для шторки, панели громкости, меню приложений и карточек уведомлений. |
| Home Screen Gravity | `dev.novacain.arc.home-screen-gravity` | [1.0.0](plugins/dev.novacain.arc.home-screen-gravity-1.0.0.arc) | `com.nothing.launcher` | Иконки, папки и виджеты рабочего стола падают при наклоне и встряхивании телефона. |
| Icon Resize | `dev.novacain.arc.icon-resize` | [1.0.0](plugins/dev.novacain.arc.icon-resize-1.0.0.arc) | `com.nothing.launcher` | Меняет размер иконок по сетке перетаскиванием и оформляет папки 2×1 как размытые капсулы. |
| Lucent Folders & Widgets | `dev.novacain.arc.lucent` | [1.0.0](plugins/dev.novacain.arc.lucent-1.0.0.arc) | `com.nothing.launcher` | Матовое стекло, размытие обоев и зерно для папок и виджетов Nothing Launcher. |
| Arc Motion Engine | `dev.novacain.arc.motion` | [1.0.0](plugins/dev.novacain.arc.motion-1.0.0.arc) | `com.nothing.launcher`, `com.android.systemui` | Пружинные анимации запуска и закрытия приложений, рабочего стола, растяжения края и шторки. |
| Gesture Bar Style | `dev.novacain.arc.nav` | [1.0.0](plugins/dev.novacain.arc.nav-1.0.0.arc) | `com.android.systemui`, `com.nothing.launcher` | Настраивает ширину, толщину, прозрачность и акцентный цвет полосы жестовой навигации и панели задач. |
| Settings Entry | `dev.novacain.arc.settings-entry` | [1.0.0](plugins/dev.novacain.arc.settings-entry-1.0.0.arc) | `com.android.settings` | Добавляет настраиваемую строку быстрого входа в arc вверху системных настроек. |
| Settings Entry Style | `dev.novacain.arc.settings-entry-style` | [1.0.0](plugins/dev.novacain.arc.settings-entry-style-1.0.0.arc) | `com.android.settings` | Применяет готовое оформление строки arc в системных настройках с основным цветом темы. |
| Shade Warm-Up | `dev.novacain.arc.shade-warm` | [1.0.0](plugins/dev.novacain.arc.shade-warm-1.0.0.arc) | `com.android.systemui` | Заранее подготавливает шторку при касании строки состояния, чтобы сгладить начало раскрытия. |
| SideKey / Essential Key | `dev.novacain.arc.sidekey` | [1.0.1](plugins/dev.novacain.arc.sidekey-1.0.1.arc) | `android`, `com.android.systemui`, `com.nothing.launcher` | Переназначает жесты Essential Key, добавляет подсветку края, мини-панель медиа и батареи и анимации возврата. |
| iOS-Style Unlock Animation | `dev.novacain.arc.unlock-anim` | [1.0.0](plugins/dev.novacain.arc.unlock-anim-1.0.0.arc) | `com.android.systemui` | Плавно поднимает, масштабирует и скрывает часы и виджеты при разблокировке свайпом или отпечатком. |
| Vertical QS Sliders | `dev.novacain.arc.vertical-qs-sliders` | [1.0.0](plugins/dev.novacain.arc.vertical-qs-sliders-1.0.0.arc) | `com.android.systemui` | Добавляет вертикальные плитки 1×2 для яркости и громкости. Штатную полосу яркости можно скрыть. |
| Volume Capsule | `dev.novacain.arc.volume-capsule` | [1.0.0](plugins/dev.novacain.arc.volume-capsule-1.0.0.arc) | `com.android.systemui` | Заменяет штатную панель громкости перетаскиваемой матовой капсулой с пружинной анимацией. |

## Открытый ключ Ed25519

Команды ниже преобразуют Base64 SPKI (DER) в PEM и проверяют архив упаковщиком из репозитория arc.

```sh
ARC_SPKI='MCowBQYDK2VwAyEAWfjS5NEhY2IWaAJQ4Bq4twjerEPRQyk18lWi0ZSJVPA='
printf "%s" "$ARC_SPKI" | base64 -d | openssl pkey -pubin -inform DER -out arc-signing.pub
python3 tools/arc-packer.py verify plugin.arc --public-key arc-signing.pub
```
