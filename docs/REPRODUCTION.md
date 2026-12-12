# Reproduction paths

Moved verbatim from CLAUDE.md.

## Reproduction paths — what needs a live account vs. what doesn't

- `tests/e2e/test_sync_e2e.sh` **requires a live GameChanger account, a real Google
  Calendar, `gog` installed and pre-authenticated, and network access** — its own header
  comment says to run it "on 192.168.1.14 where gog is authenticated." It is excluded
  from CI. An agent cannot run this offline or reproduce a bug through it without real
  credentials being supplied by a human.
- Everything in `tests/test_sync.py`, `tests/test_session.py`, and `tests/test_cli.py`
  runs fully offline with mocks/fixtures — these are the right place to add a
  reproduction test for any bug that doesn't require hitting the live GameChanger API.
- There is currently **no saved API response JSON anywhere in the repo** to replay a
  parsing bug against. A bug report like "clips aren't showing up" cannot be reproduced
  offline today; see `.agent_native/agent_roadmap.md` items 1, 4, and 5 for how to build
  that capability incrementally (starting with synthetic fixtures matching the documented
  shapes, then real captured-and-redacted ones once a human runs the commands with live
  credentials).
