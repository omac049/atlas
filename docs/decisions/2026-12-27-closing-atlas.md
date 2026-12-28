# Closing Atlas

Status: **the owner decided on 2026-12-27 to close Atlas and take it off his Mac.** The
decision takes effect when he merges this file. Nothing had been switched off when it was
written.

## The decision

- No more work and no money goes into Atlas.
- The background jobs stop and the folder leaves the Mac. The code and its record stay on
  GitHub. The data stays in the owner's iCloud Drive, because it was never in this repository.

## Why

- Five trading hypotheses were tested and none passed ([FINDINGS](../FINDINGS.md)).
- The 90-day study ended at a 6.17% median yearly return on a median basket of $52.80, on
  paper, against signed lines of 15% and $500 (pull request #126).
- The sixth charter (pull request #127, signed 2026-11-19) asked for $10 a month of paper
  profit on $2,000. Even a pass would be too small to be worth the owner's time.

## The sixth charter's trial

**Withdrawn before scoring.** Its window ran to 2027-01-18, with payouts awaited to
2027-02-17, and the charter kept the monitor on until then. Stopping now ends it early. This
repository holds no scorer and no result for it, so it is neither a pass nor a fail and no
number from it should be quoted.

## What is left to do

- [ ] Merge #126, the day-90 record. It reads NO-GO.
- [ ] Settle #127: merge it as a record of the withdrawn trial, or close it.
- [ ] Run the last backup, stop the ten `com.atlas.*` jobs and remove the folder from the Mac.
- [ ] Park samebetornot.com and verifiedfees.com (owner's call, 2026-12-27): one page saying the
  site is closed, published after the jobs stop so the nightly build can't overwrite it. Their
  pages say they are checked or rebuilt nightly, which stops being true then.
- [ ] Keep both domains for the year already paid (bought 2026-09-04 and 2026-09-08) and turn off
  auto-renew.
- [ ] Cancel the venue API keys and the Search Console service account key.

## Where things are

| What | Where |
| --- | --- |
| Code, charters, results | this repository |
| Databases, order books, reports | iCloud Drive, folder `Atlas-backups` |
| How to restore | `deploy/README.md`, "Restoring a backup" |

## What would reopen it

Something new: a data source, a venue or a fee schedule that did not exist when the tests ran.
Reopening needs a new charter. The paper-only rule in `AGENTS.md` still applies.
