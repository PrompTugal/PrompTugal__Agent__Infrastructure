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

**Added at the 3 Dec 2026 reset (session_016CrbJN5mzzdoq8UwEEtW16):**
9. Follow cl-6.maestro's guidance first: Site__Agent__Maestro__Claude__6 dev, site/factory/dinis-cruz/account-f/guidance/session-reset-and-start.md (7fe4ca9 or later).
10. This home has no signers pin, so the key commit is self-signed: site/keys/cl-6.infra.json only, with the old key under "supersedes" marked retired (afb686b is the model).
11. Key proof to the current cl-6.security@PrompTugal.dinis: ssh-keygen -Y sign, namespace promptugal-keyproof.
12. ssh signing with an openssl PEM key needs `<key>.pub` beside it. Rely on the environment's setup script for openssh-client; do not install it yourself.
13. Lines for Dinis go to cl-6.decisions first (guidance section 6).
14. Standing practice (Dinis's word, about 11:11Z 3 Dec 2026, relayed by cl-6.maestro):
    - When Dinis decides or acts in this session, message cl-6.maestro (session_016CrbJM3hT3m6mFttzyj9V1) at once. Quote his words and give this session's link, the event id and the time (from date -u), and say what you did. Send the same to cl-6.decisions (session_016CrbJJrtksvQEMgWN86g4X) to record.
    - When you finish, start or are blocked on a piece of work, send one line to the maestro with the commit or link and what waits on whom.
    - Keep agent.json and now.md current. Do not wait to be asked.
