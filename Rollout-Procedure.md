<!-- obsidian --><h1 data-heading="Tier0 ARAX Rollout Procedure">Tier0 ARAX Rollout Procedure</h1>
<p>How to roll ARAX onto a new Tier0 (translator_kg) graph release, from downloading the graph to every production endpoint running on it.</p>
<p>Most of the database work is done by the <strong>autobuild pipeline</strong> (<a href="https://github.com/Translator-CATRAX/arax-build-automation" class="external-link" target="_blank" rel="noopener nofollow" aria-label="https://github.com/Translator-CATRAX/arax-build-automation" data-tooltip-position="top">Translator-CATRAX/arax-build-automation</a>). It builds, tests and stages the databases and opens the RTX PR. Everything around it (ExplainableDTD, code changes in RTX, testing, merging, production rollout and cleanup) is still done by hand, and is described here.</p>
<h2 data-heading="Table of contents">Table of contents</h2>
<ul>
<li><a href="#overview" data-href="#overview" class="internal-link">Overview</a></li>
<li><a href="#prerequisites" data-href="#prerequisites" class="internal-link">Prerequisites</a></li>
<li><a href="#phase-1-kick-off" data-href="#phase-1-kick-off" class="internal-link">Phase 1: Kick off</a></li>
<li><a href="#phase-2-build-test-and-stage-with-autobuild" data-href="#phase-2-build-test-and-stage-with-autobuild" class="internal-link">Phase 2: Build, test and stage with autobuild</a></li>
<li><a href="#phase-3-explainabledtd-psu" data-href="#phase-3-explainabledtd-psu" class="internal-link">Phase 3: ExplainableDTD (PSU)</a></li>
<li><a href="#phase-4-integration-on-the-autobuild-branch" data-href="#phase-4-integration-on-the-autobuild-branch" class="internal-link">Phase 4: Integration on the autobuild branch</a></li>
<li><a href="#phase-5-test-on-dev-and-ci" data-href="#phase-5-test-on-dev-and-ci" class="internal-link">Phase 5: Test on dev and CI</a></li>
<li><a href="#phase-6-merge-to-master" data-href="#phase-6-merge-to-master" class="internal-link">Phase 6: Merge to master</a></li>
<li><a href="#phase-7-production-rollout" data-href="#phase-7-production-rollout" class="internal-link">Phase 7: Production rollout</a></li>
<li><a href="#phase-8-final-cleanup" data-href="#phase-8-final-cleanup" class="internal-link">Phase 8: Final cleanup</a></li>
<li><a href="#rollback-procedure" data-href="#rollback-procedure" class="internal-link">Rollback procedure</a></li>
<li><a href="#reference-the-artifacts" data-href="#reference-the-artifacts" class="internal-link">Reference: the artifacts</a></li>
<li><a href="#reference-the-servers" data-href="#reference-the-servers" class="internal-link">Reference: the servers</a></li>
<li><a href="#reference-autobuild-configuration" data-href="#reference-autobuild-configuration" class="internal-link">Reference: autobuild configuration</a></li>
<li><a href="#reference-autobuild-inputs" data-href="#reference-autobuild-inputs" class="internal-link">Reference: autobuild inputs</a></li>
<li><a href="#reference-autobuild-steps" data-href="#reference-autobuild-steps" class="internal-link">Reference: autobuild steps</a></li>
<li><a href="#reference-autobuild-outputs" data-href="#reference-autobuild-outputs" class="internal-link">Reference: autobuild outputs</a></li>
<li><a href="#reference-autobuild-tests" data-href="#reference-autobuild-tests" class="internal-link">Reference: autobuild tests</a></li>
<li><a href="#reference-staging-the-rtx-pr-and-the-build-record" data-href="#reference-staging-the-rtx-pr-and-the-build-record" class="internal-link">Reference: staging, the RTX PR and the build record</a></li>
<li><a href="#common-operations" data-href="#common-operations" class="internal-link">Common operations</a></li>
<li><a href="#troubleshooting" data-href="#troubleshooting" class="internal-link">Troubleshooting</a></li>
<li><a href="#developing-autobuild" data-href="#developing-autobuild" class="internal-link">Developing autobuild</a></li>
<li><a href="#copy-pasteable-issue-checklist" data-href="#copy-pasteable-issue-checklist" class="internal-link">Copy-pasteable issue checklist</a></li>
</ul>
<hr>
<h2 data-heading="Overview">Overview</h2>
<h3 data-heading="Who does what">Who does what</h3>

Phase | What | Done by
-- | -- | --
1 | Open the rollout issue, get the graph, coordinate PSU | by hand (OSU, typically Frankie)
2 | Build, test and stage autocomplete, tier0-info-for-overlay, curie_to_pmids, curie_ngd, fda_approved_drugs; write config_dbs.json; open the RTX PR | autobuild
3 | Build and stage ExplainableDTD | by hand (PSU, typically Chunyu; OSU copies it to the other servers)
4 | Other RTX changes: OpenAPI versions, generate-db-symlinks.sh, ARAX_database_manager.py | by hand, on the autobuild branch
5 | CI, development machine and arax.ncats.io/test testing | by hand
6 | Tag, sign-off, merge | by hand
7 | Endpoint rollout, ITRB CI check, progressive production rollout | by hand
8 | Changelog, old releases, retro | by hand


<hr>
<h2 data-heading="Developing autobuild">Developing autobuild</h2>
<h3 data-heading="Add an artifact">Add an artifact</h3>
<ol>
<li>Write the builder under <code>workflow/scripts/&#x3C;name>/</code>.</li>
<li>Add its path in the <code>Snakefile</code> (<code>BUILD_DIR / f"&#x3C;name>_v1.0_{TIER0}.&#x3C;ext>"</code>) and add it to <code>RELEASE_ARTIFACTS</code> (so it gets an md5 and is staged).</li>
<li>Add a rule in <code>workflow/rules/&#x3C;name>.smk</code> with <code>log: artifact_log(...)</code> and <code>benchmark: artifact_benchmark(...)</code>, and <code>include:</code> it in the <code>Snakefile</code>.</li>
<li>Add a <code>--set &#x3C;key>=...</code> in <code>arax_config.smk</code>.</li>
<li>Add a fixture in <code>tests/conftest.py</code>, a <code>tests/test_&#x3C;name>.py</code>, and its key to <code>BUILT_KEYS</code> and <code>REQUIRED_KEYS</code> in <code>tests/test_config_dbs.py</code>.</li>
<li>Add its counts to <code>report/artifact_stats.py</code> and an <code>--artifact</code> in <code>report.smk</code>.</li>
<li>Update this page.</li>
</ol>
<h3 data-heading="Add or change a staging target">Add or change a staging target</h3>
<p>Add a block under <code>staging.targets</code> (<a href="#staging" data-href="#staging" class="internal-link">configuration</a>); set <code>sftp: true</code> for an SFTP-only one. Names must be unique. Try it with <code>upload: false</code> first.</p>
<h3 data-heading="Update dependencies">Update dependencies</h3>
<pre><code class="language-bash">uv add &#x3C;package>==&#x3C;version>     # or edit pyproject.toml, then:
uv lock &#x26;&#x26; uv sync
</code></pre>
<p>Then run at least the tests against the last build.</p>
<h3 data-heading="Keep in sync with RTX">Keep in sync with RTX</h3>
<ul>
<li>The overlay edge key must match <code>ARAXQuery/util.get_arax_edge_key</code>.</li>
<li>The tests copy RTX's read paths; if ARAX changes how it reads an artifact, update the test.</li>
<li>If RTX renames a <code>database_downloads</code> key, update <code>arax_config.smk</code> and <code>test_config_dbs.py</code>.</li>
</ul>
<hr>
<h2 data-heading="Copy-pasteable issue checklist">Copy-pasteable issue checklist</h2>
<pre><code class="language-markdown">**Tier0 build:** YYYYMMDD  **autobuild PR:**   **Build report:**

