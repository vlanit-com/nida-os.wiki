# Быстрый старт

> Актуально для **1.4.1** · Обновлено: 2026-11-19

## 1. Скачайте ISO

[Страница релизов](https://github.com/vlanit-com/vlanit-pbx-os/releases) →
последний релиз → `VLANit-PBX-1.4.1-amd64.iso`. Проверьте контрольную
сумму и GPG-подпись:

```bash
sha256sum -c VLANit-PBX-1.4.1-amd64.iso.sha256
```

## 2. Запишите на флешку (любой способ)

- **Linux:** `sudo dd if=VLANit-PBX-1.4.1-amd64.iso of=/dev/sdX bs=4M status=progress` (все данные на флешке будут удалены!)
  или `sudo bash scripts/write-usb.sh dist/VLANit-PBX-1.4.1-amd64.iso /dev/sdX` из репозитория.
- **Windows:** Rufus → режим **DD-образ**; или balenaEtcher
- **macOS:** `sudo dd if=... of=/dev/rdiskN bs=4m`; или balenaEtcher
- **Ventoy:** скопируйте ISO на подготовленную флешку

Подробнее (GNOME Disks, KDE ISO Image Writer и др.) — в [полной инструкции](https://github.com/vlanit-com/vlanit-pbx-os/blob/feature/gui-installer/docs/installation.md).

## 3. Установите

1. Загрузите устройство в **UEFI-режиме** с флешки (Boot Menu: F11/F12).
2. В меню GRUB выберите «Установить VLANit PBX OS … (UEFI)».
3. Откроется **графический мастер** (HTML). Нет framebuffer —
   автоматически TUI / dialog. Скрины: [Экраны установки](Installation-Screens).
4. Шаги: оборудование → диск (опц. RAID1) → сеть → система →
   **WireGuard** → подтверждение → прогресс → завершение.
   **Диск будет полностью очищен. Минимум Data-LV ≥ 8 ГиБ; продакшен ≥ 50 ГиБ.**

## 4. Первый вход

После перезагрузки система сама поднимет MikoPBX (первая инициализация 3–6 минут):

- **Веб-интерфейс АТС:** `https://<IP-адрес>` (IP на экране завершения; логин/пароль из мастера).
- **SSH:** пользователь из мастера, порт 22. root по SSH отключён.
- **Консоль:** баннер VLANit, логин/пароль админа.

## 5. Готово

- WireGuard (если включён): pubkey был на экране завершения — добавьте на пир.
- Перед экспериментами: `vlanit-snapshot create before-change`.
