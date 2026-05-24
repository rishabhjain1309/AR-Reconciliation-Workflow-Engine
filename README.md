# AR-Reconciliation-Workflow-Engine
An asynchronous, durable Accounts Receivable reconciliation pipeline built in Python. When a long-running process crashes halfway through 1000 records, most systems restart from zero. This engine resumes from the last successful step — no duplicate work, no data loss, no re-processing records that already completed.
