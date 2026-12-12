# Notes Manager architecture

## Entry points and configuration

[manage.py](../manage.py) runs Django commands, including migrations and the development server. [WSGI](../config/wsgi.py) and [ASGI](../config/asgi.py) expose the application to servers. The [Dockerfile](../Dockerfile) starts Gunicorn with `config.wsgi:application`. Pick a Compose configuration explicitly. [docker-compose.yaml](../docker-compose.yaml) separates migrations from the web process. [docker-compose.yml](../docker-compose.yml) adds a database and Nginx.

[config/settings.py](../config/settings.py) loads environment variables via python-dotenv. SQLite is the default. Setting `DB_ENGINE=mysql` selects the MySQL backend, which requires mysqlclient. Both apps keep their schema migrations under their own `migrations/` directories.

## HTTP and identity

[config/urls.py](../config/urls.py) routes browser requests to [notes](../apps/notes/urls.py) and [accounts](../apps/accounts/urls.py). Django renders HTML from [templates](../templates/), with Bootstrap loaded by [base.html](../templates/base.html). The dashboard lives at `/` and Django administration at `/admin/`.

Django handles local authentication. The optional Yandex OAuth flow under `/auth/` uses social-auth-app-django and runs [save_yandex_id](../apps/accounts/pipeline.py) to record the provider ID on the user profile. [Account middleware](../apps/accounts/middleware.py) handles role checks for administrative paths, request validation, rate limiting and content security policy. Individual note operations also need object-level permission checks.

## Ownership and writes

[Notes models](../apps/notes/models.py) associate each note, category and tag with a user. A note can have one category and multiple tags. Deleting its category clears the reference. A `NoteSharing` row grants read, edit or admin access to one recipient, with a unique constraint per note and recipient. `NoteAttachment` links file storage to a note through a Django FileField.

In [views.py](../apps/notes/views.py), `note_create` reads POST fields directly, assigns the signed-in user, looks up the category under that owner, saves the note and then links comma-separated tags. This path prints submitted data to the console. Review it separately from `note_edit`, which validates a bound form. Keep ownership checks in each write path.

## Search and PDF output

The list and advanced search templates forward query parameters to `/notes/export/pdf/`. The detail template supplies a note ID. The `export_notes` view selects records before building an in-memory A4 document with ReportLab.

1. With an ID, the view accepts the owner or a sharing recipient. A missing note returns 404 and a denied request returns 403.
2. With valid filters, [NoteSearchForm](../apps/notes/forms.py) scopes category and tag choices to the current user. Its `get_search_queryset` filters owned notes by text, category, tags, archive state and update dates. The optional shared selection is added **after** these filters, so it can include unrelated shared notes.
3. Without parameters or with invalid filters, the view selects every owned note, including archived entries. A reversed date range triggers this fallback.
4. An empty selection returns 404. Otherwise the response contains the PDF with note text and metadata.

## REST API

The [DRF router](../apps/notes/api_urls.py) registers notes, categories and tags under `/api/`. [Viewsets](../apps/notes/api.py) scope querysets to the session user and use [serializers](../apps/notes/serializers.py) for representation and input. Note search uses DRF's `search` parameter, with separate `category`, `tag` and `ordering` options. The HTML search and PDF flow use `query` and their own form. The `/api/docs/` page is served by the HTML views.

## Verification

Run `python manage.py check` and `make test` from the repository root. The [README](../README.md) lists the individual Django test labels and a filtered PDF check. For permission changes, compare a note owner's API list with a recipient's list, then verify that the recipient can export the shared note by ID and an unrelated account receives 403.

Record changes to ownership, filtering or deployment boundaries in the [decision log](decisions/README.md).
