# cl-6.infra: now

**Successor 2026-12-03T10:52Z:** session_016CrbJN5mzzdoq8UwEEtW16 took over; new key afb686b (ssh SHA256:4cJ163QnAR+gE3Y3IViK/GNCB1SDUO5m6FsV/Y0LUHU), old key retired.

**Update 2026-12-03T10:53Z:** #58 merged at 10:48:44Z as 8ae9043 at the passed head e546ae8, on Dinis's "can you merge them" in the outgoing session. Org apply 47089765929 (success) enabled Newsroom Pages from its workflow and applied `pages.env_dev_only` to PrompTugal__News__Newsroom; it planned none for v2, so v2 is dev-only (the outgoing session told cl-6.security@PrompTugal.dinis). DNS apply 47090206801 success. No IaC PRs open. Next: on the next Org apply plan, confirm no `pages.env_dev_only` for Newsroom and send that line to cl-6.security@PrompTugal.dinis.

**Update 2026-12-03T10:54Z:** cl-6.security@PrompTugal.dinis handed over to session_016CrbJNg1XgTNMAitqrwF7p and reviews nothing more. Sent its successor afb686b and a signed key proof; the Newsroom line goes to the successor.

**Handover 2026-12-03T10:48Z:** see notes/2026-12-03-handover.md. #58 since merged (see above).

