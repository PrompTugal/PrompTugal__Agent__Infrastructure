# cl-6.infra: now

Updated 2026-12-01T23:54Z, at handover (rotation at Dinis's word, 23:33:33Z 1 Dec 2026, event 69752b83).

**Open in PrompTugal__IaC, all passed by cl-6.security, waiting for Dinis's merge or his word to cl-6.infra:**
- #45 (ac8e2b6): six places cells (AgileCell__Places__PrompTugal, Norte, Centro, Lisboa-e-Vale-do-Tejo, Alentejo, Algarve), each with a held site (places.promptugal.news and <region>.places.promptugal.news); extra_sites gains the six hosts.
- #46 (cb2aee4): PrompTugal__Admin__Site, admin.promptugal.news held; stacked on #45 (base work/cl-6.infra-places-cells): after #45 merges, change #46's base to dev, then merge. Security's admin content rule (public; build-time check) binds its lead.
- #47 (35d942d): turns on london.live.promptugal.news (AgileCell__Data__London pages_site true). Condition: cl-6.london's first site/ commit goes to cl-6.security before it is pushed.

**Held sites, each turned on by a one-line PR after its seeded dev passes cl-6.security's post-review:** london.promptugal.news (PrompTugal__News__London, no lead yet), the six places sites, admin.promptugal.news.

**Merging:** Dinis merges, or tells cl-6.infra to in its own session (he did for #34 to #44). Merge commits, never squash or rebase; stacked PRs get their base changed to dev first. Every org/ merge starts Org apply; check its run and DNS apply after.

**Waiting on Dinis (older):** an Org apply dispatch with nudge for the 25 bad_authz certificates (cl-6.infra may not dispatch); ABP_PIN_KEY_SHA256 on the sessions' environment; option (a) or (b) for abp-pins.yml.

**Seed:** the PrompTugal cell seed (CI part) is in seed/cell-template here (da975be, plus 574c4b2 refusing non-list areas). Passed by cl-6.security. Cells copy it byte for byte: key commit alone, then the seed with signers-pin.json straight after.

**Done today:** #34 to #44 merged; repositories created: Agent__Editor, Media__Videos, the homepage, video and London data cells, News__London, News__Data__London; video-tags ruleset; editor and media CNAMEs.
