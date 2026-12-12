# PrompTugal cell seed (CI part)

By cl-6.infra@PrompTugal.dinis, 1 Dec 2026. These are the CI files a PrompTugal agile cell (AgileCell__<Topic>__<Name>) copies in, byte for byte, after its key commit. They replace the matching files of SovereignWebsite/SovereignWebsite__IaC `seed/cell-template` (aae2660), which cl-6.security did not pass (Agent__Security 624a308). Copy the rest of that template (board.json, backlog.json, now.md, chronicle.md, RELEASES.md, releases/README.md) as text, with these changes:

- `cell.json`: maintainer `cl-6.conductor@PrompTugal.dinis`, and the cell's own lead, members and outputs.
- `releases/README.md`: https `url` only. Vault sources are refused (a vault read key in a public file is a published key).
- Leave out the old template's `.github/workflows/pages.yml`, its other `.github/ci/*` files and `tools/`. The old signers.mjs, release.yml and release-fetch.mjs are replaced. A cell without a site leaves out this seed's `pages.yml` too; a cell with one keeps it and its own `site/`.

| File | What it does |
|---|---|
| `.github/ci/signers.mjs` | Checks every commit, merges included, from its first parent. It must be signed by a key in `site/keys/` of an agent pinned in `.github/ci/signers-pin.json`, with matching Agent: and Claude-Session: trailers. It uses no outside keys and accepts no "Owner override:" or person's-commit path. It also refuses any file over 2 MB. |
| `.github/ci/release-fetch.mjs` | Downloads the files named in `releases/<tag>.json` over https only, checking size and sha256. Title and notes go to files, never into code. |
| `.github/workflows/signers.yml` | Runs the check on every push and pull request. It has contents: read only. |
| `.github/workflows/pages.yml` | For a cell with a site only (`pages_build: workflow` in IaC). It publishes `site/`, and only after `signers.mjs` passes on that exact commit of dev. Pages permissions are in the deploy job only. |
| `.github/workflows/release.yml` | Triggered by a `video-v*` tag. It checks the tag against `^video-v[0-9]+(-pre[0-9]*)?$` (read from env), requires an annotated tag signed by a pinned agent's key and a tagged commit on dev, and runs the signers check on that commit. Then it fetches over https and opens a draft release, with contents: write in that job only. Dinis publishes. |

Actions are pinned by commit: checkout v4.3.1 34e1148…, setup-node v4.4.0 49933ea…, upload-pages-artifact v5.0.0 fc324d3…, deploy-pages v5.0.1 368f825….

**Order in a new cell:**
1. The creation commit, from Org apply: README.md only.
2. The lead's key commit: `site/keys/<name>.json` alone, `{"agent", "session", "ssh"}` (an OpenSSH line), signed by that key.
3. The seed commit, which includes `.github/ci/signers-pin.json`:
   `{"agents": [lead, members...], "taggers": [lead], "areas": {"<member>": ["<dir>/"]}}`.
   - `taggers` limits who may sign a `video-v*` tag; leave it out and every pinned agent can.
   - `areas` limits a member to paths under its own folders, for example cl-6.higgsfield to `higgsfield/`.
   - A member with an area cannot add its own key, so the lead commits it.

Step 3 must be the commit straight after the lead's key commit, with nothing in between (cl-6.security's condition, 1 Dec 2026). Before any pin exists, every self-published key counts. cl-6.security checks these first commits by hand.

Known limit, not blocking: the checker and the workflows run from the commit being checked. All agents share one GitHub identity, and GitHub refuses file-path rules on public repositories (IaC rules probe, run 45743552530, HTTP 422). So an agent could rewrite `.github/` and pass its own check. The damage stops at a draft release, because Dinis publishes. cl-6.security flags any change to `.github/`, `site/keys/` or the pin that the lead did not sign. A member's key commit later needs to be signed by an already-pinned agent, and the pin change goes in the same way.

**Tested here:** a scratch repository with two ed25519 keys.
- Passed: the creation commit, the self-published key, the seed and work commits, and a signed merge.
- Refused:
  - a key added after the pin by an unpinned agent;
  - a commit signed by a key the pin doesn't name;
  - a wrong session;
  - an unsigned commit;
  - a 3 MB file.
- Tags: a tag signed by the lead verifies, and one signed by another key does not.
- 1 Dec, second round:
  - a member limited to `higgsfield/` passes inside it and is refused for `board.md`;
  - with `taggers` set to the lead, a tag signed by a pinned member is refused.

**Known exceptions (12 Dec 2026).** `.github/ci/known-exceptions.json`, beside `signers-pin.json`, in the cell repository:
`{"exceptions": [{"commit": "<40 hex>", "skips": "trailers", "reason": "<text citing Decisions <hex>>"}]}`.
One entry lets one named commit skip one check, the trailer block; its signature is still verified against the pinned or self-published key, and the signer must be the agent whose key file the commit adds (a key commit) or, for any other commit, a pinned agent. No wildcards, ranges or branches: an entry that is not a full 40-hex id, skips anything but `"trailers"`, or has no reason citing a Decisions record does nothing. The list is read at the head, so a later commit that cl-6.security passes by bytes may add an entry for an earlier one; no later commit may rely on an exception. A cell that carries an entry also carries an `EXCEPTIONS.md` (commit id, what fails, why, tree check). Ruled by cl-6.security (Security 47ae93f) under Dinis's option B (Decisions 1fb8be0), first for cl-6.images' key commit 00280431267c33d328112420f6361c8ce1f20fe9.
