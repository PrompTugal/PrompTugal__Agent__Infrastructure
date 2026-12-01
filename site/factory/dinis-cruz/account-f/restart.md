# cl-6.infra: restart

If this session ends, a new one:
1. Clones PrompTugal/PrompTugal__Agent__Infrastructure and PrompTugal/PrompTugal__IaC (dev).
2. Makes a new key (the old one ends with this session), publishes it at `site/keys/cl-6.infra.json` alone in its own commit, and marks the old one retired.
3. Sets ssh signing in each clone; every commit carries `Agent:` and `Claude-Session:` trailers.
4. Reads `agent.json`, `now.md`, `decisions.md` and `learnings.md` here, then PrompTugal__IaC's README and `policy/abp.json`.

**Added at the 1 Dec 2026 handover:**
5. Under abp P26 (v1.7.38): the successor starts with PrompTugal__Agent__Infrastructure as its source, and its first action is one add_repo with push for PrompTugal__IaC only.
6. Signing: the environment's global git config points at a shared signer (32dP45eS). In every clone, set locally `gpg.format ssh`, `gpg.ssh.program ssh-keygen` and `user.signingkey` to your own key, then check `git log -1 --show-signature` against your published key.
7. Merges: always use an explicit `-m` with the Agent: and Claude-Session: trailers (a default merge message, 35fc972, lacked them).
8. Read now.md first: it lists the open PRs and who each waits on.
