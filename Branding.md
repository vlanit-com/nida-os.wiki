# Брендинг

> Актуально для **1.4.8** · Обновлено: 2026-12-13

Продукт **Nida OS** / устройство **Nida Edge**. Kit в репозитории:
[`branding/nida/`](https://github.com/vlanit-com/nida-os/tree/master/branding/nida).

## Палитра

| Цвет | HEX | Применение |
|---|---|---|
| Фон UI | `#F6F7FA` | installer / doctor / update GUI |
| Карточка | `#FFFFFF` | панели форм |
| Текст | `#141414` | основной текст UI |
| Акцент | `#4A6A06` / `#6D9B0A` | кнопки, прогресс, GRUB/Plymouth |
| Фон boot | `#09090b` | GRUB, Plymouth |
| Панель boot | `#121214` | градиенты boot |

## Логотип

Wordmark SVG: `branding/nida/logo/nida-wordmark-on-light.svg` (GUI) и
`nida-wordmark-on-dark.svg` (GRUB/Plymouth). PNG при сборке
(`scripts/render-nida-logo.py` / `scripts/install-nida-branding.sh`).

## Plymouth (заставка загрузки)

Тема `nida`: wordmark по центру на тёмном фоне `#09090b`, зелёный прогресс
`#6D9B0A`.

![Plymouth: фирменная заставка](images/branding-1.4.7/plymouth-splash.png)

На устройстве: `/usr/share/plymouth/themes/nida/`, `Theme=nida` в
`/etc/plymouth/plymouthd.conf`. Спека:
[`docs/specs/1.3.2-plymouth-verify.md`](https://github.com/vlanit-com/nida-os/blob/master/docs/specs/1.3.2-plymouth-verify.md).

## Где используется в ОС

- **Меню GRUB установочного ISO** — тёмный фон, зелёные полосы, wordmark,
  пункт «Установить Nida OS …».
- **Plymouth** (загрузка/выключение) — wordmark по центру, зелёный прогресс.
- **TUI установщика (dialog)** — `installer/dialogrc` (тёмный фон, VGA-акценты).
- **GUI-установщик / doctor / update** — светлый portal; профиль
  `installer/branding/nida/` (`NIDA_BRANDING`); галереи:
  [`docs/gui-installer.md`](https://github.com/vlanit-com/nida-os/blob/master/docs/gui-installer.md),
  [`docs/doctor-gui.md`](https://github.com/vlanit-com/nida-os/blob/master/docs/doctor-gui.md),
  [`docs/update-gui.md`](https://github.com/vlanit-com/nida-os/blob/master/docs/update-gui.md).
- **Консоль** — баннер в `/etc/issue`, MOTD, `ANSI_COLOR` в `/etc/os-release`.

## Генерация ассетов

Фон GRUB — `branding/make-grub-bg.py` при сборке ISO. Plymouth-логотип —
`scripts/install-plymouth-theme.sh` из SVG. В git — SVG и генераторы; PNG
сплэша для доков — `docs/branding/shots/`.

## Для партнёрских материалов

Логотип и палитру — в презентациях и документации с указанием:
«Nida OS — https://github.com/vlanit-com/nida-os».
