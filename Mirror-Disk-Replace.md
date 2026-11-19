# Замена диска и эксплуатация зеркала LVM

> Актуально для **1.4.1** · Обновлено: 2026-11-19 · Issue #39 · Стенд: Т-mirror фазы 1–4 (REPLACE_PASS)

Зеркало — LVM RAID1 (`vg0/root`, `vg0/data`), не mdadm. ESP на обоих дисках (`VLANIT_EFI` / `VLANIT-ESPB`). Команды ниже — только те, что прошли QEMU-стенд (`lvconvert --repair`, не `--replace`).

## Установка зеркала

В мастере: два кандидата → режим «Зеркало двух дисков».

![Установщик: режим зеркала](images/runbooks-1.4.1/00-installer-mirror.png)

## Диагностика

### Здоровое зеркало

```bash
sudo lvs -a -o+devices,lv_health_status,sync_percent
sudo blkid -L VLANIT-ESPB    # второй ESP на месте
sudo vlanit-doctor           # lvm-layout / lvm-mirror-health
```

Ожидание: оба LV на двух PV, `Health` пустой/`-`, `Sync=100.00`.

![Консоль: lvs на стенде](images/runbooks-1.4.1/15-lvs-console.png)

![Пример: здоровое зеркало](images/runbooks-1.4.1/01-lvs-healthy.png)

### Деградация (один диск изъят / умер)

Система должна грузиться со второго диска; АТС продолжает работать. Doctor может дать WARN — ожидаемо.

```bash
sudo lvs -a -o+devices,lv_health_status,sync_percent
findmnt -n /
pvs
```

![Пример: деградация](images/runbooks-1.4.1/02-lvs-degraded.png)

![Doctor на стенде](images/runbooks-1.4.1/16-doctor.png)

## Замена умершего диска (проверено на стенде)

Предусловия: система в degraded-режиме на живом диске; новый диск ≥ размера старого PV, чистый (без разделов/PV).

1. Определить новый диск (`lsblk -d -o NAME,SIZE,TYPE,TRAN`).
2. Разметить как при установке: ESP 1 ГиБ (EF00) + LVM (8E00):

```bash
NEW=/dev/sdX          # подставить реальное имя
wipefs -a "$NEW"
sgdisk --zap-all "$NEW"
sgdisk -n1:1MiB:+1024MiB -t1:EF00 -c1:"VLANIT_EFI" "$NEW"
sgdisk -n2:0:0 -t2:8E00 -c2:"VLANIT_LVM" "$NEW"
partprobe "$NEW"
# nvme/mmc: разделы ${NEW}p1 / ${NEW}p2; иначе ${NEW}1 / ${NEW}2
ESP=${NEW}1
PV=${NEW}2
```

3. Подключить PV и починить зеркало:

```bash
pvcreate -y "$PV"
vgextend vg0 "$PV"
lvconvert -y --repair vg0/root
lvconvert -y --repair vg0/data
```

4. Скопировать ESP с живого диска (источник — `VLANIT-ESPB` или смонтированный `/boot/efi`):

```bash
mkfs.vfat -F 32 -n VLANIT_EFI "$ESP"
mkdir -p /mnt/vlanit-newesp /mnt/vlanit-espsrc
mount "$(blkid -L VLANIT-ESPB)" /mnt/vlanit-espsrc   # или другой живой ESP
mount "$ESP" /mnt/vlanit-newesp
cp -a /mnt/vlanit-espsrc/. /mnt/vlanit-newesp/
umount /mnt/vlanit-newesp /mnt/vlanit-espsrc
```

5. Дождаться resync (фон, минуты–десятки минут):

```bash
watch -n 5 'sudo lvs -o name,sync_percent,lv_health_status vg0'
# готово: Sync=100.00 на root и data, Health пустой
```

![Пример: repair + resync](images/runbooks-1.4.1/03-replace-resync.png)

6. Проверка: `sudo vlanit-doctor`, перезагрузка, при необходимости `efibootmgr -v`.

## Рост зеркала из однодисковой установки

Если ставили на один диск (`linear`) и позже добавили второй:

1. Разметить второй диск (ESP + LVM), `pvcreate`, `vgextend vg0 <pv>`.
2. Конвертация:

```bash
lvconvert -y --type raid1 --alloc anywhere vg0/root
lvconvert -y --type raid1 --alloc anywhere vg0/data
```

3. Скопировать ESP на второй диск (как выше), дождаться sync.

> На стенде Т-mirror проверялась замена в уже-raid1; рост из linear — по ADR-0004 / спеке, перед полевым применением прогнать на стенде.

## Предупреждения

- Разница размеров дисков: usable = меньший; остаток большего не используется.
- До конца resync зеркало снова деградируемо — не вынимать второй диск.
- Не путать с mdadm (`/proc/mdstat` пуст — норма для LVM RAID1).
- Точная процедура стенда: `rootfs/vlanit-test-agent.sh` (блок mirror-replace), отчёт в `docs/testing.md` (Т-mirror, REPLACE_PASS).
