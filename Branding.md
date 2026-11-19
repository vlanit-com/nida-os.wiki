# Брендинг

> Актуально для **1.4.1** · Обновлено: 2026-11-19

Фирменная стилистика VLANit PBX OS основана на [vlanit.com](https://vlanit.com/).

## Палитра

| Цвет | HEX | Применение |
|---|---|---|
| Фон тёмный | `#09090b` | GRUB, Plymouth, фоны |
| Фон панель | `#121214` / `#1a1a1e` | градиенты, панели |
| Светлый | `#F5F4F0` | текст, логотип, выделение TUI |
| **Золото (акцент)** | `#D4AA6A` | выделения, полосы, прогресс, рамки dialog |
| Золото глубокий | `#B8965A` | вторичные акценты |
| Серый | `#8A8680` | подписи, вторичный текст |

В 16-цветной VGA (мастер на vt): BLACK / WHITE / YELLOW как аппроксимация
палитры выше.

## Логотип

Официальный SVG: `branding/vlanit-logo-on-dark.svg` в репозитории (светлый
вариант для тёмного фона — GRUB, Plymouth, генераторы). Исходник —
vlanit.com (`/assets/logo/vlanit-logo-on-dark.svg`).

## Plymouth (заставка загрузки)

Тема `vlanit`: логотип по центру на тёмном фоне `#09090b`, золотой прогресс.
С 1.4.1 логотип — основной элемент splash (не только мелкий watermark).

![Plymouth: фирменная заставка](images/branding-1.4.0/plymouth-splash.png)

На устройстве: `/usr/share/plymouth/themes/vlanit/`, `Theme=vlanit` в
`/etc/plymouth/plymouthd.conf`. Спека:
[`docs/specs/1.3.2-plymouth-verify.md`](https://github.com/vlanit-com/vlanit-pbx-os/blob/feature/gui-installer/docs/specs/1.3.2-plymouth-verify.md).

## Где используется в ОС

- **Меню GRUB установочного ISO** — фирменный фон, золотые полосы, логотип,
  жёлтое выделение.
- **Plymouth** (загрузка/выключение) — логотип по центру, тёмный фон,
  золотой прогресс.
- **TUI установщика (dialog)** — с 1.3.3 полный `installer/dialogrc`: чёрный
  фон всех виджетов (включая menubox), золотые рамки/заголовки/теги,
  выделение чёрный-на-белом. См. [Экраны установки](Installation-Screens).
- **GUI-установщик** — профили `installer/branding/<profile>/`
  (`VLANIT_BRANDING`); галерея:
  [`docs/gui-installer.md`](https://github.com/vlanit-com/vlanit-pbx-os/blob/feature/gui-installer/docs/gui-installer.md).
- **Консоль** — баннер в `/etc/issue`, MOTD, `ANSI_COLOR` в `/etc/os-release`.

## Генерация ассетов

Фон GRUB и шрифт `unicode.pf2` — при сборке ISO (`branding/make-grub-bg.py`,
`scripts/50-iso.sh`). Plymouth-логотип — `scripts/install-plymouth-theme.sh`
из SVG. В git — SVG и генераторы; PNG сплэша для доков —
`docs/branding/shots/`.

## Для партнёрских материалов

Логотип и палитру — в презентациях и документации с указанием:
«VLANit PBX OS — https://github.com/vlanit-com/vlanit-pbx-os».
