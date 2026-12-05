# DevOP-S — документация

Публичная пользовательская документация приложения DevOP-S. Исходники самого
приложения не публикуются.

## Локальная сборка

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
mkdocs serve
```

Откройте http://127.0.0.1:8000.

## Публикация

Push в `main` запускает GitHub Actions и выкладывает сайт на GitHub Pages:
https://mibazarow.github.io/devops-s-docs/
