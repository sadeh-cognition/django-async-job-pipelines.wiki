
# How to Use

## Create Background Jobs

```python

from django_async_job_pipelines.jobs import job

@job(name="name")  # Job names must be unique
def job1(a, b):
    """
    function implementation
    """
```

You can change the implementation of the `job1` function even after you've pushed jobs to the queue. When the consumer runs it'll use the new implementation. If you change the function signature the job will fail.

## Run the Consumer

Create a [new Django management command](https://docs.djangoproject.com/en/5.2/howto/custom-management-commands/#module-django.core.management). Load your jobs modules and call the `start_consumer` command. In the below example I'm creating a command called `run_consumer` in `run_consumer.py`:

```python
from django.core.management.base import BaseCommand
from django.core.management import call_command

from blah.jobs import job1  # import job functions so they get registered


class Command(BaseCommand):
    def handle(self, *args, **options):
        call_command("start_consumer")
```

Then, run the command you just created:

```bash
python manage.py run_consumer
```

## Admin Page

This app has `django` admin pages where you can monitor jobs.
For example, you can check why specific jobs failed.
When a jobs fails its stacktrace gets saved to the job instance to improve debugging experience.

## async Jobs

`async`, regular jobs and mixing them is supported.

However, depending on the type of concurrency you've configured this app with

- If the majority of your jobs are `async` then use the `asyncio` concurrency type. (coming soon!)
- Otherwise use the 'threads' concurrency type.

For advanced users, note the following scenarios can occur:

- Concurrency type is `asyncio` but the job is a regular Python function
- Concurrency type is `threads` but the job is an `async` function

In such cases, `sync_to_async` and `async_to_sync` functions of the `asgi` package are used to resolve the mismatch by changing the flavor of the function. If you're using `async` jobs to improve performance you want to pay attention to such mismatches.

## Using a Custom Database

If the load on this db is too high and you want to offload the job queue traffic to another database, then either create a PR or wait a bit until this feature is added.

By default, `django` uses `sqlite3` as db.
When using this option keep in mind that `sqlite3` data is in one file.
It's your responsibility to ensure this file is backed up and things like server restarts don't lead to loss of all data in that file.
