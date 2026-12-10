# Session recording

The proxy records sessions. It reads the database protocol as it forwards traffic, so there is nothing to install on the database or on the engineer's laptop.

## What is in a recording

- Each statement, with its start time, duration and row count.
- Result rows, up to a limit you set per database. Columns can be masked by name.
- Errors returned by the database.

Open a recording from **Sessions** to replay it, or search across recordings by text, person or table.

## Storage

Recordings go to your own object storage, encrypted with your key. The default retention is 400 days. Each recording is hashed, and each hash includes the one before it, so a missing or edited recording shows up in the weekly integrity report.

## Turning it off

Recording is on for every database you add and can't be turned off per person. An owner can exclude a database; the exclusion is logged and shown on the Reports page.
