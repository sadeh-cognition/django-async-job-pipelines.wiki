# How to Use

## Create Background Jobs

```python
from django_async_job_pipelines.jobs import job

@job(name="do-something", timeout=10)
def job1(a, b):
    """
    function implementation
    """

job1.run_later("a", b="b")  # Will be run by a worker process

# Or
await job1.run_later("a", b="b")  # Will be run by a worker process
```

> [!WARNING]
> Job names must be unique.

> [!NOTE]
> `job1.run_later` queues the job to be run in the background.

Job functions are identified by their `name` which you pass to the `job` decorator.
`timeout` is in seconds and must be provided, too.

You can change the implementation of the `job1` function even after you've pushed jobs to the queue.
Or, you can even move the job to another module.
When the consumer runs it'll use the new implementation.

> [!WARNING]
> If you change the function signature after it's been queued the job will fail.

### Why timeout

`timeout` is a crucial component of a background job so the job runner knows when a job is stuck for whatever reason.

So, you have to think about how much time your job should reasonably take.
If this job doesn't finish running by this time, a default scheduled job will put it back in the queue to be processed again.

## Run the Consumer

Create a [new Django management command](https://docs.djangoproject.com/en/5.2/howto/custom-management-commands/#module-django.core.management). Load your job modules and call the `start_consumer` command. In the below example I'm creating a command called `run_consumer` in `run_consumer.py`:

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

> [!TIP]
> While you write your jobs, keep in mind that the job consumer process has a copy of your code in its memory.
> Any changes you make to your code won't be reflected in the consumer process. You'll have to restart the consumer.

> [!IMPORTANT]
> You can stop the consumer process by pressing `ctrl` + `c` i.e. sending the processing the `SIGINT` signal.

## Pipelines or Chain of Jobs

Use steps to create a series of jobs to be run in order sequentially.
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

> [!NOTE]
> Jobs in each step run concurrently.

> [!TIP]
> With this feature you never need to write concurrency management code anymore!
> No more thread or `asycio` task management!

## Scheduled Jobs

The job consumer comes with a scheduler out of the box. It runs every [`scheduler_interval`](https://github.com/sadeh-congnition/django-async-job-pipelines/wiki/Installation#configure) seconds.

It checks if there are any scheduled jobs which should run.

### Creating Scheduled Jobs

All scheduled jobs are defined via code only once and before the consumer starts.
The best place to do this is in the [management command](https://github.com/sadeh-congnition/django-async-job-pipelines/wiki/Usage#run-the-consumer) you created to trigger the consumer.

> [!NOTE]
> Scheduled job functions do not take any args or keyword args in their signature.

To create scheduled jobs:

```python
# jobs.py
from django_async_job_pipelines.jobs import job

@job(name="name22", timeout=10)
def func(a, b):
    """
    function implementation
    """
    print("In func")
    print(a, b)

# `django` management command module
from django.core.management.base import BaseCommand
from django.core.management import call_command

from django_async_job_pipelines.scheduler import Scheduler, Every
from myproject.jobs import func

class Command(BaseCommand):
    def handle(self, *args, **options):
        with Scheduler() as sched:
            sched.add(name="sched1", job=func, interval=Every().seconds(1))
            sched.add(name="sched2", job=func, interval=Every().seconds(10))
        call_command("start_consumer")
```

> [!NOTE]
> The `Every` object currently only supports `seconds`.

The above code shows how to properly define your scheduled jobs.
Any jobs previously defined which are not in this code will be removed.
Scheduled jobs are defined by their name. They must be unique like `job` names.

> [!TIP]
> You can change how often a scheduled job runs or what job it runs by keeping its `name` the same and changing the `job` or `interval` parameters.

#### How it Works

When you start a consumer there's a thread running every [`scheduler_interval`](https://github.com/sadeh-congnition/django-async-job-pipelines/wiki/Installation#configure) seconds which runs the jobs by their `interval`. For more info see the [deep dive](https://github.com/sadeh-congnition/django-async-job-pipelines/wiki/Deep-Dive#consumer).

> [!IMPORTANT]
> Scheduled jobs are not blocked by jobs in the queue. They run when their time is up during the scheduler run.

### Default Scheduled Jobs

In order to keep the job queue healthy the following scheduled jobs run by default:

- Removing stuck managers
- Resetting stuck jobs

Learn more [here](https://github.com/sadeh-congnition/django-async-job-pipelines/wiki/Default-Background-Jobs#default-scheduled-jobs).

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
