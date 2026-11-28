# VeriCat log witness

Once a day, [vericat.app](https://vericat.app) publishes the latest signed entry of its append-only report log here (`heads.jsonl`, one line per day).

Every log entry includes the hash of the entry before it, so each line here commits to the **entire history up to that day**. GitHub keeps this file's history outside VeriCat's control. If VeriCat ever rewrote an old report or log entry, the hashes would no longer match what was published here.

How to check:
1. Pick any line in `heads.jsonl` and note its `seq` and `entry_hash`.
2. Fetch https://vericat.app/log and find the entry with that `seq`. Its `entry_hash` must match.
3. https://vericat.app/log/verify re-checks every link and Ed25519 signature. The public key is at https://vericat.app/pubkey.
