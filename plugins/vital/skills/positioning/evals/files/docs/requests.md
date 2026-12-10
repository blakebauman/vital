# Requests and approvals

An engineer asks for access with `latchkey request orders-db --for 2h --reason "refund backfill"`, or with the `/latchkey` command in chat.

## Who approves

Each database has a policy that names its approvers. A policy can require one or two approvals, and can require that an approver isn't on the requester's team. People can't approve their own requests.

## What the engineer gets

After approval, Latchkey creates a database role for that person, with the permissions in the policy, and prints a connection string that points at the proxy. The role is dropped when the time runs out. Sessions still open at that point are closed.

## Standing grants

A policy can pre-approve a group for read-only access, up to 30 days at a time. Latchkey lists standing grants on the Reports page and reminds approvers before they lapse.

## Limits

- The longest grant is 12 hours, other than standing grants.
- A request nobody answers expires after 24 hours.
