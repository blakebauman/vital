# Install

Latchkey has two parts: a control service and a proxy. Run both in your own cloud account.

## Requirements

- Kubernetes 1.28 or later, or a Linux host with Docker.
- Network access from the proxy to each database.
- A Slack or Microsoft Teams workspace for approvals.

## Steps

1. Install the Helm chart. It creates the control service, the proxy and a small Postgres database for Latchkey's own records.
2. Open the control service and sign in with your identity provider. The first person to sign in becomes the owner.
3. Add a database under **Databases → Add**. Latchkey needs a role that can create and drop other roles.
4. Connect Slack or Teams under **Settings → Chat**.

Upgrades are a Helm upgrade. The proxy drains open sessions for up to ten minutes before it restarts.

## Sizing

One proxy replica handles about 200 sessions. Add replicas behind a TCP load balancer. The control service runs as one replica and tolerates restarts, because sessions already open don't depend on it.