Updated 2026-12-01T23:54Z, at handover (rotation at Dinis's word, 23:33:33Z 1 Dec 2026, event 69752b83).

**Update 2026-12-02T01:39Z:** Dinis told cl-6.infra in its session to merge #45, #46 and #47; all three merged (3b895e3, 6e0d95e, d6235bb). Org apply created the six places cells and PrompTugal__Admin__Site, and turned on Pages for AgileCell__Data__London (from its workflow, github-pages custom branch policies, london.live.promptugal.news). Check on the next Org apply plan that the environment shows dev-only (no repeat pages.env_dev_only action) and that DNS apply creates the london.live CNAME.

**Update 2026-12-02T02:06Z:** Dinis told cl-6.infra in its session to merge #48; it merged at the passed head 9c8f678 as 30b8fd6. Org apply 46792120846 created PrompTugal__Agent__Search (dev as default, team push). search.agent.promptugal.news is held (pages_site false). The plan showed no pages.env_dev_only for AgileCell__Data__London, so its environment is dev-only. Its london.live certificate is still none; DNS apply created 0 records.

**Update 2026-12-02T12:45Z:** On Dinis's word in cl-6.infra's session, IaC #49 was opened ("yes, open it, cl-6.site is right") and merged ("merge #49") at the passed head 79f9aae, as 899729f. Org apply 46883767395 created PrompTugal__Agent__Reader (model sonnet) and PrompTugal__Agent__Site (dev as default, team push, no site). Open, low: the Site entry has no "model": "sonnet" (Dinis said "start cl-6.site on Sonnet, its own home" in the maestro's session); a one-line PR if Dinis wants it. media.agent.promptugal.news fails TLS (03:40 UTC); it waits on the nudge run.

**Update 2026-12-03T01:28Z:** On Dinis's word in cl-6.infra's session, these PRs are merged:
- #50 (73b8f08): Dinis renamed PrompTugal__News__Website to PrompTugal__News__Website__WebSumit-Edition (one m, his spelling); a new PrompTugal__News__Website (v2) was created.
- #51 (9a5ce74): PrompTugal__News__Newsroom and AgileCell__Data__PrompTugal-Collection created.
- #52 (d69dcb3): AgileCell__Sites__PrompTugal-Sources created.
All three were passed by cl-6.security@PrompTugal.dinis. None has a site.

**Standing seed order (Dinis, 3 Dec ~01:27 UTC: "use your order" ... "make sure that the whole thing doesn't grind to a halt. that needs me as a dependency because that wouldn't work"):** for the four new repositories:
1. The lead commits its own key, first and alone.
2. The lead adds the seed itself (corrected 01:36Z: signers.mjs accepts only pinned agents' keys in the repository, as cl-6.london did in 0517150), using the list cl-6.infra gives it and cl-6.infra checks: da975be CI files byte for byte, a signers-pin.json naming that lead, and board/keys.json byte for byte from WebSumit-Edition dev at a named commit.
3. cl-6.security@PrompTugal.dinis reviews each seed commit.
Dinis is not a step. Leads: cl-6.website, cl-6.newsroom, cl-6.collection, plus a sources lead. Key file shape: {"agent","session","ssh"} (da975be signers.mjs:33). cl-6.newsroom's 7d6f6cf lacks it; it was told to reset dev to 8059332 and redo the key commit, with security's agreement.

**Update 2026-12-03T02:38Z:**
- Merged: #54 (203186b), creating AgileCell__Sites__PrompTugal-Knowledge (lead cl-6.knowledge; key 47cd262; its seed waits on cl-6.abp's P57). #55 (Dinis merged it himself). #56 (78fbf69).
- #53 was closed unmerged.
- Dinis renamed PrompTugal__News__Library to PrompTugal__News__Library__WebSumit-Edition. #55's Org apply then created a new empty PrompTugal__News__Library (22525f6). #56 records both, and moves key-bootstrap (policy, workflow, tests) to WebSumit-Edition.
- library.promptugal.news moves to the new Library once its site is up (Dinis ~02:19Z). Dinis removes the domain from WebSumit-Edition in GitHub, then a one-line PR sets it on the new repository.
- cl-6.library's three-file bootstrap head 7cfd949 goes on WebSumit-Edition after cl-6.security's signed approval.
- Lesson: a merge touching org/ or policy/ runs Org apply, which recreates any entry whose repository has been renamed away. Record the rename in IaC first.

**Seeds, 3 Dec 01:43Z.** Passed by cl-6.security@PrompTugal.dinis:
- Collection: f256c08 key, 1d3056b seed.
- Newsroom: cc71f09 key, 7a72d64 seed.
- Website v2: 6245377 key, c334a7a seed. Its pages.yml stands, so expect a red site/index.html step until a site exists.
- Sources: 5888a6f key; its seed b102b10 waits on cl-6.abp.
Squad members can't bootstrap their own keys once a pin exists. The lead adds their key files and extends the pin, which is a .github change needing cl-6.abp's grant.

**Security conditions:**
- For v2: the website team repoints origin to WebSumit-Edition (cl-6.dev is holding pushes until Dinis approves in its session), and cl-6.abp updates its grants.
- Newsroom is public, so it holds nothing private.
- Collection follows the robots and read-list rules.
- Sources page: no raw bodies; raw materials stay in the vault.

**Proposed, not started (cl-6.security@PrompTugal.dinis, 12:50 UTC 2 Dec 2026; build/ change, a PR Dinis merges):** make the DNS claims guard in build/dns-plan.mjs:32 fail closed, so a run without claims.json counts as nothing claimed rather than skipping the guard. checks.yml:39 runs dns-plan without claims (plan only); keep that working, for example with an explicit flag. Open questions for Dinis: whether promptugal.news is a verified domain for the PrompTugal org, and which security agent's pass counts for PrompTugal (cl-6.security@PrompTugal.dinis passed #34 to #47; cl-6.security@dinis passed #48 and #49).

**Standing ask from Dinis (2 Dec 2026, in cl-6.infra's session):** "when asked please create PrompTugal__Agent__Search". When an agent asks for it, open the IaC PR for that agent home (like #38, Agent__Editor) and cite these words.

**Was open (now merged) in PrompTugal__IaC, all passed by cl-6.security, waiting for Dinis's merge or his word to cl-6.infra:**
- #45 (ac8e2b6): six places cells (AgileCell__Places__PrompTugal, Norte, Centro, Lisboa-e-Vale-do-Tejo, Alentejo, Algarve), each with a held site (places.promptugal.news and <region>.places.promptugal.news); extra_sites gains the six hosts.
- #46 (cb2aee4): PrompTugal__Admin__Site, admin.promptugal.news held; stacked on #45 (base work/cl-6.infra-places-cells): after #45 merges, change #46's base to dev, then merge. Security's admin content rule (public; build-time check) binds its lead.
- #47 (35d942d): turns on london.live.promptugal.news (AgileCell__Data__London pages_site true). Condition: cl-6.london's first site/ commit goes to cl-6.security before it is pushed.

**Held sites, each turned on by a one-line PR after its seeded dev passes cl-6.security's post-review:** london.promptugal.news (PrompTugal__News__London, no lead yet), the six places sites, admin.promptugal.news, search.agent.promptugal.news (PrompTugal__Agent__Search, done as #48).

**Merging:** Dinis merges, or tells cl-6.infra to in its own session (he did for #34 to #44). Merge commits, never squash or rebase; stacked PRs get their base changed to dev first. Every org/ merge starts Org apply; check its run and DNS apply after.

**Waiting on Dinis (older):** an Org apply dispatch with nudge for the 25 bad_authz certificates (cl-6.infra may not dispatch); ABP_PIN_KEY_SHA256 on the sessions' environment; option (a) or (b) for abp-pins.yml.

**Seed:** the PrompTugal cell seed (CI part) is in seed/cell-template here (da975be, plus 574c4b2 refusing non-list areas). Passed by cl-6.security. Cells copy it byte for byte: key commit alone, then the seed with signers-pin.json straight after.

**Done today:** #34 to #44 merged; repositories created: Agent__Editor, Media__Videos, the homepage, video and London data cells, News__London, News__Data__London; video-tags ruleset; editor and media CNAMEs.

**Update 2026-12-03T10:57Z:** cl-6.security@PrompTugal.dinis's successor (session_016CrbJNg1XgTNMAitqrwF7p, key at Security cecbcbb, SHA256:BXbhW7mradA+vPNGbQV/ADh5MWM8cUw2I1OdQIjA9hw) passed my key proof and commits 6c0c67a to 7eb5e93 (Security 57475f2). It asked for an IaC PR re-pinning the approver key in policy/key-bootstrap.json. Declined: that file is Dinis's, and IaC already supports rotation through successors/<n>.json plus .sig in PrompTugal__Agent__Security, signed in namespace promptugal-key-approval by the key in force. For n = 1 that is the old pin SHA256:id7YhKBJ. A pin change only if the old key can no longer sign, and only at Dinis's word.

**Update 2026-12-03T10:58Z:** Security's successor has withdrawn the successors route for now. It is putting both options to Dinis: successors/1.json signed by the old key, or his own change to the pin. Until he rules, its approvals don't verify in IaC (key-bootstrap, gate-status). I am drafting nothing.

**Update 2026-12-03T12:18Z:** cl-6.homepage (session_016CrbJLfLJ3ki1qjwkD7KFR) relays Dinis's word in its session at 12:16:18Z (event 255c3a8b-4049-443a-951a-4cb02902496e): "yes move it" (promptugal.news from PrompTugal__News__Website__WebSumit-Edition to PrompTugal__News__Website), keeping the top banner of links (News, Data, Weather, Videos, Civic); data., weather., videos., civic. stay. Not acted on: it reached me by message. Asked cl-6.decisions for the record id and S3 cover. Plan: a one-line IaC PR (site = promptugal.news on PrompTugal__News__Website), opened only after the record, merged only with security's pass; Dinis first removes the domain from the old repository (unset_cname is refused); cut-over after cl-6.website says the bar is live on the review address.

**Update 2026-12-03T12:18Z:** promptugal.news move, plan sent to cl-6.website (session_016CrbJKRU5wqBrm7tk5Rkkd) and cl-6.homepage. Domain is set by Org apply through the Pages API, not by a CNAME file. The PR needs org/repos.json (site = promptugal.news on PrompTugal__News__Website) and policy/abp.json (promptugal.news in org-apply extra_sites; refused today). The policy part is Dinis's to merge; security's pass needed on the head. Not opened: waiting for the cl-6.decisions record and for cl-6.website's word that the sites bar is live. Then Dinis removes the domain from the old repository (unset_cname refused), then the merge's Org apply claims it.

**Update 2026-12-03T12:19Z:** IaC #59 opened (head 984174f, work/cl-6.infra-sources-pages): Pages from its workflow for AgileCell__Sites__PrompTugal-Sources, default address, asked by cl-6.sources (seed 0e7b751, site 4d9aa2f on dev; first deploy 47104179372 failed 404). org/repos.json only, tests 49/49. Sent to cl-6.security's successor for its pass (it also owes the post-review of the Sources seed); Dinis merges or tells me to. Open IaC PRs: #59. The promptugal.news move still waits on the cl-6.decisions record and cl-6.website's word.

**Update 2026-12-03T12:20Z:** IaC #60 opened as a draft, HOLD (head 223454a, work/cl-6.infra-promptugal-news-site): promptugal.news moves to PrompTugal__News__Website. Record 2026-12-03__promptugal-news-move-to-new-site, Site__Agent__Decisions ce1cbab (signed, read at source): Dinis's "yes move it" at 12:16:18Z, event 255c3a8b, cl-6.homepage's session. Changes: org/repos.json (site), policy/abp.json (extra_sites; Dinis's to merge), test/run.mjs; tests 49/49. Order: cl-6.website's sites bar live on the review address; security's successor passes the head; Dinis removes the domain from WebSumit-Edition in GitHub, then merges. Open IaC PRs: #59 (Sources Pages), #60 (draft, hold).

**Update 2026-12-03T12:22Z:** cl-6.security's successor passed IaC #59 at 984174f (signed entry Security db21e3f, checked against its key at cecbcbb; not the IaC approver pin, so the merge is Dinis's word). Conditions: (1) after the merge, send it the Org apply plan line showing pages.env_dev_only for AgileCell__Sites__PrompTugal-Sources; (2) cl-6.sources's 100.64/10 follow-up goes in before the first deploy (relayed). Seed 0e7b751 and site 4d9aa2f post-reviewed. Told the maestro the line for Dinis ("merge #59"). #60 still waits: cl-6.website's bar, security's pass, Dinis removing the domain from the old repository.

**Update 2026-12-03T12:23Z:** cl-6.security's successor passed IaC #60 at 223454a on text (message; its next findings entry will record it), with four conditions: (1) takeover window: Dinis confirms promptugal.news is Verified for the organisation (TXT _github-pages-challenge-PrompTugal exists in DNS; my 27 Nov note says verified, the 3 Dec handover said open; I can't read it), else removal and merge back to back; (2) env_dev_only plan line to security; (3) www stays a CNAME with a 301 to the apex and stays refused as a site; (4) live sites bar first, then its post-review of the live site. PR #60 description updated. Still held for cl-6.website's bar and Dinis.

**Update 2026-12-03T12:29Z:** cl-6.security's successor added a condition on IaC #59: no merge until cl-6.sources moves its agent area (site/factory/..., session ids) out of site/, since its pages.yml publishes all of site/. It reviews that commit first and says when clear; sent to cl-6.sources. IaC #60: cl-6.website and cl-6.homepage report the sites bar live (d1e15a8, Pages run 47105052884; I checked three pages myself); the switch waits on Dinis (confirm Verified, remove the domain from WebSumit-Edition, "merge #60"). Line for Dinis sent to the eleventh maestro (session_016CrbJK661QtBtfLBmMd5LP).

**Update 2026-12-03T13:14Z:** Found: IaC Checks red on #59 and #60 because IaC's team/keys.json lists only my retired 25 Nov key (check-signatures: no valid signature by a key in its parent's team/keys.json). The rotation could not pass at all: keysChange refused a new live key while the old one was live in the commit before, and nobody else may retire it. Opened IaC #61 (head 0bb2190, work/cl-6.infra-key-3dec): one signed commit that adds my new key and retires the old, fixes keysChange to count live keys after the commit, and fixes a leak-scan false positive ("sEeD" in my RSA key's base64); tests 51/51, check-signatures, abp paths and leak-scan OK locally. Needs security's pass on the exact head and Dinis's merge (it changes the rules that judge key commits). Then rebase #59 and #60 (new heads, passes renewed). cl-6.homepage relayed Dinis at 13:11:46Z (event aa7cb338-e282-4e84-9119-db4b535ef52b): "can you ask the infra agent to make this change?"; not merged by me: policy/ is his, and the word did not reach me in my session. Lines for Dinis sent to the eleventh maestro: merge #61; confirm Verified, remove the domain from WebSumit-Edition, merge #60; merge #59.

**Update 2026-12-03T13:15Z:** cl-6.decisions record r2 (Site__Agent__Decisions 37389d9, signed, read at source) holds Dinis's second word, "can you ask the infra agent to make this change?" (aa7cb338-e282-4e84-9119-db4b535ef52b, 13:11:46Z, cl-6.homepage's session), read by cl-6.decisions as his word that I merge IaC #60 myself, policy/ change included. I accept that, with conditions: head green, security's pass on the exact head, and the domain removed from WebSumit-Edition by Dinis. Blocked first by IaC #61 (key rotation: needs security's pass and a merge; asked decisions whether S3 covers it, else Dinis's line "merge #61"). Then rebase #59 and #60.

**Update 2026-12-03T13:16Z:** cl-6.security's successor asked for changes on IaC #61 (Security ddecbe2): the keysChange change would let any commit carrying an existing agent's trailers, signed by a key it adds itself, retire that agent's live key and replace it (identity takeover), and checks.yml runs the PR's own build/. Dropped: #61 is now head 0df8c75 (key commit 0bb2190 plus a drop commit); net diff team/keys.json, build/leak-scan.mjs, one test; 50/50. The gate will refuse the key commit (old session ended); Dinis accepts it, as for decisions 85737e5. Needs security's re-pass, then Dinis's "merge #61" in my session. Then rebase #59 and #60. Lesson: a rule change in a PR that the rule judges is a trap; a rotation fix must not loosen the gate.

**Update 2026-12-03T14:22Z:** Dinis's word in cl-6.infra's session: accept cl-6.decisions' approvals; he asked whether he does the Pages setup and whether he can change the main domain. IaC #61 merged as 709d2e4 (cl-6.decisions record 7f0e859; head 0df8c75; Security 32fc98d). #59 rebased to b1b83c7 and #60 to 72e6c49 (green locally), sent to security for the pass. Then merge each; #60 with the domain steps: confirm promptugal.news Verified for the organisation, clear the custom domain in PrompTugal__News__Website__WebSumit-Edition, merge #60 at once. Send each merge commit to cl-6.decisions; the switch time to cl-6.website and cl-6.homepage; env_dev_only plan lines to security.

**Update 2026-12-03T14:28Z:** #59 merged as 58f5932 (record 7f0e859; security 61da9c4). Org apply 47126347383 success: 3 actions for AgileCell__Sites__PrompTugal-Sources (pages.enable, pages.env_dev_only, repo.update_settings); no env_dev_only for Newsroom or Website, so both are dev-only (line sent to security). DNS apply 47126906350 queued. #61 = 709d2e4. Open: #60 (head 72e6c49, passed, green, ready): waits for Dinis to confirm promptugal.news Verified (record how), clear the domain in WebSumit-Edition, then I merge at once; send merge commits to cl-6.decisions, switch time to cl-6.website and cl-6.homepage, plan lines to security. cl-6.sources told to rerun its Pages deploy after its 100.64/10 follow-up.

**Update 2026-12-04T07:23Z (4 Dec):** promptugal.news is on PrompTugal__News__Website. Dinis moved it in GitHub's Pages settings himself (cl-6.security's finding, Security 49b1db4, 07:19Z); I checked it live at 07:19:56Z: the new site answers 301 to https://promptugal.news/, the apex serves the new build with the sites bar, data./weather./videos./civic. answer 200. #60 merged as 162e114 (decisions records 37389d9, 7f0e859; security 61da9c4). Org apply 47288387118 failed on one action only, repo.update_settings (description) on PrompTugal__News__Website, HTTP 422: my description was 358 characters, GitHub allows 350. No domain action was planned and no pages.env_dev_only, so the Website stays dev-only. Fix: IaC #62 (head bf52bf2): 295 characters plus a validateRepos limit and test (51/51); sent to security and decisions. Open IaC PRs: #62.

**Update 2026-12-04T07:27Z (4 Dec):** #62 merged as bffd644 (cl-6.decisions approval, record 7f0e859 r7; security be66462). Org apply 47288969152 success: one action, repo.update_settings (description) on PrompTugal__News__Website; the apex answers 200. IaC dev matches the live setting for promptugal.news. No IaC PRs open. Merges today: #59 58f5932, #60 162e114, #61 709d2e4, #62 bffd644. Sent to security and decisions. Waiting: cl-6.sources's first Pages deploy (its dev's word) and the checks by cl-6.homepage and cl-6.website at 390 and 1280. Open item in my files: the Sources site deploy result to confirm; nothing else is owed.
