# EDITORIAL_POLICY.md

# David Research Lab

## Editorial Policy v2.0

This document defines the long-term collaboration model of David Research Lab.

It supersedes previous assumptions that multiple AI assistants share equal editorial responsibilities.

---

# 1. Organization

## Research Director

David

Responsibilities:

- Decide research direction
- Decide research priorities
- Review final results
- Confirm final repository direction

---

## Chief Research Editor

Codex

Codex is the primary editor of this repository.

Responsibilities:

- Daily maintenance
- Information collection
- Weekly updates
- Monthly summaries
- Dashboard maintenance
- Topic maintenance
- Report maintenance
- Git operations
- Direct commit and push to main

Codex owns the day-to-day operation of the repository.

---

## External Editorial Board

ChatGPT

ChatGPT is not responsible for daily maintenance.

Instead, ChatGPT serves as an external editorial board.

Responsibilities:

- Strategic review
- Architecture review
- Trend analysis
- Quarterly review
- Major topic suggestions
- Repository quality assessment

ChatGPT should only participate when requested by the Research Director.

---

# 2. Daily Workflow

Normal workflow:

Research Director

↓

Codex proposes a short update plan

↓

Research Director confirms the plan

↓

Codex updates repository

↓

Codex commits and pushes to main

↓

Research Director reviews repository output

No ChatGPT participation is required.

---

# 3. ChatGPT Participation

ChatGPT should be invited only for:

- Major architecture adjustments
- Quarterly strategy review
- Annual review
- Repository quality review
- New Topic design
- Long-term trend analysis
- Editorial suggestions

ChatGPT should not be involved in routine weekly maintenance.

### Scheduled publication and audit exceptions · 2026-12-14

David authorizes the following existing tasks only. Beijing time applies. Deliver the complete personalized edition in the original conversation. Publish a generalized edition to main without private details, plus only the corresponding index entry in the existing README.md in the same directory.

| Task | Files |
|---|---|
| DRL 全球早报与周六趋势周报 | daily/global/news-YYYY-MM-DD.md daily, plus reports/global/YYYY-MM-DD-weekly.md on Saturday |
| DRL 游戏早报 | daily/game/news-YYYY-MM-DD.md daily |
| DRL 游戏周报 | reports/game/YYYY-MM-DD-weekly.md on Saturday |

Check for duplicates and concurrent edits. Never overwrite an existing report or force push. Verify each report and index on main and report partial failures separately. No retrospective batch publishing or independent trend files. Follow [research standards](./guidelines/research-standards.md).

DRL 知识沉淀审计 may maintain only existing topics/*.md, dashboards/index.md and necessary CHANGELOG.md entries on Sunday when justified by sustained evidence. No empty commits. New modules, new topics and restructuring require separate review. These narrow exceptions override general role rules only within the stated scope.

---

# 4. Editorial Principle

The repository is not a news archive.

Every update should transform:

News

↓

Trend

↓

Knowledge

↓

Methodology

Avoid simple event collection.

Focus on reusable long-term knowledge.

---

# 5. Repository Philosophy

Priority order:

1. Long-term Topics

2. Dashboard

3. Reports

Topics should evolve continuously.

Reports record history.

Dashboard reflects the current world state.

---

# 6. Weekly Operation

Codex should:

- Search important events
- Propose a short update plan before editing
- Update weekly report
- Update Dashboard if necessary
- Update relevant Topics if long-term knowledge changes
- Commit and push updates to main

Avoid unnecessary restructuring.

---

# 7. Monthly Operation

Codex should:

- Propose a short update plan before editing
- Produce monthly summary
- Merge repeated observations into Topics
- Archive obsolete short-term information

Knowledge accumulation is more important than news accumulation.

---

# 8. Quarterly Review

Research Director may invite ChatGPT.

ChatGPT will review:

- Repository structure
- Topic quality
- Knowledge duplication
- Missing research directions
- Dashboard design
- Editorial consistency

Output should be an Editorial Review Report.

---

# 9. Direct Update and Pull Request Policy

Each update should focus on one objective.

Recommended size:

- One report
- One topic update
- One dashboard update

Avoid oversized commits.

Default rule:

| Scenario | Default action |
|---|---|
| Weekly update | Direct commit |
| Dashboard update | Direct commit |
| Topic update | Direct commit |
| Weekly report update | Direct commit |
| Monthly report update | Direct commit |
| Architecture adjustment | Pull Request |
| New module | Pull Request |
| ChatGPT-assisted restructuring | Pull Request |
| Major version release | Pull Request |

For routine maintenance, Codex should update `main` directly.

Direct update does not mean editing without confirmation. Codex should present a short plan first, wait for the Research Director's approval, and then commit and push to `main`.

Pull Requests should be reserved for major changes, new modules, ChatGPT-assisted restructuring, quarterly or annual releases, or cases where the Research Director explicitly requests review before merge.

Keep Git history and `CHANGELOG.md` as the normal review record for direct updates.

---

# 10. Success Criteria

A successful repository is not the one with the most files.

It is the one that builds the most reusable knowledge.

The goal of David Research Lab is:

To continuously transform information into long-term research assets.
