# Reference

## Encryption

By default Coldkeep manages the encryption keys. A workspace admin can turn on
customer-held keys under Settings → Security. Coldkeep then stores only
ciphertext and cannot decrypt it.

## Search

Search runs on an index that Coldkeep builds on its servers. The index covers
message bodies and attachments up to 25 MB.

Workspaces with customer-held keys are not indexed. Users browse by date and
sender.

## Legal hold

An admin can place a hold on any mailbox. A hold stops deletion by users and by
retention rules. Holds work in every workspace.