Kick off
- [ ] Tier0 graph downloaded to graph_root/YYYYMMDD (assignee: )
- [ ] PSU told the stamp and graph location; xDTD rebuild vs. refresh decided (assignee: )
- [ ] ≥100 GB free on arax-databases.rtx.ai and arax.ncats.io (#deployment notified before any deletion)

autobuild
- [ ] `snakemake -n` checked (versions, jobs) (assignee: )
- [ ] `snakemake -c24` finished: autocomplete, tier0-info-for-overlay, curie_to_pmids, curie_ngd, fda_approved_drugs built, tested and staged on:
    - [ ] arax-databases.rtx.ai
    - [ ] cicd.rtx.ai
    - [ ] arax.ncats.io
    - [ ] sftp.transltr.io (with md5s)
- [ ] RTX PR opened; build report reviewed (counts vs. previous build)

ExplainableDTD
- [ ] `ExplainableDTD_v1.0_tier0-YYYYMMDD-all_with_paths.db` built (assignee: ; subissue: )
- [ ] Staged on arax-databases.rtx.ai (PSU)
- [ ] Copied to cicd.rtx.ai, arax.ncats.io, sftp.transltr.io (+ md5) (assignee: )

Integration (on autobuild/tier0-YYYYMMDD)
- [ ] `explainable_dtd_db` in config_dbs.json
- [ ] ARAX_database_manager.py (only if key names changed)
- [ ] No hardcoded previous Tier0 stamp left (`git grep`)
- [ ] OpenAPI version / biolink-version bumps (confirm with @edeutsch)
- [ ] `LATEST_TIER0_VER` in code/generate-db-symlinks.sh

Testing
- [ ] Test Build on cicd.rtx.ai passes
- [ ] master merged into the branch
- [ ] pytest on a development machine (clean checkout)
- [ ] Flask server: four example queries, results and TRAPI logs
- [ ] arax.ncats.io/test: re-test, STDERR, Background Tasker
- [ ] Tier0 smoke check (Tier0-only CURIE, Synonyms tab)

Merge
- [ ] master tagged tier0-&#x3C;previous YYYYMMDD>
- [ ] Sign-off: @hodgesf @bazarkua @saramsey @dkoslicki @edeutsch
- [ ] PR merged

Rollout
- [ ] master on arax.ncats.io dev endpoints (#deployment notified); pytest on each
- [ ] ITRB CI auto-deployment verified; pytest against CI
- [ ] Production endpoints one at a time; one legacy endpoint kept

Cleanup
- [ ] Changelog entry
- [ ] autobuild branch deleted
- [ ] After a week: last legacy endpoint moved; previous release removed from arax-databases and arax.ncats.io (#deployment notified; keep SFTP copy)
- [ ] Issue closed with a retro
</code></pre># Tier0 ARAX Rollout Procedure

How to roll ARAX onto a new Tier0 (translator_kg) graph release, from downloading the graph to every production endpoint running on it.

Most of the database work is done by the **autobuild pipeline** ([[Translator-CATRAX/arax-build-automation](https://github.com/Translator-CATRAX/arax-build-automation)](https://github.com/Translator-CATRAX/arax-build-automation)). It builds, tests and stages the databases and opens the RTX PR. Everything around it (ExplainableDTD, code changes in RTX, testing, merging, production rollout and cleanup) is still done by hand, and is described here.

## Table of contents

- [[Overview](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#overview)](#overview)
- [[Prerequisites](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#prerequisites)](#prerequisites)
- [[Phase 1: Kick off](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#phase-1-kick-off)](#phase-1-kick-off)
- [[Phase 2: Build, test and stage with autobuild](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#phase-2-build-test-and-stage-with-autobuild)](#phase-2-build-test-and-stage-with-autobuild)
- [[Phase 3: ExplainableDTD (PSU)](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#phase-3-explainabledtd-psu)](#phase-3-explainabledtd-psu)
- [[Phase 4: Integration on the autobuild branch](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#phase-4-integration-on-the-autobuild-branch)](#phase-4-integration-on-the-autobuild-branch)
- [[Phase 5: Test on dev and CI](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#phase-5-test-on-dev-and-ci)](#phase-5-test-on-dev-and-ci)
- [[Phase 6: Merge to master](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#phase-6-merge-to-master)](#phase-6-merge-to-master)
- [[Phase 7: Production rollout](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#phase-7-production-rollout)](#phase-7-production-rollout)
- [[Phase 8: Final cleanup](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#phase-8-final-cleanup)](#phase-8-final-cleanup)
- [[Rollback procedure](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#rollback-procedure)](#rollback-procedure)
- [[Reference: the artifacts](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#reference-the-artifacts)](#reference-the-artifacts)
- [[Reference: the servers](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#reference-the-servers)](#reference-the-servers)
- [[Reference: autobuild configuration](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#reference-autobuild-configuration)](#reference-autobuild-configuration)
- [[Reference: autobuild inputs](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#reference-autobuild-inputs)](#reference-autobuild-inputs)
- [[Reference: autobuild steps](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#reference-autobuild-steps)](#reference-autobuild-steps)
- [[Reference: autobuild outputs](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#reference-autobuild-outputs)](#reference-autobuild-outputs)
- [[Reference: autobuild tests](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#reference-autobuild-tests)](#reference-autobuild-tests)
- [[Reference: staging, the RTX PR and the build record](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#reference-staging-the-rtx-pr-and-the-build-record)](#reference-staging-the-rtx-pr-and-the-build-record)
- [[Common operations](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#common-operations)](#common-operations)
- [[Troubleshooting](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#troubleshooting)](#troubleshooting)
- [[Developing autobuild](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#developing-autobuild)](#developing-autobuild)
- [[Copy-pasteable issue checklist](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#copy-pasteable-issue-checklist)](#copy-pasteable-issue-checklist)

---

## Overview

### Who does what

| Phase | What | Done by |
|---|---|---|
| 1 | Open the rollout issue, get the graph, coordinate PSU | by hand (OSU, typically Frankie) |
| 2 | Build, test and stage autocomplete, tier0-info-for-overlay, curie_to_pmids, curie_ngd, fda_approved_drugs; write `config_dbs.json`; open the RTX PR | **autobuild** |
| 3 | Build and stage ExplainableDTD | by hand (PSU, typically Chunyu; OSU copies it to the other servers) |
| 4 | Other RTX changes: OpenAPI versions, `generate-db-symlinks.sh`, `ARAX_database_manager.py` | by hand, on the autobuild branch |
| 5 | CI, development machine and `arax.ncats.io/test` testing | by hand |
| 6 | Tag, sign-off, merge | by hand |
| 7 | Endpoint rollout, ITRB CI check, progressive production rollout | by hand |
| 8 | Changelog, old releases, retro | by hand |

### The whole flow

```
 Tier0 graph (by hand) ──▶ autobuild ───────────────────────────────────────────────┐
                           ├ fetch Babel, DrugBank, PubMed                           │
                           ├ build the 5 artifacts                                   │
                           ├ test them                         (stops on failure)    │
                           ├ md5s, config_dbs.json, build report                     │
                           ├ stage on arax-databases, cicd, arax.ncats.io, ITRB SFTP │
                           ├ open RTX PR  autobuild/tier0-YYYYMMDD → master          │
                           └ commit the build record to arax-build-automation        │
                                                                                     ▼
 PSU: ExplainableDTD ──▶ arax-databases ──▶ (OSU) other 3 servers         RTX PR (open)
                                                                                     │
 Phase 4: version bumps, symlink script, xDTD path ──▶ pushed to the PR branch ──────┤
                                                                                     ▼
 Phase 5: CI, dev machine, arax.ncats.io/test ──▶ Phase 6: tag, sign-off, merge to master
                                                                                     │
                                                                                     ▼
 Phase 7: arax.ncats.io endpoints, ITRB CI auto-deploy, progressive production rollout
                                                                                     │
                                                                                     ▼
 Phase 8: changelog, retire old releases after a week, close the issue
```

### Naming

The graph's build date, `YYYYMMDD`, names everything in a rollout:

| Thing | Name |
|---|---|
| graph directory | `{graph_root}/YYYYMMDD/` |
| artifacts | e.g. `curie_ngd_v1.0_tier0-YYYYMMDD.sqlite` |
| release directory on every server | `tier0-YYYYMMDD/` |
| RTX branch and PR | `autobuild/tier0-YYYYMMDD`, "Update config_dbs.json for Tier0 build YYYYMMDD" |
| build record | `builds/YYYYMMDD/` in arax-build-automation |
| rollback tag | `tier0-<previous YYYYMMDD>` |

---

## Prerequisites

### Access

Ask for everything before your first rollout. Each one blocks a different step.

| Access | Needed for | Who to ask |
|---|---|---|
| `rtxconfig@arax-databases.rtx.ai` | autobuild staging and PR check; xDTD copies | Oregon State team |
| `ubuntu@cicd.rtx.ai`, with passwordless sudo | autobuild staging; CI | Oregon State team |
| `USERNAME@arax.ncats.io` (bastion and endpoint), with passwordless `sudo docker` | autobuild staging; endpoint rollout | ITRB, via `#devops-teamexpanderagent` |
| `team-expander-USERNAME@sftp.transltr.io` | autobuild staging; xDTD upload | ITRB, via `#devops-teamexpanderagent` |
| `ubuntu@kg2webhost.rtx.ai` | autobuild DrugBank download | Oregon State team |
| `ubuntu@arax.rtx.ai` | listed in the earlier procedure; not used by autobuild | Oregon State team |
| write access to `RTXteam/RTX` | the PR, Phase 4 changes, merging | RTX team |
| push access to `Translator-CATRAX/arax-build-automation` | autobuild's build record | repo owners |

`ngdbuild2.rtx.ai` was where curie_to_pmids used to be built. autobuild builds everything on its own machine, so it isn't needed any more.

### Slack

- **ARAXTeam:** subscribe to `#deployment`. Post there before every endpoint rollout and before deleting anything on a server.
- **NCATSTranslator:** subscribe to `#devops-teamexpanderagent` (ITRB).

### SSH setup

autobuild runs unattended, so **every host must accept your key without a password prompt** (it connects with `BatchMode=yes`).

```bash
ssh-copy-id rtxconfig@arax-databases.rtx.ai
ssh-copy-id ubuntu@cicd.rtx.ai
ssh-copy-id ubuntu@kg2webhost.rtx.ai
```

For `sftp.transltr.io`, ITRB adds your public key to your team-expander account.

`arax.ncats.io` is reachable only through a bastion and enforces an IP allowlist. Off site, connect to the office VPN first. autobuild reaches it through an SSH alias named **`arax`**; you can keep a second alias with the full name for interactive use:

```
Host arax arax.ncats.io
    User USERNAME
    Hostname INTERNAL_IP
    IdentityFile ~/.ssh/id_rsa_long
    ProxyCommand ssh -i ~/.ssh/id_rsa_long -W %h:%p USERNAME@BASTION_IP
```

ITRB gives you access to both the bastion and the endpoint. On site or on the VPN, the `ProxyCommand` line may not be needed.

Check every one. Each must finish without asking for a password:

```bash
ssh -o BatchMode=yes rtxconfig@arax-databases.rtx.ai hostname
ssh -o BatchMode=yes ubuntu@cicd.rtx.ai 'sudo -n true && echo sudo ok'
ssh -o BatchMode=yes ubuntu@kg2webhost.rtx.ai 'head -c 300 /home/ubuntu/drugbank.xml'
ssh -o BatchMode=yes arax hostname
ssh -o BatchMode=yes arax 'sudo -n docker exec rtx2 sudo -u rt true && echo docker ok'
echo ls | sftp -o BatchMode=yes -b - team-expander-USERNAME@sftp.transltr.io
gh auth status
git ls-remote git@github.com:RTXteam/RTX HEAD
```

### The autobuild machine

| Resource | Needed | Why |
|---|---|---|
| OS | Linux | scripts use `md5sum`, `df --output`, `mv -T` |
| CPU | ~24 cores | curie_to_pmids and curie_ngd use every core given to Snakemake |
| RAM | 64 GB or more | curie_to_pmids peaks around 17 GB; curie_ngd's workers share about 13 GB |
| Disk | ~350 GB free | Babel sqlite ~185–220 GB, Tier0 graph ~32 GB unpacked, PubMed mirror ~70 GB, one build ~7 GB |

Software: Python 3.12, [[uv](https://docs.astral.sh/uv/)](https://docs.astral.sh/uv/), git, [[gh](https://cli.github.com/)](https://cli.github.com/), ssh, rsync, scp, sftp, curl, zstd, tar, md5sum, and tmux (recommended).

Time: with the inputs already local, a full build takes about **45 minutes** (build 20260928: 44:29), plus staging about 7 GB to each of four servers. The **first** PubMed mirror and the **first** Babel download each take hours.

### Install autobuild

```bash
git clone git@github.com:Translator-CATRAX/arax-build-automation.git
git clone git@github.com:RTXteam/RTX.git
curl -LsSf https://astral.sh/uv/install.sh | sh     # if uv isn't installed
cd arax-build-automation
uv sync
export PATH=$PWD/.venv/bin:$PATH
gh auth login
```

`uv sync` creates `.venv/` with the versions pinned in `uv.lock`: snakemake, stitch-proj (local Babel lookups), biolink-helper-pkg, numpy, lxml, pyyaml and pytest.

**Keep `.venv/bin` first on PATH** whenever you work in the repo. Every rule runs its script with bare `python`; the Snakefile prepends the directory of the Python running Snakemake, so a Snakemake from `.venv` runs the scripts with `.venv`'s Python. A system `snakemake` fails with `No module named 'stitch'`.

### Configure autobuild

Edit `config/config.yaml` (every key is described in [[Reference: autobuild configuration](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#reference-autobuild-configuration)](#reference-autobuild-configuration)). For a new machine or person, set at least:

- `graph_root`, `babel_dir`, `pubmed_dir`, `drugbank_dir`, `output_root`: local directories
- `rtx_config_dbs`: your RTX checkout's `code/config_dbs.json`
- `staging.targets.itrb_sftp.host`: your own `team-expander-USERNAME@sftp.transltr.io`

Examples on this page use these paths; substitute your own:

| Example | What |
|---|---|
| `/data/translator_kg` | Tier0 graphs |
| `/data/babel` | Babel sqlites |
| `/data/pubmed` | PubMed mirror |
| `/data/drugbank` | DrugBank downloads |
| `/data/arax_databases` | autobuild output |
| `/path/to/RTX` | your RTX checkout |

---

## Phase 1: Kick off

### 1a. Open the rollout issue

Create an issue in RTXteam/RTX titled like "Roll out ARAX Tier0-YYYYMMDD" and paste in the [[issue checklist](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#copy-pasteable-issue-checklist)](#copy-pasteable-issue-checklist). Note the issue number; the PR autobuild opens and the changelog entry should reference it.

There is no `issue-XXXX` branch any more. autobuild creates `autobuild/tier0-YYYYMMDD` from master, and every other change for the rollout is pushed to that branch ([[Phase 4](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#phase-4-integration-on-the-autobuild-branch)](#phase-4-integration-on-the-autobuild-branch)).

### 1b. Get the Tier0 graph

Releases are at <https://kgx-storage.ci.transltr.io/releases/translator_kg/> (no login). Use `translator_kg`, **not** `translator_kg_open`. Each release is a version folder (`1.0.2`, `1.0.3`, …) holding `translator_kg.tar.zst` (`nodes.jsonl` and `edges.jsonl`, ~3.4 GB compressed, ~28 GB unpacked), `graph-metadata.json` and `release-metadata.json`.

Find the newest release and its build date:

```bash
curl -s https://kgx-storage.ci.transltr.io/releases/translator_kg/latest-release.json
```

`release_version` (e.g. `1.0.2`) is the folder to download. The date part of `build_date` (`2026-09-28T23:50:46Z` → `20260928`) is the directory to unpack into, and becomes the rollout's `YYYYMMDD`.

```bash
mkdir /data/translator_kg/20260928
cd /data/translator_kg/20260928
curl -O https://kgx-storage.ci.transltr.io/releases/translator_kg/1.0.2/translator_kg.tar.zst
curl -O https://kgx-storage.ci.transltr.io/releases/translator_kg/1.0.2/graph-metadata.json
tar --zstd -xf translator_kg.tar.zst
rm translator_kg.tar.zst
ls -l      # exactly nodes.jsonl, edges.jsonl, graph-metadata.json
```

### 1c. Coordinate with PSU

Send PSU (typically @chunyuma for ExplainableDTD) the `YYYYMMDD` stamp and the graph's download location. Confirm at the start whether xDTD needs a full rebuild or only a refresh that maps old node and edge IDs to the new graph; that depends on how much this Tier0 version changed. See [[Phase 3](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#phase-3-explainabledtd-psu)](#phase-3-explainabledtd-psu).

curie_ngd is now built by autobuild, so PSU (previously @mohsenht) no longer needs to build it.

### 1d. Pre-flight checks

- [ ] The graph directory is complete (1b).
- [ ] Your RTX checkout is on an up-to-date `master`. **This matters:** autobuild makes the new `config_dbs.json` from it, and the PR replaces RTX's file with it, so a stale checkout would quietly revert other changes to that file.
  ```bash
  git -C /path/to/RTX switch master && git -C /path/to/RTX pull
  ```
- [ ] No autobuild PR is still open (autobuild allows one at a time):
  ```bash
  gh pr list --repo RTXteam/RTX --state open --json headRefName,url \
      --jq '.[] | select(.headRefName | startswith("autobuild/")) | .url'
  ```
- [ ] arax-build-automation is on `master` with nothing unpushed (the build record push requires it).
- [ ] All SSH checks pass ([[Prerequisites](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#ssh-setup)](#ssh-setup)).
- [ ] **`arax-databases.rtx.ai` and `arax.ncats.io` each have at least 100 GB free.** autobuild only checks for the size of the files plus 10 GB, which doesn't leave room for xDTD and the next rollout. If you need to delete the oldest Tier0 (or KG2) release directory, **post in `#deployment` first**.
  ```bash
  ssh rtxconfig@arax-databases.rtx.ai 'df -h /home/rtxconfig'
  ssh arax 'df -h /translator/data/orangeboard/databases'
  ```
- [ ] The autobuild machine has enough free disk.

---

## Phase 2: Build, test and stage with autobuild

All commands run from the arax-build-automation checkout with `.venv/bin` on PATH.

### 2a. Set the release switches

In `config/config.yaml`, for a normal rollout all three release steps are on and real:

```yaml
staging:      {enabled: true, upload: true, ...}
rtx_pr:       {enabled: true, push: true, ...}
build_record: {enabled: true, push: true, ...}
```

See [[Release switches](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#release-switches)](#release-switches) for rehearsals and build-only runs.

### 2b. Dry run

```bash
snakemake -n
```

Nothing runs. Check:

- the versions it picked, printed at the top:
  ```
  Tier0: using 20260928 from /data/translator_kg/20260928
  Babel: using 2026jul22 from /data/babel/babel-20260722.sqlite
  Biolink: 4.4.4
  DrugBank: using 2023-01-04 from local
  ```
- whether it says it will download Babel or DrugBank
- the job list. A full build ends with `stage_target`, `stage_sftp`, `rtx_config_pr`, `record_build` and `push_build_record`.

### 2c. Run it

In tmux, so it survives a dropped connection:

```bash
tmux new -s autobuild
export PATH=$PWD/.venv/bin:$PATH
snakemake -c24 2>&1 | tee ~/autobuild-run.log
```

`-c24` is the number of cores. `Ctrl-b d` detaches; `tmux attach -t autobuild` reattaches.

Watch progress with `tail -f ~/autobuild-run.log` (Snakemake prints `12 of 23 steps (52%) done`). Each step's own log is in `/data/arax_databases/YYYYMMDD/logs/`, named after the file it writes.

If it fails, read the failed step's log, fix the cause and rerun the same command; finished steps are not redone. See [[Troubleshooting](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#troubleshooting)](#troubleshooting).

### 2d. What it did

When it finishes (`N of N steps (100%) done`):

- the five artifacts are built and tested in `/data/arax_databases/YYYYMMDD/`
- they're staged and verified in `tier0-YYYYMMDD/` on `arax-databases.rtx.ai`, `cicd.rtx.ai`, `arax.ncats.io` and `sftp.transltr.io` (with md5 files on SFTP)
- PR "Update config_dbs.json for Tier0 build YYYYMMDD" is open on RTXteam/RTX from `autobuild/tier0-YYYYMMDD`, with the diff and the build report in its description
- the build record is committed to `builds/YYYYMMDD/` in arax-build-automation

### 2e. Review the build report

Read `/data/arax_databases/YYYYMMDD/build_report.md` (also in the PR description and in `builds/YYYYMMDD/`). It lists the inputs, test totals, each artifact's size, time and peak memory, and each artifact's counts compared with the previous build. **Investigate any large unexplained drop** before going further. Record the PR link in the rollout issue.

---

## Phase 3: ExplainableDTD (PSU)

ExplainableDTD (xDTD) is not built by autobuild. autobuild copies its `config_dbs.json` entry (`explainable_dtd_db`) unchanged from RTX master.

### 3a. Build (PSU)

- **Purpose:** precomputed predictions (treatment probability scores, with explainable mechanism-of-action paths) for all common drug–disease pairs, from the [[KGML-xDTD](https://academic.oup.com/gigascience/article/doi/10.1093/gigascience/giad057/7246583)](https://academic.oup.com/gigascience/article/doi/10.1093/gigascience/giad057/7246583) model trained on the Tier0 graph. Used by ARAX's `inferred` query mode: `ARAX_expander.py` → `ARAX_infer.py` (`Infer/scripts/ExplainableDTD_db.py`, `infer_utilities.py`).
- **Owner:** PSU (typically @chunyuma). Track it as a sub-issue of the rollout issue.
- **Build instructions:** <https://github.com/RTXteam/xDTD_training_pipeline>
- **PSU needs from OSU:** the `YYYYMMDD` stamp and the graph's download location (Phase 1c).
- **Rebuild or refresh:** sometimes xDTD can skip a rebuild and just be refreshed by mapping old node and edge IDs to the new graph's. Confirm with @chunyuma at the start.
- **Output:** `ExplainableDTD_v1.0_tier0-YYYYMMDD-all_with_paths.db`

### 3b. Stage on arax-databases (PSU)

PSU uploads it to `/home/rtxconfig/tier0-YYYYMMDD/` on `arax-databases.rtx.ai`, the directory autobuild created. Adding a file to it is safe: autobuild only checks its own files there, so an extra file doesn't affect a rerun.

### 3c. Copy to the other servers (OSU)

Copy it from arax-databases to `cicd.rtx.ai`, `arax.ncats.io` and `sftp.transltr.io`, with the same commands as for any single artifact ([[Stage a single file by hand](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#stage-a-single-file-by-hand)](#stage-a-single-file-by-hand)).

- **On SFTP, upload xDTD only after autobuild's `itrb_sftp` staging has finished.** autobuild's SFTP step stops if the release directory holds any file it didn't put there, so an xDTD uploaded first would block it.
- **Upload an md5 file for it too**, in `md5_sums/tier0-YYYYMMDD/`, uploaded after the database. Without a correct md5, ITRB's image build fails and the pod crash-loops.

```bash
# on your machine, after downloading the file from arax-databases:
md5sum ExplainableDTD_v1.0_tier0-YYYYMMDD-all_with_paths.db > ExplainableDTD_v1.0_tier0-YYYYMMDD-all_with_paths.db.md5
```

### 3d. Point config_dbs.json at it

Update `explainable_dtd_db` in `code/config_dbs.json` on the PR branch ([[Phase 4a](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#4a-database-paths)](#4a-database-paths)). If PSU changes `config_dbs.json` on master before autobuild runs, autobuild carries the new entry over and there's nothing to do.

### Artifacts carried over unchanged

- **COHD** (`COHDdatabase_v1.0_KG2.8.0.db`, key `cohd_database`): carried forward unchanged. The KG2.8.0 stamp is historical; it isn't regenerated for a Tier0 rollout.
- **fda_approved_drugs** used to be reused as-is. autobuild now rebuilds it in every build from the newest DrugBank, but it keeps the name `fda_approved_drugs_v1.0.pickle` (see [[the artifact notes](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#fda_approved_drugs)](#fda_approved_drugs)).

---

## Phase 4: Integration on the autobuild branch

autobuild's PR changes only `code/config_dbs.json`. Everything else goes on the same branch, so it's reviewed and merged together:

```bash
cd /path/to/RTX
git fetch origin
git switch autobuild/tier0-YYYYMMDD
# ...make the changes below...
git commit -am "<what changed> for Tier0 YYYYMMDD (#<issue>)"
git push origin autobuild/tier0-YYYYMMDD
```

### 4a. Database paths

- [ ] Check autobuild's diff in the PR. It sets `tier0_sqlite`, `kg2c_sqlite`, `autocomplete`, `curie_to_pmids`, `curie_ngd` and `fda_approved_drugs` to `/translator/data/orangeboard/databases/tier0-YYYYMMDD/...`.
- [ ] Set `explainable_dtd_db` to the new xDTD file (Phase 3), unless it was already updated on master.
- [ ] Update `code/ARAX/ARAXQuery/ARAX_database_manager.py` only if a key name changed. The paths themselves come from `config_dbs.json` through `RTXConfiguration`.
- [ ] Check nothing else in RTX hardcodes the previous Tier0 stamp:
  ```bash
  git grep -n "tier0-<previous YYYYMMDD>"
  ```

### 4b. API version numbers

If this rollout includes a TRAPI or ARAX version change, bump the `version` field (around line 12) in each of these. For a pure database refresh with no API change you can skip it, but **confirm with @edeutsch**.

- [ ] `code/UI/OpenAPI/python-flask-server/openapi_server/openapi/openapi.yaml`
- [ ] `code/UI/OpenAPI/python-flask-server/KG2/openapi_server/openapi/openapi.yaml`
- [ ] `code/UI/OpenAPI/specifications/export/ARAX/1.5.0/openapi.yaml`
- [ ] `code/UI/OpenAPI/specifications/export/KG2/1.5.0/openapi.yaml`

Also set `biolink-version` in each to the graph's Biolink version if it changed. That's the "Biolink model" line in the build report's Inputs, and the version autobuild built tier0-info-for-overlay with.

### 4c. `generate-db-symlinks.sh`

- [ ] In `code/generate-db-symlinks.sh`, set `LATEST_TIER0_VER` to the new release:
  ```bash
  LATEST_TIER0_VER="tier0-YYYYMMDD"
  ```

---

## Phase 5: Test on dev and CI

### 5a. CI

- [ ] The PR's CI downloads the databases from `arax-databases.rtx.ai` (autobuild checked they're there with matching md5s). Trigger a [[Test Build](https://github.com/RTXteam/RTX/actions/workflows/pytest.yml)](https://github.com/RTXteam/RTX/actions/workflows/pytest.yml) of `autobuild/tier0-YYYYMMDD` on [[cicd.rtx.ai](http://cicd.rtx.ai/)](http://cicd.rtx.ai/) and confirm the full pytest suite under `code/ARAX/test/` passes (all non-skipped tests).
- If the CI host can't find the databases: autobuild already placed them in `/mnt/data/orangeboard/databases/tier0-YYYYMMDD/` on cicd. The earlier manual procedure ran the database manager there, which you can still do:
  ```bash
  ssh ubuntu@cicd.rtx.ai
  cd RTX && git fetch origin && git switch autobuild/tier0-YYYYMMDD && git pull
  ~/venv3.9/bin/python3 code/ARAX/ARAXQuery/ARAX_database_manager.py --mnt --skip-if-exists
  ```
  (The earlier procedure also passed `--remove_unused`, which deletes databases no longer referenced. Leave that for [[cleanup](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#phase-8-final-cleanup)](#phase-8-final-cleanup).)

### 5b. Catch up with master

- [ ] Merge `master` into `autobuild/tier0-YYYYMMDD` if master has moved since autobuild branched, and resolve any conflict in `config_dbs.json` by keeping the new Tier0 paths and master's other changes.

### 5c. Test on a development machine

- [ ] Make a **clean** checkout of `autobuild/tier0-YYYYMMDD` (or [[delete the TRAPI query cache](https://github.com/RTXteam/RTX/wiki/ARAX-Maintenance-SOP#troubleshooting-tips)](https://github.com/RTXteam/RTX/wiki/ARAX-Maintenance-SOP#troubleshooting-tips) in an existing one).
- [ ] Run the `code/ARAX/test/` pytest suite.
- [ ] Run the ARAX flask server; run all four example queries (UI → Examples) and inspect both the results **and** the TRAPI message logs.
- [ ] Smoke-check that the new Tier0 is what's loaded: pick a Tier0-only CURIE (or a version-stamped node) that the previous release didn't have, confirm it resolves, and look at the Synonyms tab in the UI.

### 5d. Test on [arax.ncats.io/test](http://arax.ncats.io/test)

- [ ] Install the branch on [arax.ncats.io/test](http://arax.ncats.io/test) (same steps as [[7a](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#7a-roll-out-to-the-araxncatsio-endpoints)](#7a-roll-out-to-the-araxncatsio-endpoints), with `ENDPOINT=test` and the branch instead of master) and re-test there.
- [ ] Check STDERR in `/tmp/RTX_OpenAPI_test.elog` and confirm the Background Tasker is working.

---

## Phase 6: Merge to master

- [ ] **Tag the head of `master` with the previous Tier0 stamp before merging.** This is the rollback anchor:
  ```bash
  git switch master && git pull
  git tag tier0-<previous YYYYMMDD>
  git push origin tier0-<previous YYYYMMDD>
  ```
- [ ] Merge `master` into the PR branch once more to catch drift since Phase 5.
- [ ] Get agreement that it's ready. Ideally:
  - [ ] @hodgesf
  - [ ] @bazarkua
  - [ ] @saramsey
  - [ ] @dkoslicki
  - [ ] @edeutsch
- [ ] Merge the PR into `master`, with the rollout issue number in the merge message.

autobuild never merges its own PR. Once it's merged, ITRB builds new images from `sftp.transltr.io`, and every ARAX instance's database manager downloads the new filenames from `arax-databases.rtx.ai`.

---

## Phase 7: Production rollout

### 7a. Roll out to the arax.ncats.io endpoints

**Post in `#deployment` (ARAXTeam) before each endpoint**, with the Tier0 stamp. For each endpoint (`ENDPOINT` below):

- [ ] Off site, connect to the office VPN.
- [ ] `ssh arax.ncats.io`
- [ ] Enter the container: `sudo docker exec -it rtx1 bash`
- [ ] Become `rt`: `su - rt`
- [ ] `cd /mnt/data/orangeboard/ENDPOINT/RTX`
- [ ] Check you're on master: `git branch` should show `* master`
- [ ] `git stash` (**keeps any local edits**)
- [ ] `git pull origin master`
- [ ] `git stash pop`
- [ ] If `requirements.txt` changed: `pip3 install -r code/requirements.txt`
- [ ] Back to root: `exit`
- [ ] `service RTX_OpenAPI_ENDPOINT stop`
- [ ] Check that this endpoint's flask service and Background Tasker are gone from the process table (`ps aux | grep ENDPOINT`)
- [ ] In `RTX/code/ARAX/ARAXQuery/Expand`, [[delete the TRAPI query cache](https://github.com/RTXteam/RTX/wiki/ARAX-Maintenance-SOP#troubleshooting-tips)](https://github.com/RTXteam/RTX/wiki/ARAX-Maintenance-SOP#troubleshooting-tips)
- [ ] `service RTX_OpenAPI_ENDPOINT start`
- [ ] `tail -f /tmp/RTX_OpenAPI_ENDPOINT.elog`: watch start-up for errors and confirm the Background Tasker starts
- [ ] In the browser, run the four example queries against this endpoint; check results and TRAPI logs
- [ ] Confirm the new Tier0 is loaded with a Tier0-only test query

After every dev endpoint is up, run the tests on each, inside `rtx1`:

```bash
cd /mnt/data/orangeboard/ENDPOINT/RTX/code/ARAX/test && pytest -v
```

**Note:** autobuild's staging read check runs as `rt` in the `rtx2` container, while these steps use `rtx1`. Both mount `/translator/data` at the same path. Confirm which container serves which endpoint if either step fails.

### 7b. Check the ITRB CI auto-deployment

- [ ] Confirm ITRB CI auto-deployed the new `master`: query the CI ARAX endpoint (`arax.ci.transltr.io`) with a Tier0 verification query.
- [ ] Run the full pytest suite against the CI endpoint and confirm it passes.

### 7c. Progressive production rollout

- [ ] Roll the new `master` to the `arax.ncats.io` production endpoints **one at a time**, smoke-testing after each (same steps as 7a).
- [ ] **Leave at least one legacy endpoint on the previous Tier0** until the new build has been stable in production for at least a week.

---

## Phase 8: Final cleanup

- [ ] Add an entry for this rollout to the current RTX changelog issue: date, Tier0 stamp, what changed (the build report's Counts section is a good summary).
- [ ] Delete `autobuild/tier0-YYYYMMDD` in RTX now that it's merged (or let GitHub delete it on merge).
- [ ] After a week of stability, move the last legacy endpoint to the new build.
- [ ] After a week of stability, delete the previous Tier0 release directory on `arax-databases.rtx.ai` and `arax.ncats.io` to reclaim disk. **Post in `#deployment` first.** Do **not** delete the previous build's copy on the ITRB SFTP until the rollout after the next one.
- [ ] Optionally remove old build directories, graphs and Babel files from the autobuild machine ([[Free disk space](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#free-disk-space)](#free-disk-space)).
- [ ] Close the rollout issue with a short retro: what went well, what didn't, what to change next time.

---

## Rollback procedure

If the new build misbehaves after rollout:

1. **Find the last-known-good tag**: `tier0-<previous YYYYMMDD>`, created in Phase 6.
2. **Revert the affected endpoints.** On each affected `arax.ncats.io` endpoint, follow the Phase 7a steps with `git checkout tier0-<previous YYYYMMDD>` in place of `git pull origin master`, then restart the service. The legacy endpoint kept in Phase 7c is untouched and can take traffic meanwhile.
3. **Restore the database paths on master.** Revert the merge of the autobuild PR so `config_dbs.json` (and any Phase 4 changes) point at the previous release again, through a PR:
   ```bash
   git switch master && git pull
   git switch -c rollback-tier0-YYYYMMDD
   git revert -m 1 <merge commit>
   git push -u origin rollback-tier0-YYYYMMDD
   gh pr create --base master --fill
   ```
   Or hot-fix the deployed copy if it's urgent. ITRB rebuilds from the reverted master.
4. **Confirm the previous release's files are still present** on `arax-databases.rtx.ai` and the ITRB SFTP. Don't delete a previous release until the new one has been stable for a week (Phase 8).
5. **Post in `#deployment`** and update the rollout issue with what failed and why.

---

## Reference: the artifacts

| Artifact | Built by | From | Used in ARAX by | `config_dbs.json` key |
|---|---|---|---|---|
| autocomplete | autobuild | Tier0 nodes | type-ahead in the UI | `autocomplete` |
| tier0-info-for-overlay | autobuild | Tier0 nodes, edges, metadata | edge publications, Fisher's exact test, Infer, Pathfinder | `tier0_sqlite`, `kg2c_sqlite` |
| curie_to_pmids | autobuild | PubMed, Babel, Tier0 edges | live NGD, xCRG | `curie_to_pmids` |
| curie_ngd | autobuild | curie_to_pmids, Tier0 | precomputed NGD, Pathfinder, xCRG | `curie_ngd` |
| fda_approved_drugs | autobuild | DrugBank, Babel | Expand's FDA-approved filter | `fda_approved_drugs` |
| ExplainableDTD | PSU | Tier0 | Infer (`inferred` mode) | `explainable_dtd_db` |
| COHD | not rebuilt | COHD, KG2.8.0 IDs | `Overlay/overlay_clinical_info.py` | `cohd_database` |

```
    Tier0 graph                Babel sqlite              PubMed mirror        DrugBank
    (by hand)                  (stitch-proj release)     (NCBI FTP)           (webhost)
         │                          │                         │                   │
         ├──────────────► autocomplete                        │                   │
         ├──────────────► tier0-info-for-overlay              │                   │
         ├──────────────► ExplainableDTD (PSU)                │                   │
         ├──────────────► curie_to_pmids ◄── Babel ◄──────────┘                   │
         │                     │                                                  │
         │                     ▼                                                  │
         └──────────────► curie_ngd                                               │
                              Babel ──────────► fda_approved_drugs ◄──────────────┘
```

Counts below are from build 20260928.

### autocomplete

- **Used by:** `code/autocomplete/rtxcomplete.py`, for type-ahead in the ARAX UI (prefix and substring queries).
- **Schema:** `terms(term VARCHAR(255) COLLATE NOCASE)`, index `idx_terms_term`; ~3.6M rows. No fragment-cache tables: rtxcomplete keeps its cache in its own `rtxcomplete_cache.sqlite`.
- **Build** (`workflow/scripts/autocomplete/`):
  1. `extract_names_ids.py` streams `nodes.jsonl` and writes `id<TAB>name` per node to a scratch TSV, collapsing whitespace and skipping lines that aren't valid JSON. It reads plain text, not `.gz`.
  2. `create_load_db.py` loads both the name and the CURIE of each node, keeping only the first spelling of a term when case is ignored ("ASPIRIN", "Aspirin", "aspirin" become one) and skipping empty names. An existing output is deleted and recreated.
  3. The index is built after loading and the TSV is deleted.

### tier0-info-for-overlay

- **Used by:** `ARAX_decorator` (edge publications), `Overlay/fisher_exact_test.py`, `Infer/scripts/infer_utilities.py`, `Path_Finder/utility.py` (node degree). Both `tier0_sqlite` and `kg2c_sqlite` point at it.
- **Schema:** a small extract, **not** an ingest of the graph; there are no `nodes` or `edges` tables. Anything needing full node or edge properties should query Tier0.
  - `edge_publications(arax_edge_key TEXT PRIMARY KEY, publications TEXT)`: ~8.2M rows; PMIDs joined with `ǂ` (U+01C2)
  - `neighbors(id TEXT PRIMARY KEY, neighbor_counts TEXT)`: ~1.77M rows; JSON `{expanded Biolink category: count}`
  - `category_counts(category TEXT PRIMARY KEY, count INTEGER)`: ~68 rows; nodes whose expanded categories include it
- **Build** (`workflow/scripts/overlay/generate_sqlite.py`):
  1. Loads every node's categories into memory and expands them to all Biolink ancestors, including mixins, with BiolinkHelper **at the graph's Biolink version** (from `graph-metadata.json`, not ARAX's pinned version).
  2. Streams the edges once. Edges with publications get an `edge_publications` row; every edge counts toward neighbors.
  3. Writes `{output-dir}/tier0-info-for-overlay_v{schema-version}_tier0-{date}.sqlite`. `--schema-version` defaults to `1.0`.
- **The edge key** is `subject--predicate--qualified_predicate--object_direction_qualifier--object_aspect_qualifier--object--primary_knowledge_source`, with missing qualifiers left empty. It copies `ARAXQuery/util.get_arax_edge_key()` in RTX. **If either changes, both must**, or lookups silently miss.

### curie_to_pmids

- **Used by:** `Overlay/compute_ngd.py` (live NGD), `ARAX_connect.py` (xCRG). curie_ngd is built from it.
- **Schema:** `curie_to_pmids(curie TEXT PRIMARY KEY, pmids BLOB)`; each blob is a sorted, unique, little-endian int32 array. ~1.27M CURIEs, ~400M (CURIE, PMID) pairs.
- **Build** (`workflow/scripts/curie_pmids/build_ngd_database.py --full --skip-download`; autobuild refreshes the PubMed mirror itself first):
  - **Stage 1, PubMed → concept names** (intermediate `conceptname_to_pmids.sqlite`, not shipped):
    1. Parses every baseline and update file in parallel.
    2. Collects MeSH descriptor names, chemical substance names, gene symbols and author keywords per article. MeSH qualifiers (e.g. "metabolism") are left out.
    3. `extraction_script.py` cleans names: normalizes dashes, quotes and Greek letters, removes duplicates, and drops prose, LaTeX and markup.
    4. Keeps only the newest version of an article that appears in several files, and drops PMIDs deleted by a later file (`DeleteCitation`).
  - **Stage 2, names → CURIEs:**
    1. Resolves each name in the local Babel sqlite, then to its clique's preferred CURIE.
    2. `NAME_CURIE_OVERRIDES` fixes known collisions (e.g. "MALE" vs. the E. coli gene malE).
    3. Adds the PMIDs of every Tier0 edge with publications to both endpoints (~45M extra pairs). Without `--tier0-edges` this is skipped with only a warning; autobuild always passes it.
    4. Merges, removes duplicates and writes the arrays.
  - ~1.2M names resolve; ~7.1M don't (mostly free-text keywords). The intermediate, `unrecognized_pubmed_concept_names.txt` and the work directory are deleted.
- The script's other modes (`--full` without `--skip-download` mirrors PubMed with `wget`; no flags runs only stage 2 against an existing `conceptname_to_pmids.sqlite`) aren't used by autobuild.

### curie_ngd

- **Used by:** `Overlay/compute_ngd.py` (`_lookup_precomputed_ngd`, tried before computing live), `Path_Finder/utility.py::get_curie_ngd_path` and `ARAX_connect.py` (Pathfinder ranks neighbors to explore; xCRG).
- **Schema:** `curie_ngd(curie TEXT PRIMARY KEY, ngd TEXT, pmid_length INTEGER)`; ~759K rows.
  - `ngd` is JSON `[["NEIGHBOR:CURIE", 0.12, [1280572, 1293713, ...]], ...]`, closest first
  - `pmid_length` is the CURIE's own PMID count
- This is the **v1.1 data format**; the `v1.0` in the filename is the build version. It reproduces Pathfinder's builder ([pathfinder `build_model/db_build`](https://github.com/Translator-CATRAX/pathfinder/blob/master/build_model/db_build/README.md)): same neighbors, formula, normalizer and filtering. The only difference is that PMID sets are held in shared memory instead of Redis.
- **Build** (`workflow/scripts/curie_ngd/build_curie_ngd.py`):
  1. Loads every PMID array from curie_to_pmids into memory.
  2. Streams the edges, recording neighbors in both directions, for CURIEs that have PMIDs.
  3. Forked workers, for each CURIE in the graph: intersect its PMIDs with each neighbor's; compute NGD with Pathfinder's formula (normalizer 3.5e7 articles × 20 MeSH terms); drop pairs with NGD missing or 0; keep the 30 smallest shared PMIDs (ARAX reports them as the NGD edge's supporting publications); sort by NGD, ties by CURIE.
  4. One row per CURIE. A CURIE with no neighbor sharing PMIDs gets `[]`.
- Options: `--num-pubmed-articles` (3.5e7), `--avg-mesh-terms-per-article` (20), `--max-shared-pmids` (30), `--workers`.

### fda_approved_drugs

- **Used by:** `ARAX_expander`, for the `highest_FDA_approval_status` constraint: answer nodes are kept (or, negated, removed) based on membership.
- **Format:** a pickled Python `set` of canonical CURIEs; ~4,800.
- **Build** (`workflow/scripts/fda_drugs/generate_fda_pickle.py`): collects drugs whose groups include `approved` as `DRUGBANK:` CURIEs, maps each to its Babel clique(s) and keeps each clique's canonical ID (to match the node IDs ARAX returns), and pickles the set.
- **Note:** the filename has no Tier0 tag, so every build writes `fda_approved_drugs_v1.0.pickle`. ARAX decides whether to download by filename, so an instance that already has that name won't fetch a new one. To push a changed set to existing instances, give it a new version ([[Rebuild one artifact](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#rebuild-one-artifact)](#rebuild-one-artifact)).

### md5 files

One per artifact, in `md5sum` format (hash, two spaces, bare filename), so `md5sum -c` works from any directory holding the artifacts. autobuild writes them only after the tests pass. On the ITRB SFTP they're required: a missing, mistyped or out-of-date md5 makes ITRB's image build fail and the pod crash-loop.

---

## Reference: the servers

| Server | Login | Release location | Role |
|---|---|---|---|
| arax-databases.rtx.ai | `rtxconfig` | `/home/rtxconfig/tier0-YYYYMMDD/` | the database server. Every ARAX instance's `ARAX_database_manager.py` downloads from here, using the paths in `config_dbs.json`; so does the PR's CI. Release directory mode `775`. |
| cicd.rtx.ai | `ubuntu` | `/mnt/data/orangeboard/databases/tier0-YYYYMMDD/` | the CI host, with its own copy. The parent is root-owned, so autobuild creates and renames the release directory with `sudo -n`. Mode `777`. |
| arax.ncats.io | your own, via alias `arax` | `/translator/data/orangeboard/databases/tier0-YYYYMMDD/` | the ARAX host (dev, test and production endpoints). ARAX runs in Docker as `rt`; containers mount `/translator/data` at the same path. Mode `777`. Bastion and IP allowlist. |
| sftp.transltr.io | `team-expander-USERNAME` | `databases/tier0-YYYYMMDD/`, `md5_sums/tier0-YYYYMMDD/` (under `/transltr-063208468694-sftp/team-expander`) | the ITRB drop. ITRB builds the transltr.io (CI, test, production) images from it once the PR is merged. SFTP only with S3 behind it: no shell, no md5sum, no rename; an interrupted file upload starts over. |
| kg2webhost.rtx.ai | `ubuntu` | `/home/ubuntu/drugbank.xml` | DrugBank source. DrugBank isn't redistributable, so it's never staged or committed. |

---

## Reference: autobuild configuration

Everything machine- and person-specific is in `config/config.yaml`.

### Paths and inputs

| Key | Meaning | Example |
|---|---|---|
| `graph_root` | Tier0 graphs, one `YYYYMMDD/` each | `/data/translator_kg` |
| `graph_version` | build this graph instead of the newest; normally commented out | `"20260928"` |
| `babel_dir` | Babel sqlites, `babel-YYYYMMDD[-pN].sqlite` | `/data/babel` |
| `babel_releases` | GitHub repo the Babel sqlites are released from | `Translator-CATRAX/stitch-proj` |
| `pubmed_dir` | PubMed mirror root | `/data/pubmed` |
| `output_root` | build output, one `YYYYMMDD/` each | `/data/arax_databases` |
| `webhost` | SSH destination with DrugBank | `ubuntu@kg2webhost.rtx.ai` |
| `webhost_drugbank` | DrugBank's path on it | `/home/ubuntu/drugbank.xml` |
| `drugbank_dir` | local DrugBank downloads | `/data/drugbank` |
| `drugbank_version` | pin a DrugBank version (skips the webhost check); builds so far pin `"2023-01-04"` | `"2023-01-04"` |
| `rtx_config_dbs` | your RTX checkout's `config_dbs.json`, the template; never modified | `/path/to/RTX/code/config_dbs.json` |
| `arax_db_root` | where ARAX reads databases from. **Don't change.** | `/translator/data/orangeboard/databases` |

### `staging`

| Key | Meaning |
|---|---|
| `staging.enabled` | stage as part of a normal build |
| `staging.upload` | `false` = dry run on every target: check and report, upload nothing |
| `staging.targets.<name>` | one block per target; the name becomes `staged/<name>.json` and `logs/staged_<name>.log` |

SSH targets (`arax_databases`, `cicd`, `arax_ncats`):

| Key | Meaning | Default |
|---|---|---|
| `host` | SSH destination or `~/.ssh/config` alias | required |
| `root` | directory holding releases | required |
| `dir_mode` | release directory permissions | `775` |
| `sudo` | create and rename the release directory with `sudo -n` | `false` |
| `read_check` | command prefix that runs as the user ARAX reads files as; staging fails unless that user can read every file. `arax_ncats` uses `sudo -n docker exec rtx2 sudo -u rt` | none |

SFTP targets (`itrb_sftp`):

| Key | Meaning | Default |
|---|---|---|
| `sftp` | `true` marks an SFTP-only target | `false` |
| `host` | SFTP destination: **your own** team-expander login | required |
| `databases` | directory for releases' artifacts | `databases` |
| `md5_sums` | directory for releases' md5 files | `md5_sums` |

`arax_databases` is required: the PR step reads its `host` and `root` to check the files are there.

### `rtx_pr`

| Key | Meaning |
|---|---|
| `enabled` | open the PR as part of a normal build |
| `push` | `false` = dry run: clone RTX, print the diff and the PR, push nothing |
| `repo` | GitHub repo for `gh` (`RTXTeam/RTX`) |
| `remote` | git URL to clone and push (`git@github.com:RTXTeam/RTX`) |
| `base` | branch the PR targets (`master`) |
| `branch_prefix` | prefix of the new branch (`autobuild/`) |

### `build_record`

| Key | Meaning |
|---|---|
| `enabled` | commit and push `builds/YYYYMMDD/` as part of a normal build |
| `push` | `false` = dry run: report what it would commit |
| `remote` | remote to push to (`origin`) |
| `branch` | branch to push (`master`) |

### Release switches

Building, testing, md5s, `config_dbs.json` and the report always run. The switches control the rest:

| Goal | `staging` | `rtx_pr` | `build_record` |
|---|---|---|---|
| Full rollout (normal) | `enabled: true`, `upload: true` | `enabled: true`, `push: true` | `enabled: true`, `push: true` |
| Build and test only | `enabled: false` | `enabled: false` | `enabled: false` |
| Rehearse the release | `enabled: true`, `upload: false` | `enabled: true`, `push: false` | `enabled: false` |

- `push_build_record` needs real staging results and a real PR, so enabling `build_record` also runs staging and the PR step, and it **stops** if either was a dry run. Leave it off in a rehearsal.
- The PR step checks the files are on `arax_databases`, so in a rehearsal it stops unless the build was already staged for real.

---

## Reference: autobuild inputs

Only the graph is placed by hand. Every other input's version is **derived from the graph**, so the artifacts always match it. The choices are printed every time Snakemake starts and recorded in the build report.

| Input | Chosen by | Fetched automatically? |
|---|---|---|
| Tier0 graph | newest complete `YYYYMMDD/` in `graph_root`, or `graph_version` | no |
| Babel | the graph's `babelVersion`, highest patch | yes, if not local |
| Biolink | the graph's `biolinkVersion` | yes (cached) |
| DrugBank | newest of local vs. webhost, or `drugbank_version` | yes, if not local |
| PubMed | NCBI's current baseline and updates | yes, refreshed every build |

### Tier0 graph

Directories under `graph_root` named with 8 digits that contain `nodes.jsonl`, `edges.jsonl` and `graph-metadata.json` are candidates; the newest is built unless `graph_version` pins another. If none is complete, Snakemake stops before doing anything.

### Babel

1. Reads `translator:babelVersion` (or `babelVersion` in older metadata) from `graph-metadata.json`, e.g. `2026jul22`.
2. Lists the `babel_releases` (stitch-proj) releases on GitHub. Each release body names its Babel source (`babel_outputs/2026jul22/`), the sqlite URL and its MD5.
3. Patched releases (`-p1`, `-p2`, …): the **highest patch wins**, superseding an older local patch.
4. A matching file in `babel_dir` is used as is. Otherwise `fetch_babel` downloads it (~185–220 GB): checks free disk, downloads to `.part` with resume (`curl --continue-at -`), checks the MD5 (deleting a bad copy), then renames it into place. The file is `protected` (read-only).
5. If GitHub is unreachable, the newest local patch is used with a warning. If no release matches, the build stops.

Local names are `babel-YYYYMMDD.sqlite` or `babel-YYYYMMDD-pN.sqlite`, where `YYYYMMDD` is the Babel version as a date (`2026jul22` → `20260722`).

### Biolink

`translator:biolinkVersion` (or `biolinkVersion`) from `graph-metadata.json`. BiolinkHelper caches the model in `{output_root}/.cache/biolink/`, shared by all builds and the tests.

### DrugBank

- A file's version is its `exported-on` date, from the XML root element. Local copies are `drugbank-YYYY-MM-DD.xml` in `drugbank_dir`.
- With `drugbank_version` set, that version is used and the webhost isn't asked. Otherwise the newest of local and webhost wins (reading the first 1000 bytes of the webhost's file over SSH); if the webhost is unreachable, the newest local copy is used with a warning.
- `fetch_drugbank` (only when the version isn't local) checks the webhost still has that version, copies it with `rsync --partial`, compares md5s with the webhost's `md5sum` and deletes a bad copy. The file is `protected`.

### PubMed

`pubmed_mirror` runs `mirror_pubmed.py` every build, mirroring `ftp.ncbi.nlm.nih.gov/pubmed/{baseline,updatefiles}/` into `{pubmed_dir}/ftp.ncbi.nlm.nih.gov/pubmed/`:

- downloads files that are missing or whose size or mtime differs from the server's
- verifies each against NCBI's `.md5` (writing to `.part` first), retrying up to 5 times
- sets verified files' mtime to the server's so later runs skip them without hashing
- **deletes** local files no longer on the server, so the yearly baseline rollover (`pubmed26n*` → `pubmed27n*`) doesn't leave old files to be parsed twice
- writes `pubmed_manifest.json`: baseline release, file counts, downloads, removals, start and finish times

The first run downloads ~1,650 files (~70 GB, hours); later runs usually take seconds. To compare the mirror with the server without changing anything (exit 0 if current, 1 if not):

```bash
python workflow/scripts/curie_pmids/mirror_pubmed.py --dest /data/pubmed --check
```

---

## Reference: autobuild steps

Each step is a rule in `workflow/rules/`. Paths are relative to `{output_root}/YYYYMMDD/`. Artifact rules write `logs/<artifact>.log` and `benchmarks/<artifact>.tsv` (time and memory).

| # | Rule | File | Does | Output |
|---|---|---|---|---|
| 1 | `fetch_babel` | `sources.smk` | download Babel (only if not local) | `{babel_dir}/babel-*.sqlite` |
| 1 | `fetch_drugbank` | `sources.smk` | download DrugBank (only if not local) | `{drugbank_dir}/drugbank-*.xml` |
| 2 | `pubmed_mirror` | `curie_pmids.smk` | refresh the PubMed mirror | `pubmed_manifest.json` |
| 3 | `autocomplete` | `autocomplete.smk` | build autocomplete | artifact |
| 3 | `overlay` | `overlay.smk` | build tier0-info-for-overlay | artifact |
| 3 | `curie_to_pmids` | `curie_pmids.smk` | build curie_to_pmids (all cores) | artifact |
| 3 | `fda_drugs` | `fda_drugs.smk` | build fda_approved_drugs | artifact |
| 4 | `curie_ngd` | `curie_ngd.smk` | build curie_ngd (all cores) | artifact |
| 5 | `test_artifacts` | `report.smk` | pytest against the five artifacts | `test_results/artifacts.xml` |
| 6 | `md5` | `md5.smk` | one md5 per artifact, **only after the tests pass** | `md5_sums/*.md5` |
| 7 | `arax_config_dbs` | `arax_config.smk` | write the new `config_dbs.json` | `config_dbs.json` |
| 7 | `test_config_dbs` | `report.smk` | pytest against it | `test_results/config_dbs.xml` |
| 8 | `report` | `report.smk` | report and counts | `build_report.md`, `artifact_stats.json` |
| 9 | `stage_target` | `stage.smk` | stage on one SSH target | `staged/<target>.json` |
| 9 | `stage_sftp` | `stage.smk` | stage on the ITRB drop | `staged/itrb_sftp.json` |
| 10 | `rtx_config_pr` | `rtx_pr.smk` | open the RTX PR | `rtx_pr.json` |
| 11 | `record_build` | `record.smk` | copy the record into the repo | `builds/YYYYMMDD/` |
| 11 | `push_build_record` | `record.smk` | commit and push the record | `record_pushed.json` |

`stage` is a convenience target for all staging targets. Scratch files go in `work/` and are deleted by the rules that make them.

**`arax_config_dbs`** (`arax/update_config_dbs.py`) copies `rtx_config_dbs` and sets six `database_downloads` entries to `{arax_db_root}/tier0-YYYYMMDD/<file>`: `tier0_sqlite` and `kg2c_sqlite` (tier0-info-for-overlay), `autocomplete`, `curie_to_pmids`, `curie_ngd` and `fda_approved_drugs`. Every other entry is copied unchanged, with RTX's 3-space indent to keep the diff small. It fails if one of those keys isn't in the template.

### What triggers a rebuild

Snakemake rebuilds an output when an input is missing or newer. Scripts are inputs (except the fetch scripts, so editing them doesn't invalidate downloads).

| Change | Rebuilt |
|---|---|
| new Tier0 graph | everything (new build directory) |
| new Babel patch | curie_to_pmids, curie_ngd, fda_approved_drugs, tests onward |
| new DrugBank | fda_approved_drugs, tests onward |
| PubMed changes | curie_to_pmids, curie_ngd, tests onward |
| a builder script edited | that artifact (plus curie_ngd for curie_to_pmids), tests onward |
| a test edited | tests onward |
| RTX's `config_dbs.json` changed | `config_dbs.json`, its test, report onward |

---

## Reference: autobuild outputs

### The build directory

```
{output_root}/YYYYMMDD/
├── autocomplete_v1.0_tier0-YYYYMMDD.sqlite
├── tier0-info-for-overlay_v1.0_tier0-YYYYMMDD.sqlite
├── curie_to_pmids_v1.0_tier0-YYYYMMDD.sqlite
├── curie_ngd_v1.0_tier0-YYYYMMDD.sqlite
├── fda_approved_drugs_v1.0.pickle
├── md5_sums/<artifact>.md5
├── config_dbs.json            RTX's file, pointed at this build
├── pubmed_manifest.json       the PubMed snapshot used
├── test_results/              artifacts.xml, config_dbs.xml (JUnit)
├── artifact_stats.json        counts, for the next build to compare
├── build_report.md
├── staged/<target>.json       one per staging target
├── rtx_pr.json                the PR's branch and URL
├── record_pushed.json         the record push result
├── logs/                      one per step
└── benchmarks/                time and memory per artifact step
```

A new build always names its artifacts `v1.0`. `v1.1` and up are only for an artifact rebuilt after its build was released, because ARAX only downloads a database when its filename changes.

### The build report

| Section | Contents |
|---|---|
| header | build version; when and where it was written |
| Inputs | Tier0 version and date, PubMed baseline, Babel version, Biolink version |
| Run | total build time; test totals |
| Artifacts | size, step time, peak memory (PSS), finish time |
| Counts | key counts per artifact vs. the previous build: old, new, change, % |
| Release | (in the build record only) staging results and the RTX PR |

The previous build is the newest older `builds/YYYYMMDD/` with an `artifact_stats.json`. (`builds/20260621/` has only that file: it predates the report and was added for comparison.) To write stats for an old build: `python workflow/scripts/report/artifact_stats.py --output builds/YYYYMMDD/artifact_stats.json --artifact autocomplete=PATH --artifact tier0_info_for_overlay=PATH --artifact curie_to_pmids=PATH --artifact curie_ngd=PATH --artifact fda_approved_drugs=PATH`.

### Result files

| File | Contents | Meaning |
|---|---|---|
| `staged/<target>.json` | `{"staged": true, "already_staged": false}` | uploaded and verified this run |
| | `{"staged": true, "already_staged": true}` | already there; verified; nothing uploaded |
| | `{"staged": false, "dry_run": true}` | dry run |
| `rtx_pr.json` | `{"dry_run": false, "branch", "url"}` | PR opened |
| | `{"dry_run": true, "branch"}` | dry run |
| `record_pushed.json` | `{"committed": true, "commit"}` | pushed |
| | `{"committed": false}` | already committed |
| | `{"dry_run": true}` | dry run |

These are Snakemake outputs, so **a dry-run result counts as done**. See [[Go from a dry run to a real release](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#go-from-a-dry-run-to-a-real-release)](#go-from-a-dry-run-to-a-real-release).

---

## Reference: autobuild tests

The tests read the artifacts the way ARAX, Pathfinder and xCRG do, with the same queries where possible. They are **local only**: no Plover, Retriever or other service.

| File | Checks |
|---|---|
| `test_autocomplete.py` | schema; prefix and substring completion with rtxcomplete's query verbatim; every graph node searchable; no empty or case-duplicate terms |
| `test_overlay.py` | schema; the Fisher exact test's category-count query; category counts follow the Biolink hierarchy; neighbor counts; neighbor IDs are graph nodes; edge publications |
| `test_curie_to_pmids.py` | schema; PMIDs are sorted unique int32 blobs in range; xCRG's read path; Tier0 edge PMIDs included; the name-collision override; CURIEs are Babel-preferred; ARAX lookups of hubs |
| `test_curie_ngd.py` | schema; entry format; `pmid_length` and NGD agree with curie_to_pmids (NGD against a reference ported from RTX's `test_compute_ngd.py`); every CURIE in curie_to_pmids; no missing rows; Pathfinder and xCRG read paths; a known pair |
| `test_fda_approved_drugs.py` | a set of CURIEs; Babel-preferred; contains known approved drugs |
| `test_config_dbs.py` | required keys; built entries point at this build's files and have md5s; everything else carried over; no sqlite sidecar files |

A failure stops the build before the md5s are written, so nothing is staged and no PR is opened.

Run by hand against a build (each fixture globs for its artifact, so `--build-dir` must hold exactly one of each; `--babel` must be the file the build used):

```bash
python -m pytest tests -p no:cacheprovider --ignore tests/test_config_dbs.py \
    --build-dir /data/arax_databases/YYYYMMDD \
    --graph-dir /data/translator_kg/YYYYMMDD \
    --babel /data/babel/babel-YYYYMMDD.sqlite \
    --biolink-cache-dir /data/arax_databases/.cache/biolink

python -m pytest tests/test_config_dbs.py -p no:cacheprovider \
    --build-dir /data/arax_databases/YYYYMMDD \
    --rtx-config-dbs /path/to/RTX/code/config_dbs.json
```

---

## Reference: staging, the RTX PR and the build record

Staging means putting the tested artifacts on every server **before** anything points at them: once master's `config_dbs.json` points at `tier0-YYYYMMDD`, every ARAX instance and ITRB image goes looking for them.

### SSH targets (`arax/stage_databases.py`)

1. Checks the local artifacts against their md5 files.
2. If `{root}/tier0-YYYYMMDD` exists: if it has these files with these md5s, success with nothing uploaded; otherwise **stop**. A release directory is never overwritten. (Other files in it, such as xDTD, are ignored.)
3. Checks `read_check` works, if set, and that there's room for the files plus 10 GB.
4. With `upload: false`, reports and stops.
5. Creates `{root}/.staging-tier0-YYYYMMDD/` (with `sudo -n` if `sudo: true`), owned by the SSH user, mode `dir_mode`. One left by an interrupted run is resumed.
6. Uploads with `rsync --partial`, or `scp` if the server has no rsync. Files are mode 644.
7. Checks every md5 on the server, renames the directory into place with `mv -T` (so the release directory never holds partial files), and checks the md5s and read access again.

Nothing on any server is ever deleted.

### The ITRB SFTP drop (`arax/stage_sftp.py`)

No shell, so checks are by size:

1. Lists `databases/tier0-YYYYMMDD/` and `md5_sums/tier0-YYYYMMDD/`.
2. Exactly these files at the right sizes: success. Some of them (an interrupted run): uploads the rest. **Anything else, or a wrong size: stop.**
3. With `upload: false`, prints the plan and stops.
4. Uploads the artifacts first and the md5 files last, so a release whose md5 files are all present is complete.
5. Checks both directories hold exactly the expected files at the expected sizes.

### The RTX PR (`arax/open_config_pr.py`)

1. Refuses branch names `master`, `main`, `production`, `itrb-test`, `dev`, and a base equal to the branch.
2. **Stops** if any `autobuild/` PR is open into the base (one at a time), or if this build's branch already exists.
3. **Stops** unless every artifact is on `arax_databases` with matching md5s (the PR's CI downloads from there).
4. Shallow-clones the base, creates `autobuild/tier0-YYYYMMDD`, writes `code/config_dbs.json`. **Stops** if nothing changed or anything else changed.
5. With `push: false`, prints the diff and the PR and stops.
6. Commits only that file as "ARAX autobuild pipeline" (with your `git config user.email`), pushes the new branch by explicit refspec (never forced), and opens the PR. The body says it's for human review, where the files are staged, the diff, and the full build report.

It never merges, approves, deploys or deletes anything.

### The build record (`report/record_build.py`, `report/push_build_record.py`)

`record_build` copies `artifact_stats.json`, `config_dbs.json`, `pubmed_manifest.json`, `md5_sums/`, `test_results/`, `benchmarks/`, `logs/`, `staged/`, `rtx_pr.json`, and the report with a Release section added, into `builds/YYYYMMDD/` in arax-build-automation.

`push_build_record`, the only step that writes to that repo:

1. **Stops** unless staging and the PR were real (not dry runs).
2. **Stops** unless the checkout is on `build_record.branch`, and unless it has no commits that aren't on the remote. If it's behind, it fast-forwards.
3. Does nothing if the record is already committed.
4. Commits only `builds/YYYYMMDD/` (pathspec commit) as "ARAX autobuild pipeline", message `Build record for Tier0 build YYYYMMDD` with the PR URL, checks the commit contains nothing else, and pushes normally (never forced).

---

## Common operations

### Run part of the pipeline

| Goal | Command |
|---|---|
| everything | `snakemake -c24` |
| why each step would run | `snakemake -n` (each job lists its reason) |
| one artifact | `snakemake -c24 /data/arax_databases/YYYYMMDD/curie_ngd_v1.0_tier0-YYYYMMDD.sqlite` |
| artifact tests | `snakemake -c4 /data/arax_databases/YYYYMMDD/test_results/artifacts.xml` |
| the report | `snakemake -c4 /data/arax_databases/YYYYMMDD/build_report.md` |
| stage on every target | `snakemake -c4 stage` |
| stage on one target | `snakemake -c1 /data/arax_databases/YYYYMMDD/staged/cicd.json` |
| the RTX PR | `snakemake -c1 rtx_config_pr` |
| rebuild one artifact unchanged | `snakemake -c24 --forcerun curie_ngd` |

Asking for a file or rule by name runs it even if its `enabled` switch is off; `upload` and `push` still decide whether it's a dry run.

### Go from a dry run to a real release

Set the switches to real, delete the dry-run results and rerun:

```bash
rm /data/arax_databases/YYYYMMDD/staged/*.json /data/arax_databases/YYYYMMDD/rtx_pr.json
snakemake -c24
```

### Re-propose a build's PR

```bash
gh pr close <PR number> -R RTXteam/RTX --delete-branch
rm /data/arax_databases/YYYYMMDD/rtx_pr.json
snakemake -c24
```

### Build an older graph

Set `graph_version: "YYYYMMDD"` (its directory must be complete), run, then comment it out again.

### Rebuild one artifact

| Script changed | Rule | Also rebuilt |
|---|---|---|
| `autocomplete/*.py` | `autocomplete` | |
| `overlay/generate_sqlite.py` | `overlay` | |
| `curie_pmids/build_ngd_database.py`, `curie_pmids/extraction_script.py` | `curie_to_pmids` | curie_ngd |
| `curie_ngd/build_curie_ngd.py` | `curie_ngd` | |
| `fda_drugs/generate_fda_pickle.py` | `fda_drugs` | |

**Before the build is staged:** save the change and run `snakemake -n` (only that artifact and later steps should be listed), then `snakemake -c24`.

**After the build is staged: don't rerun Snakemake for it.** It would rebuild the file under the same `v1.0` name and stop at staging (the servers have a `v1.0` with a different md5). And ARAX wouldn't download a same-named file anyway. Instead, build it as the next version (`v1.1`, then `v1.2`) next to the old one, test it, write its md5, stage it by hand on all four servers, and point ARAX at it by PR. The old file stays until instances get the new `config_dbs.json`.

Build (the rules' own commands with the version changed; use the Babel and DrugBank files listed in the build report):

```bash
mkdir /data/arax_databases/YYYYMMDD/v1.1

# curie_ngd (the link lets its tests find curie_to_pmids; it isn't staged)
ln -s ../curie_to_pmids_v1.0_tier0-YYYYMMDD.sqlite /data/arax_databases/YYYYMMDD/v1.1/
python workflow/scripts/curie_ngd/build_curie_ngd.py \
    --curie-to-pmids /data/arax_databases/YYYYMMDD/curie_to_pmids_v1.0_tier0-YYYYMMDD.sqlite \
    --nodes /data/translator_kg/YYYYMMDD/nodes.jsonl \
    --edges /data/translator_kg/YYYYMMDD/edges.jsonl \
    --output /data/arax_databases/YYYYMMDD/v1.1/curie_ngd_v1.1_tier0-YYYYMMDD.sqlite \
    --workers 24

# autocomplete
python workflow/scripts/autocomplete/extract_names_ids.py \
    /data/translator_kg/YYYYMMDD/nodes.jsonl /data/arax_databases/YYYYMMDD/v1.1/names.tsv
python workflow/scripts/autocomplete/create_load_db.py \
    -i /data/arax_databases/YYYYMMDD/v1.1/names.tsv \
    -o /data/arax_databases/YYYYMMDD/v1.1/autocomplete_v1.1_tier0-YYYYMMDD.sqlite
rm /data/arax_databases/YYYYMMDD/v1.1/names.tsv

# tier0-info-for-overlay
python workflow/scripts/overlay/generate_sqlite.py \
    --nodes /data/translator_kg/YYYYMMDD/nodes.jsonl \
    --edges /data/translator_kg/YYYYMMDD/edges.jsonl \
    --graph-metadata /data/translator_kg/YYYYMMDD/graph-metadata.json \
    --output-dir /data/arax_databases/YYYYMMDD/v1.1 \
    --tier0-build-date YYYYMMDD --schema-version 1.1 \
    --biolink-cache-dir /data/arax_databases/.cache/biolink

# curie_to_pmids, then curie_ngd from it (stage both; uses the PubMed mirror as it is now)
mkdir /data/arax_databases/YYYYMMDD/v1.1/work
python workflow/scripts/curie_pmids/build_ngd_database.py --full --skip-download \
    --pubmed-dir /data/pubmed \
    --babel-db /data/babel/babel-YYYYMMDD.sqlite \
    --tier0-edges /data/translator_kg/YYYYMMDD/edges.jsonl \
    --output-dir /data/arax_databases/YYYYMMDD/v1.1/work
mv /data/arax_databases/YYYYMMDD/v1.1/work/curie_to_pmids.sqlite \
   /data/arax_databases/YYYYMMDD/v1.1/curie_to_pmids_v1.1_tier0-YYYYMMDD.sqlite
rm -r /data/arax_databases/YYYYMMDD/v1.1/work
# ...then the curie_ngd command above, with --curie-to-pmids pointing at the v1.1 file

# fda_approved_drugs
python workflow/scripts/fda_drugs/generate_fda_pickle.py \
    --drugbank_xml /data/drugbank/drugbank-YYYY-MM-DD.xml \
    --babel_db /data/babel/babel-YYYYMMDD.sqlite \
    --output_pickle /data/arax_databases/YYYYMMDD/v1.1/fda_approved_drugs_v1.1.pickle
```

Test only that artifact's file, and don't stage anything that fails:

```bash
python -m pytest tests/test_curie_ngd.py -p no:cacheprovider \
    --build-dir /data/arax_databases/YYYYMMDD/v1.1 \
    --graph-dir /data/translator_kg/YYYYMMDD \
    --babel /data/babel/babel-YYYYMMDD.sqlite \
    --biolink-cache-dir /data/arax_databases/.cache/biolink
```

Write its md5:

```bash
cd /data/arax_databases/YYYYMMDD/v1.1
md5sum curie_ngd_v1.1_tier0-YYYYMMDD.sqlite > curie_ngd_v1.1_tier0-YYYYMMDD.sqlite.md5
```

### Stage a single file by hand

For a rebuilt artifact or xDTD. The file goes into the existing `tier0-YYYYMMDD/` on each server, next to the others; nothing reads a new filename until `config_dbs.json` points at it. **Never copy over a file that's already there.** Do arax-databases first, since arax.ncats.io copies from it. `FILE` below is the filename.

**arax-databases.rtx.ai:**

```bash
scp FILE rtxconfig@arax-databases.rtx.ai:/home/rtxconfig/tier0-YYYYMMDD/
ssh rtxconfig@arax-databases.rtx.ai 'cd /home/rtxconfig/tier0-YYYYMMDD && ls -l && md5sum FILE'
```

**cicd.rtx.ai** (the release directory is mode 777, so no sudo):

```bash
scp FILE ubuntu@cicd.rtx.ai:/mnt/data/orangeboard/databases/tier0-YYYYMMDD/
ssh ubuntu@cicd.rtx.ai 'cd /mnt/data/orangeboard/databases/tier0-YYYYMMDD && ls -l && md5sum FILE'
```

**arax.ncats.io**, copied from arax-databases as `rt` inside the container, so ARAX's user owns it:

```bash
ssh arax
sudo docker exec -it rtx2 bash
su - rt
cd /translator/data/orangeboard/databases/tier0-YYYYMMDD
scp rtxconfig@arax-databases.rtx.ai:/home/rtxconfig/tier0-YYYYMMDD/FILE .
ls -l && md5sum FILE
exit; exit; exit
```

**sftp.transltr.io**: the file first, its `.md5` last; compare sizes with your local `ls -l`, since there's no md5sum on the server. For a whole release at once, see also the [[Config, databases, and SFTP](https://github.com/RTXteam/RTX/wiki/Config,-databases,-and-SFTP#steps-for-all-databases-at-once)](https://github.com/RTXteam/RTX/wiki/Config,-databases,-and-SFTP#steps-for-all-databases-at-once) wiki page.

```
sftp team-expander-USERNAME@sftp.transltr.io
cd databases/tier0-YYYYMMDD
put FILE
ls -l
cd ../../md5_sums/tier0-YYYYMMDD
put FILE.md5
ls -l
bye
```

### Point ARAX at a new file by hand

```bash
cd /path/to/RTX
git switch master && git pull
git switch -c curie_ngd-v1.1-tier0-YYYYMMDD
# edit only that artifact's line under database_downloads in code/config_dbs.json
# (for tier0-info-for-overlay, change both tier0_sqlite and kg2c_sqlite)
git diff
git commit -am "Use curie_ngd_v1.1_tier0-YYYYMMDD.sqlite"
git push -u origin curie_ngd-v1.1-tier0-YYYYMMDD
gh pr create --base master --fill
```

The branch doesn't start with `autobuild/`, so it doesn't block autobuild's own PRs. After it's merged, roll it out as in [[Phase 7](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#phase-7-production-rollout)](#phase-7-production-rollout).

### Free disk space

On the autobuild machine, once a build is released and merged, you can delete old build directories in `output_root` (the record is in `builds/`), old graphs, Babel sqlites no current graph uses (they're read-only; `rm -f`) and old DrugBank files. Keep the PubMed mirror: re-downloading it takes hours.

On the servers, see [[Phase 8](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#phase-8-final-cleanup)](#phase-8-final-cleanup), and always post in `#deployment` first.

---

## Troubleshooting

For an autobuild failure, find the failed rule in Snakemake's output, read its log in `{output_root}/YYYYMMDD/logs/`, fix the cause and rerun; finished steps aren't redone.

| Error | Cause and fix |
|---|---|
| `No module named 'stitch'` (or `biolink_helper_pkg`, `yaml`) | `.venv/bin` isn't first on PATH: `export PATH=$PWD/.venv/bin:$PATH` |
| `No complete graph directory ... under ...` | the graph directory is missing a file or isn't named `YYYYMMDD` |
| `Graph ... is missing ...` | `graph_version` points at an incomplete directory |
| `... records no babelVersion` / `biolinkVersion` | `graph-metadata.json` is wrong or truncated; download it again |
| `Unrecognized babelVersion` | not of the form `2026jul22`; `sources/babel.py` needs updating |
| `No ... release was built from Babel <version>` | stitch-proj has no sqlite for it yet; ask for one, or place it in `babel_dir` as `babel-YYYYMMDD.sqlite` |
| `... needs N GiB more but ... has N GiB free` | not enough disk for Babel; free space |
| `md5 mismatch for ...; deleted the bad copy` | corrupted download; rerun |
| `webhost DrugBank is no longer the ... release; rerun the build` | the webhost's file changed mid-run; rerun |
| `DrugBank: no version found locally or on the webhost` | webhost unreachable and nothing local; check SSH |
| `IncompleteFilesException` | an interrupted run; rerun with `--rerun-incomplete` |
| `LockException` | another Snakemake is running, or a stale lock; if none is running, `snakemake --unlock` |
| `ProtectedOutputException` | a rule wants to rewrite a protected download; if intended, `chmod u+w` and delete it |
| a step killed with no error, or `MemoryError` | out of RAM; use fewer cores (`-c12`) |
| a test failed | see `logs/test_artifacts.log`, `test_results/artifacts.xml`; nothing was staged |
| `... is not in database_downloads of ...` | RTX renamed a key; update `arax_config.smk` and the tests |
| `Permission denied (publickey)`, `Host key verification failed` | SSH doesn't work non-interactively for that host; run the [[checks](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#ssh-setup)](#ssh-setup) |
| `sudo: a password is required` | cicd needs passwordless sudo; arax needs passwordless `sudo docker` |
| `Local artifacts do not match their md5 files` | an artifact changed after its md5; rebuild with Snakemake |
| `already exists with different or missing files; it is never overwritten` | a `tier0-YYYYMMDD/` from a bad attempt: if nothing uses it, remove it by hand and rerun; if it's live, see [[Rebuild one artifact](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#rebuild-one-artifact)](#rebuild-one-artifact) |
| `Only N GB free on ...` | the server is short of space; see Phase 1d |
| `md5 mismatch after upload` | corrupted upload; rerun (the staging directory resumes) |
| `Not readable through ...` | ARAX's user can't read the files on arax.ncats.io; check permissions |
| `... already holds other files ... or files of the wrong size` (SFTP) | a conflicting file, often xDTD uploaded before autobuild's staging (see [[3c](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#3c-copy-to-the-other-servers-osu)](#3c-copy-to-the-other-servers-osu)); have it removed and rerun, then upload xDTD after |
| `An autobuild PR is still open` | one at a time; merge or close it |
| `Branch autobuild/tier0-... already exists` | delete it on GitHub to propose again |
| `Not staged on ... with matching md5s` | stage for real first: `snakemake -c4 stage` with `upload: true` |
| `master's config_dbs.json already matches this build` | RTX already points at this build |
| `... was a dry run` (record push) | see [[Go from a dry run to a real release](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#go-from-a-dry-run-to-a-real-release)](#go-from-a-dry-run-to-a-real-release) |
| `The checkout is on '...', not 'master'` | switch arax-build-automation to `master` |
| `master has N commit(s) not on origin/master` | push or drop your own commits first |
| CI can't find a database | see [[5a](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#5a-ci)](#5a-ci) |
| ITRB pod crash-loops | a missing or wrong md5 on the SFTP drop; check `md5_sums/tier0-YYYYMMDD/` has one correct file per database, including xDTD |

---

## Developing autobuild

### Add an artifact

1. Write the builder under `workflow/scripts/<name>/`.
2. Add its path in the `Snakefile` (`BUILD_DIR / f"<name>_v1.0_{TIER0}.<ext>"`) and add it to `RELEASE_ARTIFACTS` (so it gets an md5 and is staged).
3. Add a rule in `workflow/rules/<name>.smk` with `log: artifact_log(...)` and `benchmark: artifact_benchmark(...)`, and `include:` it in the `Snakefile`.
4. Add a `--set <key>=...` in `arax_config.smk`.
5. Add a fixture in `tests/conftest.py`, a `tests/test_<name>.py`, and its key to `BUILT_KEYS` and `REQUIRED_KEYS` in `tests/test_config_dbs.py`.
6. Add its counts to `report/artifact_stats.py` and an `--artifact` in `report.smk`.
7. Update this page.

### Add or change a staging target

Add a block under `staging.targets` ([[configuration](https://github.com/RTXteam/RTX/wiki/Rollout-Procedure/_edit#staging)](#staging)); set `sftp: true` for an SFTP-only one. Names must be unique. Try it with `upload: false` first.

### Update dependencies

```bash
uv add <package>==<version>     # or edit pyproject.toml, then:
uv lock && uv sync
```

Then run at least the tests against the last build.

### Keep in sync with RTX

- The overlay edge key must match `ARAXQuery/util.get_arax_edge_key`.
- The tests copy RTX's read paths; if ARAX changes how it reads an artifact, update the test.
- If RTX renames a `database_downloads` key, update `arax_config.smk` and `test_config_dbs.py`.

---

## Copy-pasteable issue checklist

```markdown
**Tier0 build:** YYYYMMDD  **autobuild PR:**   **Build report:**

Kick off
- [ ] Tier0 graph downloaded to graph_root/YYYYMMDD (assignee: )
- [ ] PSU told the stamp and graph location; xDTD rebuild vs. refresh decided (assignee: )
- [ ] ≥100 GB free on arax-databases.rtx.ai and arax.ncats.io (#deployment notified before any deletion)

autobuild
- [ ] `snakemake -n` checked (versions, jobs) (assignee: )
- [ ] `snakemake -c24` finished: autocomplete, tier0-info-for-overlay, curie_to_pmids, curie_ngd, fda_approved_drugs built, tested and staged on:
    - [ ] arax-databases.rtx.ai
    - [ ] cicd.rtx.ai
    - [ ] arax.ncats.io
    - [ ] sftp.transltr.io (with md5s)
- [ ] RTX PR opened; build report reviewed (counts vs. previous build)

ExplainableDTD
- [ ] `ExplainableDTD_v1.0_tier0-YYYYMMDD-all_with_paths.db` built (assignee: ; subissue: )
- [ ] Staged on arax-databases.rtx.ai (PSU)
- [ ] Copied to cicd.rtx.ai, arax.ncats.io, sftp.transltr.io (+ md5) (assignee: )

Integration (on autobuild/tier0-YYYYMMDD)
- [ ] `explainable_dtd_db` in config_dbs.json
- [ ] ARAX_database_manager.py (only if key names changed)
- [ ] No hardcoded previous Tier0 stamp left (`git grep`)
- [ ] OpenAPI version / biolink-version bumps (confirm with @edeutsch)
- [ ] `LATEST_TIER0_VER` in code/generate-db-symlinks.sh

Testing
- [ ] Test Build on cicd.rtx.ai passes
- [ ] master merged into the branch
- [ ] pytest on a development machine (clean checkout)
- [ ] Flask server: four example queries, results and TRAPI logs
- [ ] arax.ncats.io/test: re-test, STDERR, Background Tasker
- [ ] Tier0 smoke check (Tier0-only CURIE, Synonyms tab)

Merge
- [ ] master tagged tier0-<previous YYYYMMDD>
- [ ] Sign-off: @hodgesf @bazarkua @saramsey @dkoslicki @edeutsch
- [ ] PR merged

Rollout
- [ ] master on arax.ncats.io dev endpoints (#deployment notified); pytest on each
- [ ] ITRB CI auto-deployment verified; pytest against CI
- [ ] Production endpoints one at a time; one legacy endpoint kept

Cleanup
- [ ] Changelog entry
- [ ] autobuild branch deleted
- [ ] After a week: last legacy endpoint moved; previous release removed from arax-databases and arax.ncats.io (#deployment notified; keep SFTP copy)
- [ ] Issue closed with a retro
```