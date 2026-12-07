# pqc-readiness

An agent skill that finds where a repository uses cryptography, measures each algorithm against
NSA's post-quantum advisory and CNSA 2.0, and turns the result into a report, a transition plan,
or verified fixes. It ships a scanner that needs only the Python standard library, with a CI gate
that blocks new quantum-vulnerable cryptography without blocking the debt a repository already has.

## Why now

In December 2026, NSA published the Cybersecurity Advisory "Immediate Actions to Push Toward
Post-Quantum" (PP-26-4956, version 1.0). It orders six actions. The first is an inventory of where
cryptography is used: TLS, IPsec, SSH, PKI and certificates, code signing, Wi-Fi, and identity
credentials. Then come TLS 1.3, post-quantum certificate authorities and roots of trust, new
certificates and code signing, software and firmware updates, and containment for what cannot
change yet. The advisory is written for National Security Systems and sets no dates. Its order of
work still fits any team.

A repository can answer most of the first action for itself and supply inputs for the rest. That
is the job of this skill. Traffic recorded today can be decrypted once a large quantum computer
exists, so the plans it writes put key exchange that protects long-lived data first.

## What you get

- **An inventory.** The scanner covers TLS, SSH, IPsec and VPN, Wi-Fi, PKI tooling, signing steps,
  and tokens, and crypto APIs in JavaScript and TypeScript, Python, Go, Java and Kotlin, C#, Rust,
  Ruby, PHP, and C and C++. It parses committed certificates and checks runtimes, base images, and
  crypto libraries against the versions that add post-quantum support. Each finding has a
  `path:line`, a status (`fix-now`, `replace`, `interim`, `pqc`, `cnsa2`,
  `symmetric-review`, `unknown`, or `practice`), and a priority from P1 to P4.
- **A readiness report.** The state of each of the six advisory actions, the four practice areas
  below, a short ranked list of actions, and a section on what the repository cannot show.
- **A transition plan.** Ordered work items with dependencies, rollback steps, and owners, a
  mitigation register for what cannot change now, and questions for vendors.
- **Verified fixes.** Changes that are safe to make inside the repository, each proved by a re-scan.
- **A CI gate.** `pqc-scan --gate` fails a change that adds fix-now cryptography.

## Install

You need Python 3.9 or later, and `git` for the CI gate. Certificate parsing and the live TLS probe
also use the local `openssl`. The post-quantum probe checks need OpenSSL 3.5 or later.

### Claude Code

```
/plugin marketplace add aos-engineer/pqc-readiness
/plugin install pqc-readiness@pqc-readiness
```

From a shell, run the same two steps as `claude plugin marketplace add aos-engineer/pqc-readiness`
and `claude plugin install pqc-readiness@pqc-readiness`. The skill runs as
`/pqc-readiness:pqc-readiness`, and Claude also loads it when you ask about post-quantum readiness.

### Codex, Cursor, and other agents

```
npx skills add aos-engineer/pqc-readiness
```

