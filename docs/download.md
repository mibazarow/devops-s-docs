# Скачать

!!! warning "Это бета-версия"
    Программа ещё обкатывается. Используйте её на свой страх и риск,
    обязательно делайте резервные копии важных данных и проверяйте результат
    перед применением на живом сайте. Стабильной версии пока нет.

Текущая версия: **0.2.1 beta**, 8 декабря 2026.

[Все релизы](https://github.com/mibazarow/devops-s-docs/releases){ .md-button }

## macOS

[Скачать DMG для Apple Silicon](https://github.com/mibazarow/devops-s-docs/releases/download/v0.2.1/DevOP-S-0.2.1-beta-aarch64.dmg){ .md-button .md-button--primary }

- macOS 13 или новее, Apple Silicon (arm64).
- Внутри: Chrome, EmbeddingGemma, WebView2 не нужен.
- SHA-256: `dd0f98536982c1fce3607aa9a37698fe89b2b1785925597e2c185bc966b0cd48`

Приложение не подписано и не нотаризовано. Если macOS предупреждает о
разработчике, откройте через правый клик → **Открыть**.

## Windows

[Скачать установщик для Windows x64](https://github.com/mibazarow/devops-s-docs/releases/download/v0.2.1/DevOP-S-0.2.1-beta-x64-setup.exe){ .md-button .md-button--primary }

- Windows 10/11 x64.
- Внутри: Chrome, EmbeddingGemma, WebView2 Runtime и VC++ Runtime.
- Отдельно ставить Chrome или Visual C++ не нужно.
- SHA-256: `694112f9f0b222e6e94b1e68b380839876c239624b896e63da027659132f7ef0`

Установщик не подписан, поэтому SmartScreen может предупредить о неизвестном
издателе. Нажмите «Подробнее» → «Выполнить в любом случае».

## Что нового в 0.2.1

- Первый запуск: после онбординга сайт синхронизируется автоматически,
  с блокирующим экраном и этапами «публичная часть → ядро → загрузки».
- Папка проекта называется по домену: `devops.camouf.ru` → `devops_camouf_ru`.
- Синхронизация и деплой больше не требуют `rsync`, `ssh`, `sh` или `git` на
  компьютере.
- Встроенный Chrome и EmbeddingGemma.
- Windows-установщик несёт WebView2 и VC++ Runtime.
- Bypass: действия без подтверждений.
- `server_exec`: управление сервером под root по явному запросу.

## Обновление

Автоматического обновления нет. Закройте приложение, установите новую версию
поверх старой. Данные в `~/DEVOP_S_WORKAREA` сохраняются. Перед обновлением
сделайте копию рабочей области.
