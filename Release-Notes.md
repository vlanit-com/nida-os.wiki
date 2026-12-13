# Release Notes

> Обновлено: 2026-12-13

Полный список — [CHANGELOG](https://github.com/vlanit-com/nida-os/blob/master/CHANGELOG.md) · ISO — [релизы](https://github.com/vlanit-com/nida-os/releases).

## 1.4.8 (2026-12-12)

- Продукт **Nida OS**: ISO `Nida-OS-*-amd64.iso`, тёмный бренд GRUB/Plymouth/installer.
- **Alpine dual-track:** `Nida-OS-1.4.8-alpine-amd64.iso` (OpenRC). CI догружает alpine в тот же тег `v1.4.8`, Debian ISO не перезаписывается.
- Скрины Alpine dialog: [Экраны установки](Installation-Screens).
- ISO: [v1.4.8](https://github.com/vlanit-com/nida-os/releases/tag/v1.4.8).

## 1.4.7 (2026-11-27)

- HTML GUI — primary: harden `netsurf-fb`; fallback TUI/dialog. `nida.ui=` только принудительно.
- ISO: [v1.4.7](https://github.com/vlanit-com/nida-os/releases/tag/v1.4.7).

## 1.3.3 (2026-11-18)

- **Установщик / тема**: `dialogrc` — все ключи темы явно (menubox, form,
  searchbox…). Раньше пропуски давали defaults Debian: серые списки и
  чужие акценты на экранах мастера. Выделение — чёрный на белом (не
  жёлтый фон VGA → коричневый). Спека в репо:
  `docs/specs/1.3.3-installer-theme.md`. Скрины —
  [Экраны установки](Installation-Screens).
- ISO: [v1.3.3](https://github.com/vlanit-com/vlanit-pbx-os/releases/tag/v1.3.3).

## 1.3.2 (2026-11-18)

- **Установщик**: экран установки — псевдографический прогресс со
  статусами этапов и оценкой остатка времени; псевдографика мастера
  в фирменной теме VLANit (дополнено в 1.3.3); root-LV в процентах от
  диска (25 %, ключ `installer.system_size_pct`), Data — остаток.
- **Загрузка**: vlanit-atc-password-heal больше не задерживает
  первичную настройку (issue #45); мастер не обрывает установку при
  коротком пароле или невалидном часовом поясе — повторный ввод
  (issue #44).
- **Строки версии**: меню GRUB, Application ID ISO, /etc/motd — из
  config/build.yaml; исправлены найденные стендом захардкоженные версии.
- **Т11**: performance baseline после прогона Т2 в `docs/testing.md`.

## 1.3.1 (2026-11-17)

Миграция на Debian 13 (trixie) + функционал зеркала двух дисков.
Подробности — CHANGELOG репозитория (секции 1.3.0 и 1.3.1).

- **Основа**: Debian 13 (trixie) minimal, ядро 6.12.117, Podman 5.4.2,
  MikoPBX 2026.6.99 в контейнере. UEFI-only, офлайн-установщик.
- **Зеркало двух дисков** (эпик #36): LVM (linear/raid1 по выбору
  мастера) → Btrfs; degraded-boot, ESP на оба диска, проверки
  vlanit-doctor `lvm-layout`/`lvm-mirror-health`.
- **Известный дефект этого релиза** (исправлено в 1.3.2): пункты меню
  GRUB внутри ISO и первая строка `/etc/motd` установленной системы
  говорят «1.2.9» — версия была захардкожена в скриптах сборки. Состав
  и версии компонентов релиза — 1.3.1, имена файлов — правильные;
  расхождение только в строках меню GRUB, Application ID ISO и motd.
  Тег по правилу релизов не меняется.

## 1.2.8 (2026-11-14)

- **Provisioning MikoPBX починен корнем** (issue #10): маркер
  `/.dockerenv:ro` — без него DockerCloud не применял env вообще (имя,
  порты, пароль из мастера). Upstream: mikopbx/Core#1104. Пароль веб-админа
  теперь переживает перезагрузку (проверка reboot-api-login — PASS).
- **vlanit-doctor** (issue #9): одна команда сводной диагностики
  установленной ОС (`--quiet`, `--fix-hints`, `--json`), общая библиотека
  проверок с QEMU-агентом.
- **SSH**: host keys генерируются при установке, sshd стартует без
  падений с первой загрузки (issue #17).
- **Часовой пояс АТС** = пояс устройства: /etc/localtime + TZ + PBXTimezone
  через API (issue #18).
- **Безопасность**: пароль веб-админа в Podman secret (не в юните и не в
  podman inspect); API АТС с loopback — только для root (nft meta skuid).
- Самолечение пароля АТС после upstream-сброса: служба на каждой загрузке
  (вторая линия защиты после env-provisioning).

Тестирование (QEMU/KVM, UEFI): **49 проверок агента PASS, 0 WARN**.
Спеки: docs/specs/1.2.8-field-fixes-r2.md, 1.2.8-vlanit-doctor.md.

## 1.2.7 (2026-11-14)

## 1.2.7 (2026-11-14)

- **Первый релиз, собранный полностью через CI** по правилу релизов (идея #11):
  тег → сборка из исходников тега → GPG-подпись контрольных сумм → публикация.
- Первый выпуск с Экраном 1 «Проверка оборудования» в мастере (CPU, ОЗУ,
  сетевые интерфейсы, режим загрузки, предупреждения).
- Рефакторинг по аудиту на овер-инжиниринг (ponytail, issue #21–#28): удалён
  фантомный config/defaults.yaml, мёртвый код, артефакты из git; общие
  модули vlanit_quadlet и gpg-release-common вместо дублей.
- Ядро 6.12.117+deb13-amd64.

Тестирование (QEMU/KVM, UEFI): 42 проверки агента PASS + WARN-CHECK
reboot-api-login (upstream-баг #10).

## 1.2.6 (2026-11-13)

## 1.2.6 (2026-11-13)

Полевые исправления по тесту 1.2.4 (закрыты issue #15–#19):

- sudo и владение файлами: вся система root:root; сборка только в контейнере,
  guard от uid ≥ 1000 в образе.
- Firewall: убрано тестовое правило 10.0.2.0/24 accept.
- Пароль веб-админа из мастера реально доходит до MikoPBX (VLANIT-ENV в
  секции [Container] quadlet — Environment= из [Service] контейнеру не
  передаётся).
- Остановка контейнера 120 с (было 10); PidsLimit 8192 — оба параметра в
  настройке /etc/vlanit/mikopbx-container.conf.
- ssh.service стартует без падений: ключи генерируются до старта sshd.
- Часовой пояс спрашивается в мастере (дефолт Europe/Moscow).

Тестирование (QEMU/KVM, UEFI): 42 проверки агента PASS + WARN-CHECK
reboot-api-login (upstream-баг #10). Спека: docs/specs/1.2.6-field-fixes.md.
 · Полный список файлов и checksums — на [странице релизов](https://github.com/vlanit-com/nida-os/releases).

## 1.2.5 (2026-11-13)

Ядро: гарантированно последнее из trixie-security — 6.12.116+deb13-amd64 (в 1.2.4 было 6.12.107):

- Корень 1: mmdebstrap очищает /etc/resolv.conf в rootfs → apt в chroot молча не резолвил, security/updates-апгрейды не применялись. Фикс: rm висячего symlink + cp -L.
- Корень 2: security/updates-источники писались после full-upgrade. Фикс: источники до full-upgrade.
- Guard сборки: linux-image-amd64 Installed == Candidate, иначе шаг падает.
- Старые ядра вычищаются явным purge: golden-образ 471M → 322M.
- Детали: docs/specs/1.2.5-kernel-latest.md (issue #11).

Тестирование (QEMU/KVM, UEFI): 36 PASS + 1 WARN-CHECK (reboot-api-login — известный upstream-баг MikoPBX, issue #10).

Харденинг, закрыт весь фидбек полевых тестов 1.2.2:

- Вход в установленную систему: login + SSH host keys при первой загрузке.
- Firewall: nftables default-deny, открыты только порты телефонии и управления (ADR-0003).
- Журналы переживают перезагрузку (persistent journal, лимит 200 МБ).
- Лимиты контейнера АТС: 4096 процессов, стоп до 120 с.
- Кнопка питания: короткое нажатие — игнор, длинное — выключение.

## 1.2.3 (2026-11-13)

Исправления по полевым тестам и аудиту безопасности:

- apt: добавлены trixie-security / trixie-updates — unattended-upgrades работает.
- NTP: systemd-timesyncd включён; установщик пишет /etc/timezone.
- Русский в мастере установки: консольный шрифт с кириллицей (квадраты ушли).
- Пароль АТС: пустой пароль → автогенерация (показ на экране завершения); файл quadlet с паролем — права 0600.
- Подтверждено: SSH_PORT=23 и WEB_ADMIN_PASSWORD корректно доходят до контейнера.

## 1.2.2 (2026-11-13)

- Логотип VLANit в меню GRUB установочного ISO (по центру, между заголовком и меню).
- Plymouth: фирменная заставка загрузки/выключения — логотип, тёмный фон, золотой индикатор прогресса.
- Фирменные цвета в меню GRUB установленной системы.

## 1.2.1 (2026-11-13)

- **Важно для железа:** загрузка с USB-флешки (исправлены GRUB fat-модуль и поиск носителя в initramfs).
- Фирменный брендинг vlanit.com (цвета, фон GRUB, консольный баннер).
- Репозиторий очищен от бинарников.

## 1.2.0 (2026-11-12)

- OTA-обновления: `vlanit-update` (USB-пакеты с GPG-подписью, `--online`) и `vlanit-rollback` (откат из Btrfs-снапшота).
- Безопасность: unattended-upgrades, запрет root по SSH, host fail2ban, контроль стандартного пароля MikoPBX.
- Бэкап на USB: `vlanit-backup`.

## 1.1.0 (2026-11-12)

- WireGuard VPN с преднастройкой при установке (свои ключи, автозапуск, публичный ключ на экране завершения).
- Брендинг ОС: os-release, консольные баннеры.

## 1.0.0 (2026-11-12)

- Первый публичный релиз: автономный установочный ISO, Debian 13 + Podman + MikoPBX 2026.6.99, Btrfs со снапшотами, русский мастер установки.

## Как обновиться

- С версии 1.2.0/1.2.1: `vlanit-update` с пакетом обновления (см. [Runbooks](Runbooks)) или чистая установка с нового ISO.
- С версии 1.0/1.1: чистая установка (OTA-пакеты начинаются с 1.2).
