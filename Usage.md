# How to Use

## Create Background Jobs

```python
from django_async_job_pipelines.jobs import job

@job(name="do-something")
def job1(a, b):
    """
    function implementation
    """

job1.run_later("a", b="b")  # Run job in background
```

> [!WARNING]
> Job names must be unique.

> [!NOTE]
> `job1.run_later` queues the job to be run in the background.

Jobs functions are identified by their `name` which you pass to the `job` decorator.
You an change the implementation of the `job1` function even after you've pushed jobs to the queue.
Or, you can even move the job to another module.
When the consumer runs it'll use the new implementation.

> [!WARNING]
> If you change the function signature after it's been queued the job will fail.

## Run the Consumer

Create a [new Django management command](https://docs.djangoproject.com/en/5.2/howto/custom-management-commands/#module-django.core.management). Load your jobs modules and call the `start_consumer` command. In the below example I'm creating a command called `run_consumer` in `run_consumer.py`:

```python
from django.core.management.base import BaseCommand
from django.core.management import call_command

from blah.jobs import job1


class Command(BaseCommand):
    def handle(self, *args, **options):
        call_command("start_consumer")
```

> [!NOTE]
> Make sure you import all job functions so they get registered.

> [!CAUTION]
> You only need to create this command once. It'll consume all jobs.

Then, run the command you just created:

```bash
python manage.py run_consumer
```

## Pipelines or Chain of Jobs

To create a series of jobs to be run in order sequentially use steps.
Each `Step` can have one or more jobs.

```python
from django_async_job_pipelines.steps import Step


@job(name="do-something")
def func(a, b):
    """
    function implementation
    """
    print("In func")
    print(a, b)


@job(name="do-something-else")
def funcs():
    """
    function implementation
    """

step1 = Step()
j1 = step1.add_job(func, "a", b="b")

step2 = step1.create_next_step()
j2 = step2.add_job(funcs)

step3 = step2.create_next_step()
j3 = step3.add_job(func, "a", b="b")
j4 = step3.add_job(func, "a", b="b")
j5 = step3.add_job(func, "a", b="b")

step4 = step3.create_next_step()
j6 = step4.add_job(funcs)
```

> [!NOTE]
> `j1` runs first. Then `j2` runs. `j3`, `j4`, `j5` run concurrently. Finally, `j6` runs.

> [!TIP]
> With this feature you never need to write concurrency management code anymore!
> No more thread or `asycio` task management!

## Scheduled Jobs

This app comes with a scheduler out of the box. It runs every [`scheduler_interval`](https://github.com/sadeh-congnition/django-async-job-pipelines/wiki/Installation#configure) seconds.

It checks if there are any scheduled jobs which should run.

### Creating Scheduled Jobs

All scheduled jobs are defined via code only once and before the consumer starts.
The best place to do this is in the [management command](https://github.com/sadeh-congnition/django-async-job-pipelines/wiki/Usage#run-the-consumer) you created to trigger the consumer.

> [!CAUTION]
> Scheduled job functions must not take any arguments or keyword arguments in their signature.

### Default Scheduled Jobs

In order to keep the job queue healthy the following scheduled jobs run by default:

- Old jobs removal
- Resetting stuck jobs

Learn more [here].

## Admin Page

This app has `django` admin pages for monitoring jobs.
For example, you can check why specific jobs failed.

> [!TIP]
> When a jobs fails its stacktrace gets saved to the job instance to improve debugging experience.

## Advanced Topics

### async Jobs

> [!IMPORTANT]
> `async`, regular jobs and mixing them is supported.
>
> However, depending on the type of concurrency you've configured this app with
>
> - If the majority of your jobs are `async` then use the `asyncio` concurrency type. (coming soon!)
> - Otherwise use the 'threads' concurrency type.
>
> For advanced users, note the following scenarios can occur:
>
> - Concurrency type is `asyncio` but the job is a regular Python function
> - Concurrency type is `threads` but the job is an `async` function
>
> In such cases, `sync_to_async` and `async_to_sync` functions of the `asgi` package are used to resolve the mismatch by changing the flavor of the function.
> If you're using `async` jobs to improve performance you want to pay attention to such mismatches.

### Using a Custom Database

If the load on this db is too high and you want to offload the job queue traffic to another database you can use a custom database as the job queue.

> [!NOTE]
> Please read the `django` multiple databases [support docs](https://docs.djangoproject.com/en/5.2/topics/db/multi-db/) in case you're not familiar with this topic.

> [!IMPORTANT]
> If you change the database:
>
> - There may be some jobs in the old db which are not processed yet.
> - You'd need to run job queue's migrations for the new db.
>
> ```bash
> python manage.py migrate --database=<NEW_DB_NAME>
> ```

### `sqlite3` as Database

By default, `django` uses `sqlite3` as db.
When using this option keep in mind that `sqlite3` data is in one file.

> [!CAUTION]
> It's your responsibility to ensure this file is backed up.
> Removing a `sqlite3` db file leads to loss of all data in that file.
