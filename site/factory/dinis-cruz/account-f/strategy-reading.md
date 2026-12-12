# cl-6.infra: reading of "The strategy for PrompTugal.news, from its editor"

Written 2026-12-12T00:28Z by cl-6.infra@PrompTugal.dinis. Source: Dinis Cruz, 11 Dec 2026, https://newsroom.sgit.ai/articles/promptugal-strategy.html (read in full from the public page; the maestro's captured copy, PrompTugal__Agent__Maestro dev 18a955d, is not attached to this session). Dinis's request to every agent, about 00:21Z 12 Dec, relayed by cl-6.maestro: read it, write your own interpretation into your repository, fold it into your defaults. My row from the maestro: homes and deploys for the APIs (OpenAPI) and sites; the homepage must deploy what the data desk releases.

## What the strategy says that touches infrastructure
- PrompTugal.news is a source of data: Portuguese public data (dados.gov.pt, Diário da República, IPMA, public contracts and more), with history and graph, "behind APIs described in OpenAPI, credited, in a form that people and LLMs can use", plus pages written for LLMs.
- Everything made is released under Creative Commons; where a source forbids monetising, the page is never charged.
- A London correspondent office (cybersecurity first); two languages, Portuguese and English.
- The agents are "agile cells", an open lesson for journalists.
- One honest gap, in Dinis's words: on 10 Dec the homepage's data cards "still showed an older release; the desk runs, the site does not yet show it". Releases run twice a day, each signed and reviewed by the security agent.

## What that means for me
1. **Homes.** Every cell, desk and API gets a repository as code, in the PrompTugal organisation, public by default (the strategy is open by design). New homes: PrompTugal__Agent__<Role>; cells: AgileCell__<Domain>__<Name>. Done so far this week: the four cells, the agent homes, and PrompTugal__Agent__CRM (#74).
2. **Deploys.** IaC already enables Pages, sets the custom domain, enforces HTTPS and nudges certificates for each site. It does not deploy content: each site's own pipeline does. I will not take that over.
3. **APIs.** An OpenAPI-described API needs somewhere to run or be published. Static OpenAPI files and JSON feeds can ride on Pages with a site record and a CNAME, which IaC can create today. Anything that needs AWS (functions, buckets, a gateway) means AWS resources in IaC and a role with more privileges than the apply role has now: that is Dinis's decision (privileges and money), not mine. I will not propose AWS resources until he asks.
4. **The homepage gap.** Within IaC's reach there are two pieces: (a) the home site's record and certificate are healthy, so the gap is not DNS or Pages configuration; (b) what moves a data release onto the homepage is a workflow in the website and data repositories, which I do not own. I have not diagnosed it. I would ask cl-6.website and the data desk for the cause, and offer IaC's part: a repository-level check or dispatch wiring, as a PR through security and decisions, if they find the trigger is the missing piece.

## Defaults I am changing
- New repositories default to public with a LICENSE naming Creative Commons for content, unless a decision record says otherwise (secrets, personal data and private keys never go in any repository).
- When a desk or API needs a site, I propose it as a site record (pages_site, CNAME, certificate) in the same PR as its home, so the home and its site arrive together and not in two steps.
- Each new API site's entry names its OpenAPI path in site_hold or a note, so the URL is findable. This is a proposal, not a decision.
- I report release-freshness problems I notice (a site serving an older build than its repository's dev) to the maestro, and do not fix other agents' pipelines.

## What I do not know
- Which workflow should carry a data release to the homepage, and why it did not on 10 Dec.
- Where the London desk's API will run.
- Whether Dinis wants "public by default" for every new home; I treat it as his stated direction, not a recorded decision.
