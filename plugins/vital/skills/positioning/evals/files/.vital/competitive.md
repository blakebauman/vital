# Competitive teardown: Latchkey

Written 2026-03-02. Segment: mid-market software companies.

## Competitive set

| Ring | Who | Position |
| --- | --- | --- |
| Direct | Teleport | Broad infrastructure access; powerful, long to set up |
| Direct | StrongDM | Broad access with recording; sold top-down to security |
| Adjacent | Indent-style chat approvals | Grant access, then step out of the way |
| Adjacent | Cloud IAM and bastion hosts | Already paid for; no record of queries |
| Status quo | A shared admin password in a vault | What most teams do, above all in an outage |

Feature claims come from each vendor's site and were not tested.

## Where everyone sounds the same

"Zero trust", "least privilege", "just-in-time access".

## The wedge

**Emergencies.** Everyone handles the planned request. The outage at 3 a.m. is where the shared password comes out, and where the record goes blank. Latchkey is built for that moment: on-call gets in with no approval, and every query is recorded, so the auditor gets a full replay of the one session they most want to see.

Candidate line: **"Full access in an emergency. Full recording, even then."**

## Watch-outs

Teleport or StrongDM could copy the emergency flow. Large companies will still want one tool for servers and databases.
