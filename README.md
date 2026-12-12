# Notes Manager

English · [Русский](README.ru.md)

Notes Manager is a Django 5.2 application for personal notes. Create, edit and delete notes, organize them with categories and tags, pin or archive entries, attach files and share notes with other users. The Bootstrap interface includes a statistics dashboard, advanced search and PDF export. Accounts support local login, Yandex OAuth and role-based access.

## Run locally

Clone the repository and open its root directory. Use Python 3.10 as in the Dockerfile. Create a virtual environment with `python -m venv venv` and activate it with `venv\Scripts\activate` on Windows (cmd) or `source venv/bin/activate` on Linux and macOS.

Install dependencies with `python -m pip install -r requirements.txt`. For SQLite development, `python -m pip install -r test_requirements.txt` installs the same packages except for the MySQL driver.

Create an untracked `.env` in the repository root. Set `SECRET_KEY` to a new random value and `ALLOWED_HOSTS=localhost,127.0.0.1`. [Settings](config/settings.py) default to SQLite in `db.sqlite3`. For MySQL, use the full requirements and set `DB_ENGINE=mysql`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST` and `DB_PORT`.

```sh
python manage.py migrate
python manage.py check
python manage.py runserver
```

[Register](http://localhost:8000/accounts/register/) or [sign in](http://localhost:8000/accounts/login/). To create an administrator, run `python manage.py createsuperuser`. Use sample data locally. The create view prints submitted note content to the server console.

For optional [Yandex OAuth](https://oauth.yandex.com/), register an application with callback `http://localhost:8000/auth/complete/yandex-oauth2/`. Set `SOCIAL_AUTH_YANDEX_OAUTH2_KEY` and `SOCIAL_AUTH_YANDEX_OAUTH2_SECRET` in `.env`, restart the server and use the localhost URL.

## Search and export

Use the PDF button in the note list, advanced search results or note detail page. ReportLab (`pip install reportlab==4.1.0`, included in both requirements files) writes the content, category, tags, status and creation and update timestamps. The export handler supports PDF only.

| URL | Selection |
| --- | --- |
| `/notes/export/pdf/` | All your own notes, including archived ones |
| `/notes/export/pdf/?id=42` | One note you own or someone shared with you |
| `/notes/export/pdf/?query=orchard` | Matching notes, excluding archived entries by default |

**Check the selection before sharing a PDF.** Invalid filters, including a reversed date range, export all your own notes. Enabling `include_shared` adds all notes shared with you after filtering. An empty selection returns HTTP 404.

## REST API and checks

After signing in, open [API documentation](http://localhost:8000/api/docs/) or browse `/api/notes/`, `/api/categories/` and `/api/tags/`. Django REST Framework uses session authentication and returns ten items per page by default. Try `/api/notes/?search=orchard` for text search and `/api/notes/stats/` for totals.

Run the test groups defined in the [Makefile](Makefile) with `make test` or directly with Python.

```sh
python manage.py test apps.accounts.tests
python manage.py test apps.notes.tests.test_models apps.notes.tests.test_forms apps.notes.tests.test_views apps.notes.tests.test_api
```

For a manual check, create two unarchived notes with “orchard” in only one. Search for that word at `/notes/search/`, export the results and verify that the PDF contains only the matching note.

## Further reading

See the [installation guide](docs/INSTALLATION.md), [Docker guide](docs/DOCKER_DEPLOYMENT.md) and [Ubuntu guide in Russian](docs/deployment_guide.md). Choose the Compose file explicitly with `-f`. [docker-compose.yaml](docker-compose.yaml) defines web and migration services. [docker-compose.yml](docker-compose.yml) defines web, database and Nginx services.

## Contributing

Read [AGENTS.md](AGENTS.md) and [CONTRIBUTING.md](CONTRIBUTING.md). Branch from `master`, open a pull request against `master` and leave merging to a maintainer for manual review and merge. See the [architecture](docs/architecture.md), [decision log](docs/decisions/README.md) and [changelog](CHANGELOG.md).

## License

MIT
