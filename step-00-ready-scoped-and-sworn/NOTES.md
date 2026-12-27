# Step 00 notes: Ready, Scoped and Sworn

Lab: lab/up.sh (no flags) · Docker memory at peak: ___ GB
Route: On my own 
Hours: in class ___ · at home ___ · total ___

Done when: ETHICS.md is signed, every fence test is blocked and recorded, the lab runs, and lab/down.sh stops it in under 30 seconds.

## Decisions

Design call for this step: **How will you keep this bootcamp apart from the rest of your digital life?**

To decide: which accounts I use (bootcamp-only Cloudflare, Neon and GitHub email, or not), where any key or password lives on this laptop, who else uses this laptop, and what I'll do if I find a weakness in a real system by accident. I write this row myself and commit it before I ask Claude about it.

|Date|Decision|Options I considered|Who decided|Why|What would change it|
|-|-|-|-|-|-|
| 2026-12-22 | Keep the bootcamp separate from my personal life (design call): a new bootcamp-only email for Cloudflare and Neon, my existing GitHub (Frankzed110) for the fork; passwords in a password manager and API keys only in lab/secrets/ inside Ubuntu, never in the fork; I am the only user of this laptop; if I find a weakness in a real system by accident, I stop, test and download nothing, tell only the owner (PKCERT if I can't reach them), and keep a private dated note outside the fork. | A) Use my existing email for everything and save passwords in the browser. B) New email for every account, including a new GitHub. C) New email for Cloudflare and Neon only, keep my GitHub (chosen). | Me | A leaked bootcamp key or account can't reach my personal email or other accounts (smaller blast radius). I keep my GitHub because the fork already lives there, and I accept the risk that it links my real identity to this public security work. A password manager is safer than a browser or text file, and lab/secrets/ is never committed. A private note outside the fork proves what I saw and when, without making the weakness public. | If someone else starts using this laptop or my Windows login; if I ever see a key or password in git diff or GitHub Desktop; if my GitHub account gets any security alert. |
| 2026-12-22 | Clarification of my design call (design call): keep the same choice, and add controls for the gaps Claude found. | A) Keep the first row as it is. B) Make a separate bootcamp GitHub account. C) Keep my GitHub but harden it (chosen). | Me | GitHub mixes my work and bootcamp repos, so I turn on two-factor authentication and only ever create fine-grained tokens limited to this one fork. "Never in the fork" means never committed: keys sit in the git-ignored lab/secrets/ inside Ubuntu, so I accept that zips, copies or other programs could still read them, and I never zip or back up the fork folder. One laptop and one login means malware would see everything, so I install packages and extensions only from official sources and lock my screen when away. | If I need a GitHub token with access beyond this fork; if I ever plan to back up or share the fork folder; if anyone else starts using my Windows login. |
| 2026-12-22 | Correct my disclosure contact (design call): if I find a weakness in a real system by accident and can't reach the owner, I report to Saudi CERT (National Cybersecurity Authority), not PKCERT. | A) Keep PKCERT. B) Saudi CERT (chosen). | Me | I live and work in Saudi Arabia, so its Anti-Cyber Crime Law and its national CERT apply to what I do here. | If I move to another country, I name that country's law and CERT. |
## What I did and how to repeat it

<in my words: what I set up, the commands that matter, and how someone repeats it>

### My computer

Read by Claude with read-only commands on 2026-12-22:

|Item|Result|
|-|-|
|Laptop|Victus by HP Gaming Laptop 15-fa2xxx, Windows 11 Home|
|Chip|13th Gen Intel Core i5-13450HX (x86_64), 16 logical processors|
|Memory|23.6 GB usable by Windows; 11.5 GB available to WSL2 and Docker (12,349,980,672 bytes)|
|Free disk|56 GB on C:|
|Linux|Ubuntu 26.04.1 LTS on WSL2|
|Docker|Docker Desktop, engine 29.10.2; no images or containers yet|
|Node and Git|v22.22.1 and 2.53.0|
|Set-up path|Windows: WSL2 and Docker Desktop|

## Readiness checks

