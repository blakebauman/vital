# Emergency access

For when production is down and the usual path isn't available: nobody is awake to approve, chat is down, or Latchkey itself is what broke.

## Set it up

1. Name an on-call group under **Emergency → Group**. It can follow a PagerDuty or Opsgenie schedule.
2. Choose the databases it covers.
3. Run `latchkey emergency prepare` on each laptop in the group. This stores a sealed certificate that renews every week in the background.

## Use it

Run `latchkey emergency open orders-db --reason "checkout down"`. It unseals the certificate and opens a [direct connection](network.md#direct-connections). No approval is needed. The certificate works for one hour.

Latchkey pages the database's approvers straight away, and opens a review that one of them must close within three days. The review shows who opened the session, when, from where, and the reason they gave.

## Practice

Run `latchkey emergency drill` once a quarter. It walks through the same steps against a test database and reports anyone whose certificate has lapsed.
