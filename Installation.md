# How to Install and Configure

## Install

```bash
pip install https://github.com/sadeh-congnition/django-async-job-pipelines.git
```

> [!IMPORTANT]
> A `pypi` package is coming soon once scheduled implementation is tested and redundant dependencies are removed.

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
    "db_name": "default",  # name of database to use as job queue
    "scheduler_interval": 10,  # the interval in seconds for scheduler to run
    "stuck_jobs_requeue_interval": 60,  # the interval in seconds for resetting stuck jobs
}
```

> [!IMPORTANT]
> The above is the default configuration.

> [!NOTE]
> Note that with the `asyncio` concurrency option the limit refers to the number of `asyncio` tasks running concurrently in the event loop.