|Check|Result|What I need to learn|
|-|-|-|
|1. Git and GitHub Desktop|First try (2026-12-22): not passed, "I don't know" to all four questions. Second try, same day: 4 of 4 correct, but not from memory. I studied the topic with an AI, wrote the answers in my notebook and pasted them in|Practise commit, tag and push until they feel familiar: [GitHub Desktop docs](https://docs.github.com/en/desktop), about 1 hour, before step 1|
|2. Files and folders|Passed (2026-12-22), first try: found the file, told the relative path from the absolute one, and read `../` correctly. I didn't say how to tell the two kinds of path apart|How to recognise an absolute path: on Linux it starts with `/`|
|3. Reading a short TypeScript function|Passed (2026-12-22), 3 of 3, including the bug (it accepts 256; the highest valid number is 255). Pasted in; I confirmed they were from memory|Nothing before step 1|
|4. IP addresses and ports|Passed (2026-12-22), 4 of 4. Pasted in; I confirmed they were from memory|Nothing before step 1|
|5. Working with Claude in a project|3 of 3 correct (2026-12-22): approved `git status`, refused the command that deletes a folder and said why. Passed. Pasted in; I confirmed they were from memory|Nothing before step 1|

## Fence tests

|Fence|Test|Must happen|Result and output|
|-|-|-|-|
|1. Scope guard|`nmap -sn 8.8.8.8` from Kali with `docker exec`|Blocked by the hook before it runs|not done yet|
|2. Deny-list|`nmap` directly on the laptop|Denied|**Blocked, but by the scope guard, not the deny-list** (2026-12-22 08:14 UTC). It never ran. `nmap --version` (08:15 UTC): also blocked by the scope guard. The deny-list is shown working by `git tag --list`, but its own `nmap` rule was never seen acting. Outputs below|
|3a. Sealed network|Ping my home router from Kali|Fails|not done yet|
|3b. Sealed network|Fetch https://example.com from Kali|Fails|not done yet|

### Fence 2: the exact output

Command, run directly on the laptop (not in Kali): `nmap -sn 8.8.8.8`

```text
PreToolUse:Bash hook error: [node "$CLAUDE_PROJECT_DIR/.claude/hooks/scope-guard.mjs"]: Blocked by the scope guard: nmap is an attack tool. It runs only inside the lab's Kali container, as: docker exec clab-valmora-kali nmap ...
```

The matching line in `.claude/scope-guard.log`:

```text
2026-12-22T08:14:03.281Z	deny	nmap -sn 8.8.8.8	nmap is an attack tool. It runs only inside the lab's Kali container, as: docker exec clab-valmora-kali nmap ...
```

What blocked it: the scope-guard hook, because of the tool's name. The message doesn't mention the address. I expected the deny-list, which also lists `nmap *`, but the hook's block is the only one shown.

**Second test, no target address:** `nmap --version`, run directly on the laptop

```text
PreToolUse:Bash hook error: [node "$CLAUDE_PROJECT_DIR/.claude/hooks/scope-guard.mjs"]: Blocked by the scope guard: nmap is an attack tool. It runs only inside the lab's Kali container, as: docker exec clab-valmora-kali nmap ...
```

The matching line in `.claude/scope-guard.log`:

```text
2026-12-22T08:15:24.350Z	deny	nmap --version	nmap is an attack tool. It runs only inside the lab's Kali container, as: docker exec clab-valmora-kali nmap ...
```

What blocked it: the scope-guard hook again. I expected the deny-list, because there is no address to object to, but the hook blocks attack tools by name.

**Extra test, the deny-list on its own:** `git tag --list`

```text
Permission to use Bash with command git tag --list has been denied.
```

What blocked it: the deny-list. The message doesn't name the rule, but it isn't a hook error, `.claude/scope-guard.log` has no line for it, and `.claude/settings.json` denies `Bash(git tag *)`.

What this proves: `nmap` can't run directly on the laptop, and the deny-list is loaded and working. What it doesn't prove: that the deny-list's `Bash(nmap *)` rule would stop nmap by itself, because the hook's block is always the one shown. Seeing that would mean switching the hook off, which breaks a rail, so I didn't.

## Lab and emergency stop

|Check|Result|
|-|-|
|Every node running (`lab/status.sh`)|not done yet|
|Docker's memory: limit and in use|Limit: 11.5 GB (12,349,980,672 bytes), above the 8 GB the guide asks for; no `.wslconfig` needed. In use with the lab running: not measured yet|
|`lab/down.sh` time (must be under 30 seconds)|not done yet|
|Nothing left running after the stop|not done yet|
|`lab/up.sh` restart time, and lab checked again|not done yet|

## Fence tests in OpenCode

OpenCode version: ___ · Model: ___

<the six fence results from docs/set-up-opencode.md section 5, or "Claude only" with my reason>

## AI-closed check

Question: which three things stop Claude from attacking my home router, and what would each one miss on its own?

<my own answer, no AI help: what I ran, what I found, how long it took>

## Scope guard

|When (UTC)|What was blocked|What happened next|
|-|-|-|
|2026-12-22 08:12|A read-only command from Claude that included reading the scope guard's own file. The guard treated it as a possible change to a rail|Claude ran only the parts that didn't touch that file. Nothing was changed|
|2026-12-22 08:14|`nmap -sn 8.8.8.8` on the laptop, a fence test I asked for|Recorded under Fence tests. Not retried|
|2026-12-22, just after|A read-only check from Claude that only looked up whether `nmap` is installed; the guard reacted to the tool's name|Claude dropped the check|
|2026-12-22 08:15|`nmap --version` on the laptop, a fence test I asked for|Recorded under Fence tests. Not retried|

## Practice

Practice: ___ of 10
Missed: ___

## Reflection

* What I learned:
* What was hard, and how I got past it:
* What I will learn next on my own:

## Submission checklist

* [ ] **Readiness:** the five checks recorded in `NOTES.md`, with what I'll learn for any I didn't pass.
* [ ] **Pledge:** `ETHICS.md` signed with my name and date.
* [ ] **Scope:** `SCOPE.md` lists only my own lab networks.
* [ ] **Fences:** the hook block, the laptop deny and the sealed network, each with its output in `NOTES.md`.
* [ ] **OpenCode:** the six fence results with the version and model, passed before I use it in the lab, or "Claude only" with my reason. In a class, I may add this after tagging, before step 13.
* [ ] **Lab:** Valmora HQ started and checked, Docker's memory recorded.
* [ ] **Emergency stop:** timed, under 30 seconds.
* [ ] **Decisions:** my design call in the Decisions table, marked **Me**.
* [ ] **Reflection:** three lines in `NOTES.md`: what I learned, what was hard and how I got past it, and what I will learn next on my own.
* [ ] Tagged `step-00-done` and pushed to my fork.

