# Patch Priority Tiers for BigFix

> **Disclaimer:** This content is for reference only. It is a simple example, not a replacement for the BigFix documentation. Always refer to the official [BigFix documentation](https://help.hcl-software.com/bigfix/). Test everything in a lab before using it in production.

Patch Priority Tiers puts every system into one of three tiers with one client setting, `_Custom_PatchTier`. A BigFix UI Scripted Report then shows whether each system is keeping to its tier's patch cadence, with KEV exposure, compliance checklist scores (CIS, DISA STIG, NIST or your own custom checklist) and required software checked against any BigFix property, such as an EDR agent that must be running or an application that must be at least a given version. The same code also runs as a Web Reports custom report and as a Console dashboard.

Features:

- Light and dark mode (follows your OS setting until you pick one)
- Click almost anything (headline tiles, tier cards, deadline boxes, chart bars, group table cells) to drill into the matching systems or open items
- Minimize any section (Tiers, chart, Compliance by computer group, Systems, Open items); the report remembers your choice
- KPI tiles, a cadence ring per tier and an overdue-by-tier chart
- Counts only patches that have a CVE by default (switch it off in **Configure**)
- Search across Fixlet name, CVE, system and site
- A computer group filter for the whole report, and a **Compliance by computer group** table (patch cadence, overdue items, compliance and required software per group)
- Select open items and **Deploy selected**: in the BigFix UI this creates a deployment directly; in the Console it opens the Take Action dialog. The Console can also build a baseline from the selection

![Patch Priority Tiers report tracking a CVE](images/026-cve-tracking.png)

| Tier | Setting value | Use for | KEV | Critical | Other | Compliance |
| --- | --- | --- | --- | --- | --- | --- |
| Tier 1 | `Tier1-Critical` | DMZ, internet-facing, major applications | 2 days | 7 days | 7 days | 95% passing |
| Tier 2 | `Tier2-Recoverable` | Secondary apps you can restore from backup | 7 days | 14 days | 30 days | Not tracked |
| Tier 3 | `Tier3-Standard` | Everything else | 30 days | 30 days | 30 days | Not tracked |

The targets are examples. Change them in the dashboard's **Configure** panel.

## Contents

| Path | What it is |
| --- | --- |
| `content/Task_Set_Patch_Priority_Tier_1.bes` to `_3.bes` | Tasks that set the tier |
| `content/Task_Clear_Patch_Priority_Tier.bes` | Task that removes the tier |
| `content/Analysis_Patch_Priority_Tiers.bes` | Patch Priority Tiers analysis: reports every `_Custom*` setting as `name=value`, plus the agent checks *Patch Priority Tiers - CrowdStrike Falcon* and *Patch Priority Tiers - Microsoft Defender* |
| `content/ComputerGroup_Patch_Tier_1.bes` to `_3.bes` | Automatic computer groups, one per tier |
| `dashboards/PatchPriorityTiers_ScriptedReport.html` | BigFix UI Scripted Report: paste into **Reporting** > **Scripted Reports** |
| `dashboards/PatchPriorityTiers_WebReports.html` | Same code, for Web Reports **Explore Data** > **Custom** (optional) |
| `dashboards/PatchPriorityTiers.ojo` | Console dashboard: add as a file to a custom site. Adds Fixlet links, direct baseline import and Take Action |
| `relevance/` | The session relevance the dashboards run, and an example alert report |

## Requirements

- BigFix Platform with the Console and Web Reports
- KEV Content Pack add-on (sites named *Known Exploited Vulnerabilities Content Pack for ...*)
- BigFix Compliance checklist sites for the compliance target (for example *CIS Checklist ...* or *STIG Checklist ...*), or a custom checklist site
- BigFix UI with Scripted Reports enabled: in `AppConfig.yaml` under `Settings`, set `AllowCustomJsonDefinitionReportsView`, `AllowCustomJsonDefinitionReportsCreation`, `AllowCustomJsonDefinitionReportsExecution` and `AllowUseQna` to `true`, restart the BES UI service, and give your role **Can use scripted reports**
- For the optional Web Reports version: `AllowCustomReportCreation=1`, and `AllowCustomReportExecution=1` from 11.0.3

## Quick start

1. Import the files in `content/` into a custom site with **File** > **Import** in the Console.
2. Activate the **Patch Priority Tiers** analysis.
3. Run a tier task against a few systems.
4. In the BigFix UI, go to **Reporting** > **Scripted Reports**, paste `dashboards/PatchPriorityTiers_ScriptedReport.html`, click **View report**, then **Save Report**.
5. Optional: add `dashboards/PatchPriorityTiers.ojo` to your custom site for the Console version, which can import baselines directly and take action on selected Fixlets.

## Screenshots

Every setup step has a screenshot in [`images/`](images). System names, user names and paths from the author's lab are blurred. A few were taken on earlier versions of the report, so labels and version numbers can differ slightly from what you see.

| Open items filtered to one tier | Deploy panel with the review gate | Console dashboard |
| --- | --- | --- |
| ![Open items](images/027-open-items.png) | ![Deploy review gate](images/029-deploy-review-gate.png) | ![Console dashboard](images/034-console-dashboard.png) |

<details><summary>All screenshots</summary>

| # | Shows |
| --- | --- |
| [001](images/001-repo-page.png) | Repo page |
| [002](images/002-repo-folder.png) | Repo folder |
| [003](images/003-download-zip.png) | Download zip |
| [004](images/004-extract-all.png) | Extract all |
| [005](images/005-extract-dialog.png) | Extract dialog |
| [006](images/006-console-import.png) | Console import |
| [007](images/007-select-bes-files.png) | Select bes files |
| [008](images/008-import-create-in-site.png) | Import create in site |
| [009](images/009-analyses-node.png) | Analyses node |
| [010](images/010-analysis-activated.png) | Analysis activated |
| [011](images/011-task-details.png) | Task details |
| [012](images/012-take-action-target.png) | Take action target |
| [012a](images/012a-notepad-run-as-admin.png) | Notepad run as admin |
| [012b](images/012b-uac-prompt.png) | Uac prompt |
| [012c](images/012c-notepad-file-open.png) | Notepad file open |
| [012d](images/012d-appconfig-path.png) | Appconfig path |
| [013](images/013-open-with-notepad.png) | Open with notepad |
| [014](images/014-appconfig-settings.png) | Appconfig settings |
| [015](images/015-restart-bes-ui-service.png) | Restart bes ui service |
| [016](images/016-scripted-reports-menu.png) | Scripted reports menu |
| [017](images/017-paste-report-code.png) | Paste report code |
| [018](images/018-save-report.png) | Save report |
| [019](images/019-report-header.png) | Report header |
| [020](images/020-configure-tiers.png) | Configure tiers |
| [021](images/021-compliance-checklists.png) | Compliance checklists |
| [022](images/022-software-check-picker.png) | Software check picker |
| [023](images/023-software-checks.png) | Software checks |
| [024](images/024-export-report.png) | Export report |
| [025](images/025-editor-pasted-code.png) | Editor pasted code |
| [026](images/026-cve-tracking.png) | Cve tracking |
| [027](images/027-open-items.png) | Open items |
| [028](images/028-deploy-panel.png) | Deploy panel |
| [029](images/029-deploy-review-gate.png) | Deploy review gate |
| [030](images/030-add-files-to-site-menu.png) | Add files to site menu |
| [031](images/031-open-ojo.png) | Open ojo |
| [032](images/032-add-files-to-site-dialog.png) | Add files to site dialog |
| [033](images/033-dashboards-node.png) | Dashboards node |
| [034](images/034-console-dashboard.png) | Console dashboard |
| [035](images/035-report-overview.png) | Report overview |
| [036](images/036-tasks-node.png) | Tasks node |
| [037](images/037-tier1-task.png) | Tier1 task |
| [038](images/038-analysis-results.png) | Analysis results |
| [039](images/039-tier-groups.png) | Tier groups |
| [040](images/040-github-copy-raw.png) | Github copy raw |
| [041](images/041-code-selected.png) | Code selected |
| [042](images/042-cve-multi-select.png) | Cve multi select |
| [043](images/043-create-baseline-panel.png) | Create baseline panel |
| [044](images/044-console-create-baseline.png) | Console create baseline |
| [045](images/045-report-overview.png) | Report overview |
| [046](images/046-remediated-in-buttons.png) | Remediated in buttons |

</details>

## Compliance frameworks

In **Configure** > **Compliance checklists**, each framework matches checklist sites by name. A site counts when its name contains any of the comma-separated text, not case-sensitive. The defaults are CIS (`CIS Checklist`), DISA STIG (`STIG Checklist, DISA STIG`) and NIST (`NIST`). For a custom checklist, add a framework and enter your custom site's name. The report reads checklist sites whose names contain *checklist*, *stig*, *nist* or *scap*, plus every custom site.

## Failing compliance checks

In **Open items**, set **Type** to **Compliance checks (failing)**, or click a compliance chip on a system (for example **CIS 44%**), to list the failing checks from the enabled frameworks' checklist sites. They load live when you ask for them, through the BigFix UI API or in the Console, because a large estate can have thousands. They aren't available in Web Reports. Checks that have a remediation action can be ticked and deployed like patches; checks without one show a dash.

## Required software

In **Configure** > **Required software and agents**, pick any analysis and property on your server (the list shows properties of activated analyses and global properties), then choose a check:

| Check | Passes when |
| --- | --- |
| Installed | The property has a value other than *Not installed*, *none* or *N/A* |
| Equals | A value equals the text you enter, for example `Running` |
| Version at least | The version in the value is at least the minimum you enter. Leave the minimum empty to compare with the newest version found on your tiered systems. The report shows the installed version and marks it out of date |

Checks that share a **Group** pass when any one of them passes, for example CrowdStrike Falcon or Microsoft Defender in group `EDR`. Checks without a group must each pass. Tick **Require software** on the tiers where missing or out-of-date software should make a system **At risk**.

The analysis ships two example properties, *Patch Priority Tiers - CrowdStrike Falcon* and *Patch Priority Tiers - Microsoft Defender*. Their detection relevance (service names, paths and process names) is an example; check it against the vendors' documentation.

In the BigFix UI and Web Reports, the report only has data for the properties saved in its code. After you add or change a check, click **Export report with these settings**, copy the whole output, select all the old code in the Editor, paste over it, then save the report. The report shows a warning when a check isn't in its data yet. The Console dashboard reads the properties live.

## Deploying from the report

**BigFix UI Scripted Report:** tick items in **Open items** (or **Select all shown**), click **Deploy selected**, check the summary of Fixlets and systems, then click **Deploy now**. The report creates one deployment (a Multiple Action Group) through the BigFix UI's own API, the same call the Fixlets Explorer Deploy wizard makes (`/api/bfprox/v2/deployment/createMultipleActionGroup`). It runs as the signed-in user, with that user's permissions. Choose the **Targets**: the systems with the selected items, every system in one or more tiers, a computer group, specific systems picked from a searchable list, or any mix. Each Fixlet runs only where it's relevant. Choose when it runs: start now or at a date and time, and end after a set time, at a date and time, or never. Times are each system's local time unless you tick **Times are UTC**. Follow it under **Deployments**.

This works because a Scripted Report runs in a same-origin frame of the BigFix UI. It doesn't work in Web Reports. The API isn't a documented, supported interface, so check it after BigFix UI upgrades. This was tested by the author on BigFix UI build 2026.10 by capturing the Deploy wizard's request, not by deploying from the report.

In the BigFix UI the report also reads software checks and the property list live, so new checks show without the export step.

**Console dashboard:** **Deploy selected** opens the Take Action dialog with one Multiple Action Group. **Create baseline from selected** imports a baseline into the custom site you name. Neither was tested by the author in a Console.

## Tracking a CVE or zero-day

Use **CVEs or patches** above the summary to follow specific vulnerabilities, such as a zero-day, across the estate.

1. Type part of a CVE (for example `CVE-2026-1052`). A checkbox list shows every matching CVE in your data, with how many systems are exposed and how many have fixed it.
2. Tick one or more CVEs. To match patch names instead (for example `KB5070`), type the text and click **Add typed text**.
3. Every section narrows to the systems the selection affects. A box at the top shows the percent of affected systems fully remediated, how many are still exposed, and a chip per tier. Click a tier chip to open that tier's open items, then select them and deploy.

A system counts as affected if it needs a matching patch now, or BigFix saw it needed and then fixed. A system patched some other way before the content arrived isn't counted. **Clear all** returns to the normal view.

## Percent remediated

Each tier's ring shows patches fixed divided by (fixed + still needed) across the tier's systems. **Remediated in**, at the top of the report, sets the window for "fixed": 1 day, 7 days, 30 days (default), Quarter, 6 months, Year or All time. "Still needed" is always everything open now, however old. So "29% remediated (last 30 days)" means: of everything that needed patching at any point in the last 30 days, 29% is now installed. The window is saved with your settings and included when you export the report. A patch counts as fixed when BigFix saw it needed (relevant) and it later stopped being needed (`remediated flag of <bes fixlet result>`), however it was installed. Patches that were never relevant on a system, such as ones a later cumulative update replaced first, aren't counted. With **CVE only** on, both counts use only patches with a CVE.

## How it works

- Days relevant comes from `first became relevant of result (computer, fixlet)`.
- Items are open Fixlets from the KEV Content Pack sites that carry a CVE, plus Fixlets from sites starting with *Patches for* or *Updates for*. Fixlets with "superseded" in the name are left out.
- Compliance per framework is `1 - failing checks / checks in the matching checklist sites the system subscribes to`. Only Fixlets count as checks; the sites' analyses don't. It's an approximation, because the total counts checks that may not apply to the system.
- The session relevance was tested on BigFix Platform 11. The client relevance in the tasks, analysis and groups wasn't tested by the author; test it with BigFix Query first.

## Status rules

| Status | Item | System |
| --- | --- | --- |
| Overdue | Relevant longer than its target | Any overdue item |
| At risk | | No overdue items, but a tracked framework is below target or a required agent is missing |
| Due soon | At 75% of its target or more | Any due-soon item, none overdue |
| On track | Under 75% of its target | Open items, none due |
| Up to date | | No open items |

## Versions

The version shows next to the title in the report. Re-paste the report code when it changes.

| Version | Changes |
| --- | --- |
| v2.28 (2026-12-23) | **Computer** search box at the top: type part of a computer name (or pick one from the list) and every section narrows to the matching computers. Works together with Computer group. **Clear** or **Show all systems** resets it |
| v2.27 (2026-12-23) | **Remediated in** is now a row of buttons: 1 day, 7 days, 30 days, Quarter, 6 months, Year, All time. The window is measured in hours, so 1 day means the last 24 hours |
| v2.26 (2026-12-23) | **Remediated in** picker at the top (last 7, 30, 90 or 180 days, 12 months, or all time, default 30 days). Percent remediated = patches fixed in that window / (fixed in that window + still needed), and every card and the CVE tracking box say which window. Patches whose CVE list is "Unspecified" no longer count as having a CVE |
| v2.25 (2026-12-22) | Fixlet viewer in the BigFix UI: click a Fixlet name in Open items, or **View description and actions** in the deploy review, to read the Fixlet's description and each action's script in a pop-up (the description is shown in a sandboxed frame) |
| v2.24 (2026-12-22) | Fixlets with no default action (most KEV Fixlets) are marked **Review before deploying**, with a Type filter for them. Deploying them asks you to review each Fixlet, pick its action and confirm before **Deploy now** appears. The Console dashboard notes them in the Take Action and baseline messages |
| v2.23 (2026-12-22) | Deploy fix: Fixlets with no default action (most KEV Fixlets) now deploy their first action, for example "Action 1", instead of a non-existent "Action1" that BigFix refused with HTTP 500 |
| v2.22 (2026-12-22) | **Export report with these settings** (was Export settings for all users) now writes the whole report, or in the Console the whole .ojo file, with your settings built in, so it replaces the old code in one paste |
| v2.21 (2026-12-22) | Console baselines now show as synchronized with their source Fixlets: component relevance uses the Console's own nesting of the Fixlet's clauses |
| v2.20 (2026-12-22) | Console baseline import fixed: each component now has one Relevance element (the Fixlet's clauses joined with AND), as BES.xsd requires |
| v2.19 (2026-12-22) | Console dashboard works with the Console's Internet Explorer engine: asks for the newest document mode, light theme with plain colors, flex layout fallbacks, a Promise stand-in, and a message if the Console uses an old mode |
| v2.18 (2026-12-22) | Clicking a tier card opens that tier's open items; Systems and Open items always stay on the same tier after any drill |
| v2.17 (2026-12-22) | Tier chips in the tracking box open that tier's open items; "past deadline" opens only the overdue ones |
| v2.16 (2026-12-22) | Track several CVEs or patches at once: search, tick the CVEs you want (each shows systems exposed and fixed), or add patch-name text |
| v2.15 (2026-12-22) | CVE or patch tracking at the top: narrows every section to one CVE or patch and shows percent of affected systems remediated, by tier, with drill-downs |
| v2.14 (2026-12-22) | Tier rings show percent remediated: patches BigFix saw needed and then fixed, divided by fixed plus still needed. Adds the remediated.relevance data block |
| v2.13 (2026-12-22) | Required software list (system, software, what was found, rule, result); software tiles, cells and chips open it |
| v2.12 (2026-12-22) | Restart column and filter in Open items (from the Fixlet action: requires or may require restart); deploy summary warns about restarts |
| v2.11 (2026-12-22) | Clear banner when a computer group filter is on; groups picked by clicking a table cell are not remembered |
| v2.10 (2026-12-22) | Group table numbers styled as links with hover text; Avg compliance per group uses every system with checklist data |
| v2.9 (2026-12-22) | Failing compliance checks in Open items (Type: Compliance checks), loaded on demand; click a compliance chip or the group Compliance checks cell to see them; checks with a remediation action can be deployed |
| v2.8 (2026-12-22) | Systems table: click Overdue, Due soon, Open, Oldest, Status or Tier to drill in |
| v2.7 (2026-12-22) | Drill-down: click a tile, tier card, deadline box, chart bar or group cell to open the matching systems or items; Compliance checks column (failing of total) in Compliance by computer group |
| v2.6 (2026-12-22) | Tier cards show the patch deadlines (KEV, Critical, Other) in large type with overdue counts and the next deadline |
| v2.5 (2026-12-22) | Minimizable sections, with Minimize all and Expand all |
| v2.4 (2026-12-22) | Patches needed column in Compliance by computer group |
| v2.3 (2026-12-22) | Computer group filter and Compliance by computer group table |
| v2.2 (2026-12-22) | Deploy targets: selected items' systems, whole tiers, a computer group or picked systems |
| v2.1 (2026-12-22) | Schedule options on **Deploy selected** (start now or at a time, end after a period, at a time or never, UTC); version badge |
| v2.0 (2026-12-22) | **Deploy selected** in the BigFix UI; live software checks and property picker in the BigFix UI |
| v1.x (2026-12-22) | Tiers, KEV and patch cadence, compliance frameworks (CIS, DISA STIG, NIST, custom), software and version checks, dark mode, search, CVE-only default, Console baselines and Take Action, email alert report |

