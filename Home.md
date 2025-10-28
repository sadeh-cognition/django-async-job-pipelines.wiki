# :fire: djjp: django-async-job-pipelines :fire:

The wait for a simple job queue is over :boom:

## Features :muscle:

- No extra dependencies: use your existing db or sqlite
- Create background jobs (async or regular) from any number of processes
- Run multiple consumers as separate processes
- Configure concurrent job runs (number of threads) for each consumer
- Scheduled jobs
- Pipelines as chain of jobs
- Monitor jobs via `Django` admin panel
- Debug failed jobs using their error stacktrace

## Coming soon :firecracker:

- `pypi` package
- `asyncio` based concurrency
- HTTP interface for the job queue
- Remove `rich` package dependency
- Remove `djclick` package dependency
- Terminal UI for job monitoring

> [!NOTE]
> Progress on features is tracked on the [Kanban board](https://github.com/orgs/sadeh-congnition/projects/2/views/1).

> [!NOTE]
> [Installation docs](https://github.com/sadeh-congnition/django-async-job-pipelines/wiki/Installation)

> [!NOTE]
> [Usage docs](https://github.com/sadeh-congnition/django-async-job-pipelines/wiki/usage)
