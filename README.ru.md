# Notes Manager

[English](README.md) · Русский

Notes Manager — приложение на Django 5.2 для личных заметок. Заметки можно создавать, редактировать, удалять, объединять в категории, помечать тегами, закреплять и архивировать. К ним можно прикреплять файлы и открывать доступ другим пользователям. В интерфейсе на Bootstrap есть панель статистики, расширенный поиск и экспорт в PDF. Поддерживаются вход по паролю и через Яндекс, а также разграничение доступа по ролям.

## Локальный запуск

Клонируйте репозиторий и перейдите в его корень. Используйте Python 3.10, как в Dockerfile. Создайте виртуальное окружение командой `python -m venv venv`. В Windows (cmd) активируйте его командой `venv\Scripts\activate`, в Linux и macOS — `source venv/bin/activate`.

Установите зависимости командой `python -m pip install -r requirements.txt`. Для разработки с SQLite подойдёт `python -m pip install -r test_requirements.txt`. Этот набор отличается только отсутствием драйвера MySQL.

В корне репозитория создайте локальный файл `.env`. Задайте новое случайное значение `SECRET_KEY` и укажите `ALLOWED_HOSTS=localhost,127.0.0.1`. По умолчанию [настройки](config/settings.py) используют SQLite с файлом `db.sqlite3`. Для MySQL установите полный набор зависимостей и задайте `DB_ENGINE=mysql`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST` и `DB_PORT`.

```sh
python manage.py migrate
python manage.py check
python manage.py runserver
```

[Зарегистрируйтесь](http://localhost:8000/accounts/register/) или [войдите](http://localhost:8000/accounts/login/). Для создания администратора выполните `python manage.py createsuperuser`. При локальной проверке используйте учебные данные. Обработчик создания заметки выводит её содержимое в консоль сервера.

Чтобы подключить вход через Яндекс, зарегистрируйте приложение в [Яндекс OAuth](https://oauth.yandex.com/) с адресом возврата `http://localhost:8000/auth/complete/yandex-oauth2/`. Впишите `SOCIAL_AUTH_YANDEX_OAUTH2_KEY` и `SOCIAL_AUTH_YANDEX_OAUTH2_SECRET` в `.env`, перезапустите сервер и откройте сайт через localhost.

## Поиск и экспорт

Кнопка PDF есть в списке заметок, в результатах расширенного поиска и на странице отдельной заметки. ReportLab (`pip install reportlab==4.1.0`, входит в оба набора зависимостей) выводит текст, категорию, теги, статус, даты создания и изменения. Обработчик экспорта поддерживает только PDF.

| Адрес | Что попадает в PDF |
| --- | --- |
| `/notes/export/pdf/` | Все ваши заметки, включая архивные |
| `/notes/export/pdf/?id=42` | Одна ваша заметка или заметка, которой с вами поделились |
| `/notes/export/pdf/?query=orchard` | Результаты поиска, по умолчанию без архивных заметок |

**Проверяйте содержимое PDF перед отправкой.** Если фильтр некорректен, например даты указаны в обратном порядке, в файл попадут все ваши заметки. Параметр `include_shared` добавляет после фильтрации все заметки, которыми с вами поделились. При пустой выборке сервер возвращает HTTP 404.

## REST API и проверки

После входа откройте [документацию API](http://localhost:8000/api/docs/) или перейдите к `/api/notes/`, `/api/categories/` и `/api/tags/`. Django REST Framework использует текущую сессию и по умолчанию возвращает по десять элементов на страницу. Поиск по тексту доступен по адресу `/api/notes/?search=orchard`, статистика — по `/api/notes/stats/`.

Запустите группы тестов из [Makefile](Makefile) командой `make test` или напрямую через Python.

```sh
python manage.py test apps.accounts.tests
python manage.py test apps.notes.tests.test_models apps.notes.tests.test_forms apps.notes.tests.test_views apps.notes.tests.test_api
```

Для ручной проверки создайте две заметки вне архива. Добавьте слово «orchard» только в одну из них. Найдите его на странице `/notes/search/`, выгрузите результаты и убедитесь, что в PDF попала только найденная заметка.

## Дополнительные руководства

См. [установку](docs/INSTALLATION.md), [запуск в Docker](docs/DOCKER_DEPLOYMENT.md) и [развёртывание на Ubuntu](docs/deployment_guide.md). Явно выбирайте файл Compose параметром `-f`. В [docker-compose.yaml](docker-compose.yaml) описаны приложение и миграции, в [docker-compose.yml](docker-compose.yml) — приложение, база данных и Nginx.

## Участие в разработке

Прочитайте [AGENTS.md](AGENTS.md) и [CONTRIBUTING.md](CONTRIBUTING.md). Создайте тематическую ветку от `master` и откройте pull request в `master`. Сопровождающий проверит изменения и выполнит слияние вручную. См. [архитектуру](docs/architecture.md), [журнал решений](docs/decisions/README.md) и [историю изменений](CHANGELOG.md).

## Лицензия

MIT
