# Nida OS — документация проекта

> Актуально для версии **1.4.8** · [Репозиторий](https://github.com/vlanit-com/nida-os) · [Релизы и ISO](https://github.com/vlanit-com/nida-os/releases)

Nida OS — автономный установочный ISO: Debian 13 **или** Alpine/OpenRC + Podman + MikoPBX в контейнере, Btrfs со снапшотами, WireGuard, OTA-обновления. Два файла в релизе: `Nida-OS-1.4.8-amd64.iso` и `Nida-OS-1.4.8-alpine-amd64.iso`.

## Для пользователей и инженеров в поле

- **[Быстрый старт](Quick-Start)** — 5 шагов: скачать ISO, записать флешку, установить, войти в MikoPBX.
- **[Connect Nida Edge to Nida Portal](Connect-Nida-Edge)** — English: Edge shows model, serial, and code; open portal `/add`, sign in, tap Connect. Old enrol stays as fallback.
- **[Экраны установки](Installation-Screens)** — GUI-мастер (Debian) и dialog-walk Alpine: диски, RAID1, прогресс, первая загрузка.
- **[FAQ и известные проблемы](FAQ)** — живой список решений типовых проблем.
- **[Runbooks](Runbooks)** — обновление, откат, бэкап/restore, миграция АТС со старого бокса, WireGuard.
- **[Замена диска (зеркало LVM)](Mirror-Disk-Replace)** — диагностика, degraded, `lvconvert --repair`, resync (со скринами).
- **[Паритет со старым боксом](Parity-Matrix)** — сверка настроек Ubuntu-стика ↔ Nida OS.
- **[Совместимое железо](Hardware-Compatibility)** — проверенные модели и контроллеры (пополняется по мере установок).

## Для партнёров

- **[Брендинг](Branding)** — логотип, фирменные цвета, где что используется.

## Журнал версий

- **[Release Notes](Release-Notes)** — что нового в каждой версии, как обновиться.

## Техническая документация (в репозитории, версионируется с кодом)

- [Архитектура](https://github.com/vlanit-com/nida-os/blob/master/docs/architecture.md) — Golden Image, Live, Btrfs, Quadlet, provisioning.
- [Установка (полная)](https://github.com/vlanit-com/nida-os/blob/master/docs/installation.md) — все способы записи флешки, мастер, WireGuard.
- [Тестирование](https://github.com/vlanit-com/nida-os/blob/master/docs/testing.md) — сценарии Т1–Т9, фактические результаты.
- [Диагностика](https://github.com/vlanit-com/nida-os/blob/master/docs/troubleshooting.md) — журналы, откат, восстановление из бэкапа.
- [Спецификации](https://github.com/vlanit-com/nida-os/tree/master/docs/specs) и [ADR](https://github.com/vlanit-com/nida-os/tree/master/docs/adr) — решения и их обоснования.

## Правила этого вики

1. Здесь — оперативная и полевая документация; всё, что связано с версиями кода, живёт в репозитории (ссылки выше).
2. В начале каждой страницы — «актуально для версии X.Y.Z» и дата обновления.
3. Пункты FAQ по мере взросления переносятся в `docs/troubleshooting.md` репозитория.
