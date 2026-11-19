# Паритет настроек: старый бокс → VLANit PBX OS

> Актуально для **1.4.1** · Обновлено: 2026-11-19 · Issue #40  
> Источник сверки: `pbx-box-standard/media/DEBIAN13_MIGRATION_PLAN.md` «Матрица переноса настроек системы».

Сверка системных настроек Ubuntu-стика (pbx-box-standard) с as-built VLANit PBX OS. Статусы: **OK** паритет/осознанная замена · **DIFF** иное решение · **N/A** не переносится · **FIELD** проверить в поле.

| Настройка (старый бокс) | Старый (Ubuntu 26.04 / стик) | VLANit PBX OS 1.4.x | Решение |
|---|---|---|---|
| Hostname | BOX_HOSTNAME | мастер установки → `/etc/hostname` | OK |
| User + sudo | `vlanit` + sudo | локальный админ из мастера, sudo с паролем | OK (имя может отличаться) |
| SSH: ключ, password off | allow-pw false + keys | root SSH off, `MaxAuthTries 5`, пароль админа из мастера | DIFF: парольный вход админа по SSH допустим (fail2ban); ключи — вручную |
| Console password | hash из secrets | пароль из мастера | OK |
| Часовой пояс | Asia/Dubai (типично) | выбор в мастере → `/etc/timezone` | OK |
| NTP | chrony | `systemd-timesyncd` (debian pool) | OK — замена аналогом |
| Firewall | ufw (deny in, OpenSSH, mdns 5353) | nftables default-drop; 22/80/443/SIP/RTP/WG (`/etc/nftables.conf`) | DIFF — осознанно nftables (ADR-0003); mdns/avahi **не** открыты |
| mDNS / avahi | avahi + 5353/udp | нет в golden | N/A — не переносим (АТС по IP/WG) |
| Сеть | netplan, DHCP RTL8125 | networkd из мастера (static/DHCP) | OK по смыслу |
| WireGuard | пакет + Ansible | wg0 из мастера, автозапуск | OK (встроено) |
| Диски | mdadm RAID1 + LVM root | LVM RAID1 + Btrfs root/data (ADR-0004) | DIFF — иной стек, тот же класс доступности |
| Degraded boot | dracut/md | initramfs local-block + LVM | OK проверено Т-mirror |
| ESP на обоих дисках | ESP-B = копия A | ESP-A + ESP-B, grub на оба | OK |
| Swap | нет | нет | OK |
| Пакеты бокса: qemu/libvirt/virtinst | в пуле стика | **нет** в golden | N/A — appliance АТС, не hypervisor-host |
| restic | в пуле | нет; бэкап = `vlanit-backup` (tar.zst) | OK — замена аналогом |
| smartmontools / nvme-cli / efibootmgr | да | по составу образа (doctor/диагностика) | FIELD — сверить на железе |
| MikoPBX | rootful Podman, bridge br0 | quadlet, `Network=host` | DIFF — среда иная; данные `/cf`+`/storage` переносятся (#41) |
| fail2ban | host | host (journald, sshd) | OK |
| Логи | US9 / install-logs | journald persistent 200M + `/var/log/vlanit-*.log` | DIFF — без US9-стика |
| Ubuntu Pro / Livepatch | опционально | нет | N/A |
| Secure Boot | подписанный shim | SB off на целевых боксах | N/A (как в плане стика) |

## Итог

- **Паритет по эксплуатации АТС** (доступ SSH, firewall default-deny, NTP, TZ, WG, бэкап/откат, degraded mirror) — достигнут с осознанными заменами (nftables, timesyncd, LVM-raid1, quadlet/host).
- **Не переносится:** avahi/mdns, qemu/libvirt как хост ВМ, ufw, chrony, Ubuntu Pro.
- **Открыто на поле (#42 / #49):** smart/nvme на конкретном железе; перенос данных со старого бокса по runbook [#41](Runbooks#миграция-atc-со-старого-бокса).

Новые issue под DIFF не заводим: решения зафиксированы ADR/спеками. FIELD — чеклист полевого визита.