The [skills CLI](https://github.com/vercel-labs/skills) asks which agents to install for. Add
`-a codex` to install for Codex in `.agents/skills/`, and `-g` to install for your user instead of
the current project. The skill folder includes `agents/openai.yaml`, which gives Codex a display
name and a default prompt.

### By hand

Copy `skills/pqc-readiness/` into your agent's skills directory, such as `~/.claude/skills/` or
`~/.agents/skills/`.

## Use it

The skill has three modes, and each one includes the modes before it.

| Mode | Ask for it like this | Writes |
|---|---|---|
| report (default) | "Where does this repo use RSA or ECC, and what does the NSA post-quantum advisory want us to change?" | `pqc/` only |
| plan-transition | "Write a post-quantum transition plan for this repo. The billing service is vendor code we cannot change." | `pqc/` only |
| implement | "Make the post-quantum fixes that are safe in this repo. Keep TLS 1.2 for partners for now." | Product files and `pqc/CHANGES.md` |

Options for any mode: `--profile nss` for systems bound to CNSA, `--path SUB` to scope a monorepo,
`--out DIR` for the output directory, and `--probe HOST[:PORT]` to check a live endpoint you own.

Report and plan modes never change product files. Implement mode makes the changes that are safe
inside the repository and asks before a change that can break a peer it does not control. It never
rotates keys, reissues certificates, or deploys.

## The four practice areas

The advisory says what to change. These four practices decide whether a team can find it, change
it safely, and change it again. Every report rates each one from evidence.

- **Inventory.** How complete the scan is, what stayed unknown, and whether it runs in CI.
- **Vaults and libraries.** Where each key lives (the repository, a host file, a secret manager, a
  KMS, or an HSM) and whether any cryptographic code was written by hand.
- **Hybrid.** Which channels already use hybrid post-quantum key exchange such as
  X25519MLKEM768, which can turn it on now, and which need an upgrade first.
- **Crypto agility.** Whether algorithms are configuration, whether stored data names its
  algorithm, and whether field sizes, pins, or boot keys assume today's key sizes.

## CI gate

`pqc-scan --gate` exits 2 when a change adds a fix-now (P1) finding and exits 0 when it leaves the
existing debt where it was. A repository with P1 findings today can turn it on today.

The gate scans the working tree. Then it copies the tree at the merge base of `HEAD` with the first
of `origin/HEAD`, `origin/main`, `origin/master`, `main`, or `master` to a temporary
directory outside the repository with `git archive`, and scans that copy. A finding is new when
its id is missing from that baseline. Commits, uncommitted edits, and untracked files all count.
With no git repository, no commit, or no base branch, the baseline is empty, every finding is new,
and the last line names the case.

The output is one line per new blocking finding and a last line with the verdict:

```
PQC-f1317b8e app/client.py:5 certificate or host key verification disabled fix-now
pqc-scan gate: FAIL (1 new P1 finding since origin/main 9c2e41a)
```

The gate writes nothing in the repository unless you pass `--out`. Findings that
`pqc/triage.json` marks `accepted-risk`, `false-positive`, or `out-of-scope` do not fail it.
`--since REF` compares with `REF` itself instead of a merge base, and `--fail-on P2` makes the
gate stricter.

A GitHub Actions job for pull requests:

```yaml
name: pqc-gate
on: pull_request
permissions:
  contents: read
jobs:
  pqc-gate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          fetch-depth: 0 # the gate needs the merge base with the base branch
          persist-credentials: false
      - name: Fetch pqc-scan
        run: git clone --depth 1 https://github.com/aos-engineer/pqc-readiness "$RUNNER_TEMP/pqc-readiness"
      - name: Block new fix-now cryptography
        run: python3 "$RUNNER_TEMP/pqc-readiness/skills/pqc-readiness/scripts/pqc-scan" --gate
```

Clone into `$RUNNER_TEMP` so the gate does not scan its own copy. To keep results stable, clone a
commit you have reviewed instead of the default branch. If the base branch is not `main` or
`master`, add `--since "origin/$GITHUB_BASE_REF"`.

### Exit codes

| Code | Meaning |
|---|---|
| 0 | No blocking finding, and triage is valid |
| 1 | Setup error: not a directory, an unreadable baseline or triage file, a `--since` ref that does not resolve, or a failed `git archive` |
| 2 | `--fail-on` or `--gate` found a blocking finding |
| 3 | `triage.json` has errors, listed in the output |
| 4 | A file under `--out` repeats a key or secret value found in the repository |

## Run the scanner yourself

```
python3 skills/pqc-readiness/scripts/crypto_inventory.py . --out pqc
```

This writes `inventory.json`, `inventory.csv`, and `components.csv` and prints a summary. `--help`
lists the flags. `scripts/tls_probe.py HOST[:PORT]` checks which protocol versions and
post-quantum groups a live endpoint accepts. Run it only against endpoints you own or are
authorized to test.

## How secrets are handled

- The scanner never copies a value. It lists `.env` files without opening them, and it never
  matches or prints a line inside a PEM block, so a committed private key appears by its header
  line only. Evidence snippets have long encoded strings replaced with `[redacted]`.
- After it writes, the scanner checks every file under the output directory for values it found
  in the repository. If a report quotes a key, or a saved patch repeats one on a removed line, it
  exits 4 and names the file.
- For each finding, the gate prints only its id, path, line, algorithm name, and status.
- The skill tells the agent not to open `.env` files or read private key bodies.
- An inventory is a map of a system's weakest cryptography. In a public repository, keep `pqc/`
  out of commits or write the inventory outside the tree with `--out`.

## Limits

- The scan is static. Deployed certificates, runtime defaults, appliances, managed services, and
  configuration outside the repository are not visible, so a clean scan does not mean a clean
  system. Every report has a section on what the repository cannot show.
- Scanner hits are candidates. The skill has the agent read the code around each P1 and P2 finding
  and record the decision in `pqc/triage.json`.
- The gate compares findings, not lines. A finding's id is its path, surface, algorithm, and
  parameter. A second use of an algorithm that a file already has is not new, and moving a file
  makes its findings new.
- Files marked `export-ignore` in `.gitattributes` are missing from the baseline, so their
  findings always count as new.
- A copy of this skill in the repository (a `SKILL.md` named `pqc-readiness` beside
  `scripts/crypto_inventory.py`) is not scanned, since its detection tables name weak algorithms on
  purpose. The summary, the gate, and `not_scanned.skill_copies` name each skipped copy.
- The gate scans the tree twice, so it takes a little over twice as long as one scan.
- Which release supports which post-quantum algorithm changes often. The skill tells the agent to
  check vendor release notes for the version in the repository, and to write "unverified" when it
  cannot.

## Test

```
PYTHONDONTWRITEBYTECODE=1 python3 skills/pqc-readiness/scripts/test_scripts.py
```

The self-test builds a synthetic repository with known cryptography, runs the scanner, and drives
the gate through git repositories it creates. CI runs it on Python 3.9 and the latest 3.x.

## License

MIT. See [LICENSE](LICENSE).
