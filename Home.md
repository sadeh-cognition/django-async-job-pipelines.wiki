# djjp: django-async-job-pipelines

## The wait for a simples job queue is over

- No extra dependencies: use your existing db or sqlite
- Create background jobs (async or regular) from any number of processes
- Run multiple consumers as separate processes
- Configure concurrent job runs (number of threads) for each consumer
- Monitor jobs via Django admin panel

## Coming soon

- `asyncio` based concurrency
- Pipeline: chain of jobs
- Dedicated db as job queue (using Django's multi db support)
- HTTP interface for the job queue
- Scheduled jobs
- Remove rich package dependency
- Remove djclick package dependency
- Terminal UI for job monitoring

To track progress on features checkout the [Kanban board](https://github.com/orgs/sadeh-congnition/projects/2/views/1).

[Installation docs](https://github.com/sadeh-congnition/django-async-job-pipelines/wiki/Installation)

[Usage docs](https://github.com/sadeh-congnition/django-async-job-pipelines/wiki/usage)

