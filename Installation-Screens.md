# Экраны установки

> Актуально для версии **1.4.8** · Обновлено: 2026-12-13

Primary UI — **графический мастер** (HTML + `netsurf-fb`). Fallback:
Cursive TUI (`nida-tui`), затем `dialog`. Шаги одни и те же
(`installer/screens.yaml`). Скрины GUI — mock-probe (2×SSD UEFI);
на железе тот же интерфейс, данные оборудования реальные.

Галерея в репозитории:
[`docs/gui-installer.md`](https://github.com/vlanit-com/nida-os/blob/master/docs/gui-installer.md)
· спека:
[`docs/specs/gui-installer.md`](https://github.com/vlanit-com/nida-os/blob/master/docs/specs/gui-installer.md).
Полная инструкция: [`docs/installation.md`](https://github.com/vlanit-com/nida-os/blob/master/docs/installation.md).
Alpine walk в репо: [`docs/alpine-installer.md`](https://github.com/vlanit-com/nida-os/blob/master/docs/alpine-installer.md).

Принудительный UI в cmdline GRUB: `nida.ui=gui|tui|dialog`.

## Загрузка с USB

![Меню загрузки GRUB](images/install-1.4.7/00-grub-menu.png)

Фирменный фон GRUB (тёмный + зелёный акцент), пункт «Установить Nida OS … (UEFI)» и режим
отладки. Таймаут → автозагрузка. Нужен UEFI (Legacy BIOS не поддерживается).

После GRUB — фирменная заставка [Plymouth](Branding), затем мастер.

## Мастер (GUI)

**1. Оборудование** — CPU, ОЗУ, интерфейсы, UEFI. Без UEFI дальше нельзя:

![Экран 1. Проверка оборудования](images/install-1.4.7/01-hardware.png)

**2. Диск** — целевой накопитель (будет очищен); схема ESP / System LVM /
Data:

![Экран 2. Выбор диска](images/install-1.4.7/02-disk.png)

При двух и более дисках — один диск или **зеркало RAID1**:

![Экран 2. RAID1](images/install-1.4.7/02b-disk-raid.png)

**3. Сеть** — интерфейс, DHCP или static (адрес / шлюз / DNS):

![Экран 3. Сеть](images/install-1.4.7/03-network.png)

**4. Система и MikoPBX** — hostname, админ (пароль ≥ 8), SSH, часовой
пояс, имя и пароль веб-АТС (пусто = автоген). WireGuard — на следующем
шаге:

![Экран 4. Система и MikoPBX](images/install-1.4.7/04-system.png)

**5. WireGuard** — включить после установки или нет; адрес wg0 и порт
(при «не включать» не применяются):

![Экран 5. WireGuard](images/install-1.4.7/05-wireguard.png)

**6. Подтверждение** — сводка (в т.ч. WG) перед стиранием диска:

![Экран 6. Подтверждение](images/install-1.4.7/06-confirm.png)

**7. Установка** — процент, статус, ETA (без JS, meta-refresh). Журнал:
`/var/log/nida-install.log`:

![Экран 7. Установка](images/install-1.4.7/07-progress.png)

**8. Завершение** — IP, URL веб-админки, пароль АТС / WG pubkey / RAID
при наличии; reboot:

![Экран 8. Завершение](images/install-1.4.7/08-finish.png)

## Fallback

| Условие | UI |
|---|---|
| `/dev/fb0` + `netsurf-fb` | HTML GUI (скрины выше) |
| нет fb / GUI упал | `nida-tui` (Cursive) |
| нет бинаря TUI | `dialog` |
| `autoinstall.yaml` | без UI |

Старые скрины dialog 1.3.3: `images/install-1.3.3/` (архив).

## Alpine ISO (dialog, 1.4.8)

Live Alpine — `nida.ui=dialog` на tty1 (кириллица: CyrSlav-DejaVu). Тот же
набор шагов, что GUI. Галерея: `images/install-1.4.8-alpine/`.

![GRUB Alpine](images/install-1.4.8-alpine/01-grub-menu.png)

![Оборудование](images/install-1.4.8-alpine/02-hardware.png)

![Выбор диска](images/install-1.4.8-alpine/03-disk-select.png)

![Подтверждение диска](images/install-1.4.8-alpine/03b-disk-confirm.png)

![Режим дисков](images/install-1.4.8-alpine/04-disk-mode.png)

![Второй диск](images/install-1.4.8-alpine/04b-mirror-disk2.png)

![Подтверждение зеркала](images/install-1.4.8-alpine/05-mirror-confirm.png)

![Сеть](images/install-1.4.8-alpine/06-network.png)

![Параметры системы](images/install-1.4.8-alpine/07-system-params.png)

![Listen port WireGuard](images/install-1.4.8-alpine/07b-wireguard-port.png)

![Сводка](images/install-1.4.8-alpine/08-summary.png)

![Прогресс](images/install-1.4.8-alpine/09-gauge-early.png)

![Середина](images/install-1.4.8-alpine/10-gauge-mid.png)

![Позже](images/install-1.4.8-alpine/11-gauge-progress.png)

![Финиш dialog](images/install-1.4.8-alpine/12-finish.png)

После reboot:

![Boot](images/install-1.4.8-alpine/13-post-reboot-console.png)

![Login](images/install-1.4.8-alpine/15-login-or-console.png)

Баннер: Alpine + OpenRC + Podman + MikoPBX. HTML-финиш мастера
(тот же GUI, что Debian; на Alpine live его нет):

![Финиш GUI](images/install-1.4.8-alpine/gui-08-finish.png)

## Первая загрузка

После reboot (USB можно извлечь) — Plymouth, затем консоль.

**Plymouth** — wordmark Nida по центру (тёмный фон, зелёный прогресс):

![Plymouth: фирменная заставка](images/branding-1.4.7/plymouth-splash.png)

Подробнее: [Брендинг](Branding).

![Первая загрузка](images/install-1.4.7/13-firstboot.png)

Вход — локальный администратор из мастера. MOTD — версия и команды:

![Вход и MOTD](images/install-1.4.7/14-login-motd.png)

Геометрия LVM (root = `system_size_pct` % usable, Data — остаток;
зеркало RAID1 при выборе):

![lvs](images/install-1.4.7/15-lvs.png)

Диагностика: `sudo nida-doctor` (GUI при наличии FB):

![nida-doctor](images/doctor-1.4.7/01-overview.png)

Дальше — [Быстрый старт](Quick-Start): веб-интерфейс MikoPBX, SIP.
