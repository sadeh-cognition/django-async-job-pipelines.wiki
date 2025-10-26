# How to Install and Configure

## Install

```bash
pip install https://github.com/sadeh-congnition/django-async-job-pipelines.git
```

`pypi` package is coming soon after a couple of important features are implemented.

## Setup

Add `django_async_job_pipelines` to `Django` installed apps in your `settings.py`:

```Python
INSTALLED_APPS = [
    ...,
    'django_async_job_pipelines',
]
```

Run Database Migrations:

```bash
python manage.py migrate
```

## Configure

Configuration is optional. In your Django `settings` module:

```Python
DJJP = {
    "concurrency": "threads",  # ['threads', 'asyncio'] are valid values, `asyncio` not implemented yet
    "concurrency_limit": 10,  # how many jobs to run concurrently per process
    "db_name": "default",
}
```

Note that with the `asyncio` concurrency option the limit refers to the number of asyncio tasks running in the event loop concurrently.

The above is the default configuration.
