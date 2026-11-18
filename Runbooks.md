# Runbooks

> Актуально для **1.3.3** · Обновлено: 2026-11-19

Пошаговые сценарии эксплуатации устройства. Выполняются по SSH (пользователь-администратор, `sudo -i` для root-команд).

## Обновление устройства (`vlanit-update`)

1. Получите подписанный пакет обновления (`vlanit-update-*.tar` + `.asc`) — от VLANit или через `--online` при настроенном канале.
2. Скопируйте обе части на USB-флешку, смонтируйте на устройстве.
3. Запустите в удобное время (звонки прервутся на время перезапуска АТС):

   ```bash
   sudo vlanit-update            # сканирует USB, покажет сводку, попросит YES
   ```

4. Устройство проверит GPG-подпись, версии и контрольные суммы, создаст снапшот `pre-update`, обновит образ АТС (и security-пакеты в онлайн-режиме) и дождётся готовности MikoPBX.
5. Проверьте веб-интерфейс. Журнал: `/var/log/vlanit-update.log`.

## Откат после сбоя (`vlanit-rollback`)

```bash
sudo vlanit-rollback            # список снапшотов → выбор → YES
```

Система и данные АТС вернутся к состоянию снапшота, устройство перезагрузится. Изменения в `/cf` и `/storage` после снапшота будут потеряны — это защита, а не побочный эффект.

## Бэкап на USB (`vlanit-backup`)

```bash
sudo vlanit-backup              # найдёт USB, проверит место, спросит подтверждение
```

Останавливает MikoPBX, архивирует `/cf` + `/storage` + `/etc` в `vlanit-backup-<host>-<дата>.tar.zst`, запускает контейнер обратно и проверяет его готовность.

**Восстановление из бэкапа:**

```bash
sudo systemctl stop mikopbx
sudo mount /dev/sdX1 /mnt        # флешка с бэкапом
sudo tar -C / --zstd -xf /mnt/vlanit-backup-*/data.tar.zst
sudo systemctl start mikopbx
```

## Подключение WireGuard-пира

1. Публичный ключ устройства — с экрана завершения установки или `sudo cat /etc/wireguard/publickey` (если сохранён) / `sudo wg show wg0 public-key`.
2. На пире создайте конфиг с адресом из подсети wg0 (по умолчанию `10.66.66.0/24`).
3. На устройстве добавьте пира в `/etc/wireguard/wg0.conf`:

   ```ini
   [Peer]
   PublicKey = <публичный ключ пира>
   AllowedIPs = 10.66.66.2/32
   ```

4. `sudo systemctl restart wg-quick@wg0`, проверка: `sudo wg show`.

## Снапшоты Btrfs

```bash
sudo vlanit-snapshot create before-change   # read-only снапшот системы и данных АТС
sudo vlanit-snapshot list
sudo vlanit-snapshot delete <имя>
```

## Контроль здоровья устройства

```bash
systemctl status mikopbx        # контейнер АТС
journalctl -u vlanit-firstboot  # первичная настройка
fail2ban-client status sshd     # блокировки SSH
wg show                         # WireGuard
```
