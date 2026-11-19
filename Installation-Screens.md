# Экраны установки

> Актуально для версии **1.4.1** · Обновлено: 2026-11-19

Primary UI — **графический мастер** (HTML + `netsurf-fb`). Fallback:
Cursive TUI (`vlanit-tui`), затем `dialog`. Шаги одни и те же
(`installer/screens.yaml`). Скрины GUI — mock-probe (2×SSD UEFI);
на железе тот же интерфейс, данные оборудования реальные.

Галерея в репозитории:
[`docs/gui-installer.md`](https://github.com/vlanit-com/vlanit-pbx-os/blob/feature/gui-installer/docs/gui-installer.md)
· спека:
[`docs/specs/gui-installer.md`](https://github.com/vlanit-com/vlanit-pbx-os/blob/feature/gui-installer/docs/specs/gui-installer.md).
Полная инструкция: [`docs/installation.md`](https://github.com/vlanit-com/vlanit-pbx-os/blob/feature/gui-installer/docs/installation.md).

Принудительный UI в cmdline GRUB: `vlanit.ui=gui|tui|dialog`.

## Загрузка с USB

![Меню загрузки GRUB](images/install-1.4.1/00-grub-menu.png)

Фирменный фон GRUB, пункт «Установить VLANit PBX OS … (UEFI)» и режим
отладки. Таймаут → автозагрузка. Нужен UEFI (Legacy BIOS не поддерживается).

После GRUB — фирменная заставка [Plymouth](Branding), затем мастер.

## Мастер (GUI)

**1. Оборудование** — CPU, ОЗУ, интерфейсы, UEFI. Без UEFI дальше нельзя:

![Экран 1. Проверка оборудования](images/install-1.4.1/01-hardware.png)

**2. Диск** — целевой накопитель (будет очищен); схема ESP / System LVM /
Data:

![Экран 2. Выбор диска](images/install-1.4.1/02-disk.png)

При двух и более дисках — один диск или **зеркало RAID1**:

![Экран 2. RAID1](images/install-1.4.1/02b-disk-raid.png)

**3. Сеть** — интерфейс, DHCP или static (адрес / шлюз / DNS):

![Экран 3. Сеть](images/install-1.4.1/03-network.png)

**4. Система и MikoPBX** — hostname, админ (пароль ≥ 8), SSH, часовой
пояс, имя и пароль веб-АТС (пусто = автоген). WireGuard — на следующем
шаге:

![Экран 4. Система и MikoPBX](images/install-1.4.1/04-system.png)

**5. WireGuard** — включить после установки или нет; адрес wg0 и порт
(при «не включать» не применяются):

![Экран 5. WireGuard](images/install-1.4.1/05-wireguard.png)

**6. Подтверждение** — сводка (в т.ч. WG) перед стиранием диска:

![Экран 6. Подтверждение](images/install-1.4.1/06-confirm.png)

**7. Установка** — процент, статус, ETA (без JS, meta-refresh). Журнал:
`/var/log/vlanit-install.log`:

![Экран 7. Установка](images/install-1.4.1/07-progress.png)

**8. Завершение** — IP, URL веб-админки, пароль АТС / WG pubkey / RAID
при наличии; reboot:

![Экран 8. Завершение](images/install-1.4.1/08-finish.png)

## Fallback

| Условие | UI |
|---|---|
| `/dev/fb0` + `netsurf-fb` | HTML GUI (скрины выше) |
| нет fb / GUI упал | `vlanit-tui` (Cursive) |
| нет бинаря TUI | `dialog` (тема 1.3.3) |
| `autoinstall.yaml` | без UI |

Старые скрины dialog 1.3.3: `images/install-1.3.3/` (архив).

## Первая загрузка

После reboot (USB можно извлечь) — Plymouth, затем консоль.

**Plymouth** — логотип VLANit по центру:

![Plymouth: фирменная заставка](images/branding-1.4.0/plymouth-splash.png)

Подробнее: [Брендинг](Branding).

![Первая загрузка](images/install-1.3.3/13-firstboot.png)

Вход — локальный администратор из мастера. MOTD — версия и команды:

![Вход и MOTD](images/install-1.3.3/14-login-motd.png)

Геометрия LVM (root = `system_size_pct` % usable, Data — остаток;
зеркало RAID1 при выборе):

![lvs](images/install-1.3.3/15-lvs.png)

Диагностика: `sudo vlanit-doctor`:

![vlanit-doctor](images/install-1.3.3/16-doctor.png)

Дальше — [Быстрый старт](Quick-Start): веб-интерфейс MikoPBX, SIP.
