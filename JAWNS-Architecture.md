### Logging

The worker daemons and the various Jawns commands write extensively to a (local) file `jawns.log`. This is often a helpful debugging resource.

### AWS Services used

* Result Queue which streams stdout/stderr from workers to `gather` program (SQS FIFO queue)
* Command Queue which sends messages to worker daemons (SQS FIFO queue)
* Job Table (DynamoDB table)
* pre/post job file transfers to/from workers (S3 bucket)
* job termination emails (SES)

### Job Status

* **Available**: Transitions to **Running** when a worker starts running it
* **Running**: Transitions to **Succeeded** if the worker encounters no internal errors, and job completes with exit code 0. Transitions to **Failed** if an internal error was encountered or job exited with non-0 exit code. Transitions to **CancelRequested** if the `canceljob` command is received.
* **CancelRequested**: Transitions to **Canceled** when the worker running this job terminates this job.
* **Succeeded**, **Failed** and **Canceled** are terminal states.



