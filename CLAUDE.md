# CFB Hub: retired

CFB Hub (X College Football Bets until 16 October 2026) was retired on 13 December 2026, the owner's
call ("i think it's time to retire the cfb hub and all the subsequent github jobs that reference it").
The site at https://demon-x13.github.io/cfb-hub/ is one hand-written notice, `index.html`, linking NFL
Hub. There is no job: the "Update the site" workflow is disabled and its file is gone, with the job's
code (`tools/`), its data (`data/`, `state.json`, `news.json`) and `docs/`.

The whole site as it last ran is in git history, at the commit before the retirement (the job's last
publish, `cfb: update 2026-12-13 05:23 UTC`). To bring it back, revert the retirement commit, then
enable the workflow again (Actions, "Update the site", Enable workflow). It began as `cfb/` inside
DEMON-X13/nfl-hub, whose `cfb/` is now a notice of its own.
