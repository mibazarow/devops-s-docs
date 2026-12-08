# Скачать

!!! warning "Это бета-версия"
    Программа ещё обкатывается. Используйте её на свой страх и риск,
    обязательно делайте резервные копии важных данных и проверяйте результат
    перед применением на живом сайте. Стабильной версии пока нет.

Текущая версия: **0.2.3 beta**, 8 декабря 2026.

[Все релизы](https://github.com/mibazarow/devops-s-docs/releases){ .md-button }

## macOS

[Скачать DMG для Apple Silicon](https://github.com/mibazarow/devops-s-docs/releases/download/v0.2.3/DevOP-S-0.2.3-beta-aarch64.dmg){ .md-button .md-button--primary }

- macOS 13 или новее, Apple Silicon (arm64).
- Внутри: Chrome, EmbeddingGemma, WebView2 не нужен.
- SHA-256: `cf872014cc8566846beb0dba4b17f6d4169c759488be01c5a646526ccf532cb7`

Приложение не подписано и не нотаризовано. Если macOS предупреждает о
разработчике, откройте через правый клик → **Открыть**.

## Windows

[Скачать установщик для Windows x64](https://github.com/mibazarow/devops-s-docs/releases/download/v0.2.3/DevOP-S-0.2.3-beta-x64-setup.exe){ .md-button .md-button--primary }

- Windows 10/11 x64.
- Внутри: Chrome, EmbeddingGemma, WebView2 Runtime и VC++ Runtime.
- Отдельно ставить Chrome или Visual C++ не нужно.
- SHA-256: `86a142f69b57a7733278b5451fa4fdb64e087aa0c9bfceb2211c47db3b38f146`

Установщик не подписан, поэтому SmartScreen может предупредить о неизвестном
издателе. Нажмите «Подробнее» → «Выполнить в любом случае».

## Что нового в 0.2.3

- Встроенный BxMCP теперь виден агенту как сервер `bitrix`; пустой
  `config/mcp.json` больше не означает «MCP нет».
- После онбординга сначала скачивается только публичная часть. Через несколько
  секунд можно работать с сайтом.
- Ядро и `upload/` докачиваются в фоне. В чате висит заметное предупреждение:
  пока работайте только с публичной частью.
- Когда ядро и `upload/` готовы, предупреждение исчезает автоматически.
- Если фоновая синхронизация упала, в предупреждении есть кнопка «Повторить».
- Исправлен медленный обход `bitrix`: список файлов снимается одним `find`.
- Папка проекта по домену: `devops.camouf.ru` → `devops_camouf_ru`.

## Что было в 0.2.1

- Первичная синхронизация после онбординга.
- Синхронизация и деплой без системных `sh`, `rsync`, `ssh`, `sshpass`.
- Локальный git через `git2`, документация без git.
- Встроенные Chrome for Testing 158 и EmbeddingGemma.
- Windows: offline WebView2 и app-local VC++ Runtime.
- Bypass и `server_exec`.
- Кнопка «Стоп» и автоназвание чата.
