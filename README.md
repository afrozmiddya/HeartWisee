# HeartWisee settings

Set a fresh DJANGO_SECRET_KEY in the process environment before using Django.
Generate a different secret for each environment and store it privately.
The application does not load .env files automatically.

For a local shell with Django installed, generate a temporary key with:

```sh
export DJANGO_SECRET_KEY="$(python -c 'from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())')"
```

Debugging is off by default. Set DJANGO_DEBUG=true only for local development.
DJANGO_ALLOWED_HOSTS defaults to loopback hosts. Set it to a comma-separated
list of actual hostnames in production. Use a persistent secret in production.

For a fresh local database, run `python manage.py migrate` before starting
`python manage.py runserver`. Back up existing local databases before pulling
the change that stops tracking the empty SQLite file.
