# Runbooks

> Актуально для **1.4.1** · Обновлено: 2026-11-19

Пошаговые сценарии эксплуатации. SSH → пользователь-администратор, `sudo -i` для root-команд.

См. также: **[Замена диска / зеркало LVM](Mirror-Disk-Replace)** · **[Паритет со старым боксом](Parity-Matrix)**

## Обновление устройства (`vlanit-update`)

1. Получите подписанный пакет (`vlanit-update-*.tar` + `.asc`).
2. Скопируйте на USB, смонтируйте на устройстве.
3. В удобное окно (звонки прервутся на рестарт АТС):

   ```bash
   sudo vlanit-update            # сканирует USB, сводка, YES
   ```

4. GPG → версии → снапшот `pre-update` → образ АТС → health-check MikoPBX.
5. Проверьте веб. Журнал: `/var/log/vlanit-update.log`.

## Откат после сбоя (`vlanit-rollback`)

```bash
sudo vlanit-rollback            # список снапшотов → выбор → YES
```

Система и данные АТС вернутся к снапшоту, перезагрузка. Изменения в `/cf` и `/storage` после снапшота теряются — это защита.

## Бэкап на USB (`vlanit-backup`)

```bash
sudo vlanit-backup              # найдёт USB, проверит место, спросит подтверждение
```

Останавливает MikoPBX, пишет каталог `vlanit-backup-<host>-<дата>.tar.zst` с `data.tar.zst` (`/var/spool/mikopbx/cf` + `storage`), `system-etc.tar.zst` (`/etc` без `atc-admin-password`), `SHA256SUMS`, `backup-manifest.json`. Затем стартует контейнер и ждёт готовности.

![Пример: бэкап на USB](images/runbooks-1.4.1/04-backup-usb.png)

Журнал: `/var/log/vlanit-backup.log`. На стенде: Т9 PASS.

### Восстановление на том же классе ОС (VLANit → VLANit)

```bash
sudo systemctl stop mikopbx
# смонтировать USB с архивом, например /mnt/usb
cd /mnt/usb/vlanit-backup-<host>-<ts>.tar.zst   # это каталог
sha256sum -c SHA256SUMS
sudo tar -C / --zstd -xf data.tar.zst
# system-etc — только если целевая система того же поколения и вы
# осознанно перезаписываете сеть/ssh/wg; иначе пропустите или копируйте
# выборочно (wireguard, networkd).
# sudo tar -C / --zstd -xf system-etc.tar.zst
sudo systemctl start mikopbx
systemctl is-active mikopbx
curl -kI https://127.0.0.1/ | head -1
```

После восстановления пароль веб-админа АТС **ротируется** (`vlanit-atc-secret`) — старый из бэкапа намеренно не едет на USB.

![Пример: restore + проверка](images/runbooks-1.4.1/05-restore-check.png)

## Миграция АТС со старого бокса

Issue #41. Старый бокс: MikoPBX в rootful Podman (часто bridge `br0`). Новый: quadlet, `Network=host`. Переносятся **данные**, не контейнерный рантайм.

### A. На старом боксе

1. Остановить АТС согласованно (stop контейнера / сервиса MikoPBX).
2. Снять согласованную копию каталогов данных MikoPBX (`cf` + `storage`) на USB. Если на старом боксе уже есть совместимый tar — использовать его; иначе:

   ```bash
   # пути уточнить на боксе (часто /var/spool/mikopbx/… или volume Podman)
   tar -C / --zstd -cpf /mnt/usb/legacy-data.tar.zst \
     path/to/cf path/to/storage
   ```

3. Зафиксировать: версию MikoPBX, uid/gid владельца файлов (`ls -ln`), IP/SIP-транки (понадобятся после).

### B. На новом устройстве (VLANit PBX OS)

1. Чистая установка 1.4.x, сеть/админ/WG из мастера. Дождаться `mikopbx` active.
2. Остановить контейнер: `sudo systemctl stop mikopbx`.
3. Распаковать **только данные** в канонические пути:

   ```bash
   sudo tar -C / --zstd -xf /mnt/usb/legacy-data.tar.zst
   # если архив с «чужими» префиксами — распаковать во временный каталог
   # и скопировать содержимое в:
   #   /var/spool/mikopbx/cf
   #   /var/spool/mikopbx/storage
   ```

4. Владелец: на VLANit данные под контейнером с host-сетью; проверить

   ```bash
   sudo ls -ln /var/spool/mikopbx/cf | head
   # при необходимости: chown -R под uid:gid, который использует образ
   # (сверить с `podman inspect mikopbx` / документацией образа; часто 1001:1001)
   ```

5. **Не** накатывать `system-etc` со старого Ubuntu-бокса целиком (ufw/netplan/chrony сломают хост). Сеть и WG — из мастера VLANit.
6. Старт и проверка:

   ```bash
   sudo systemctl start mikopbx
   # веб-логин, внутренние, транки, записи в storage
   ```

### C. Приёмка

| Проверка | Ожидание |
|---|---|
| `systemctl is-active mikopbx` | active |
| Веб UI | логин, прежние настройки |
| Записи/промпты | на месте в storage |
| SIP | регистрация транков (IP мог смениться — поправить) |
| QEMU same-OS (Т9) | PASS уже на регрессе |
| Старый бокс → новый | FIELD (#42/#49) |

## Подключение WireGuard-пира

1. Публичный ключ — экран завершения или `sudo wg show wg0 public-key`.
2. На пире — адрес из подсети wg0 (по умолчанию `10.66.66.0/24`).
3. На устройстве в `/etc/wireguard/wg0.conf`:

   ```ini
   [Peer]
   PublicKey = <публичный ключ пира>
   AllowedIPs = 10.66.66.2/32
   ```

4. `sudo systemctl restart wg-quick@wg0`, проверка: `sudo wg show`.

## Снапшоты Btrfs

```bash
sudo vlanit-snapshot create before-change
sudo vlanit-snapshot list
sudo vlanit-snapshot delete <имя>
```

## Контроль здоровья устройства

```bash
systemctl status mikopbx
vlanit-doctor
fail2ban-client status sshd
wg show
```
