# Default Scheduled Jobs

## Resetting Stuck Jobs

A job is stuck when it's timeout has been reached.
You can see the job's deadline as the job's `should_run_by` column which is also visible in the Django admin panel.

You can configure how often this scheduled job runs by setting the `stuck_jobs_requeue_interval` option.

> [!NOTE]
> Remember that scheduled jobs get triggered by the scheduler whose interval you can configure using the `scheduler_interval` option.
