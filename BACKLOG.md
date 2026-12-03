# Clinicals: Project Backlog and Work Log

**Project:** Who Is in the Trial? Exploring Demographic Representation in Clinical Trials
**Team:** Woosik Kim, Sanjana, Saurabi, Sneha
**Live site:** https://woosik-study.github.io/clinicals
**Repo:** https://github.com/woosik-study/clinicals
**Sources:** [RESEARCH.md](RESEARCH.md)
**Data snapshot:** the files in this repo were pulled 11/4/2026. The live site refreshes its trial data every day once the daily refresh is turned on, and shows its own "Data last updated" time (see section 3).

This file tracks what we have done, how we did it, and what is left. Update it whenever a task moves. It is the source for our final presentation.

---

## 1. Status board

**Roles**
- **Woosik:** trial data and charts
- **Saurabi:** prevalence data and resource list
- **Sanjana:** site structure and existing tools comparison
- **Sneha:** research and explainers

| Task | Owner | Planned | Status | Notes |
|---|---|---|---|---|
| Week 4 progress update | All | Week 4 | ❌ Not submitted, scored 0. Emailed professor 11/11 | |
| Week 5 progress update | All | Week 5 | ❌ Not submitted, scored 0. Emailed professor 11/11 | |
| Week 6 progress update | All | Week 6 | ❌ Not submitted, scored 0. Emailed professor 11/11 | |
| Confirm 4 conditions | All | Week 6 | ❌ Not started | Alzheimer's is an optional 5th |
| Tell the group if your research part is done | All | Week 6 | ❌ Not started | |
| Weekly progress update | All | Every week | 🔁 Ongoing | |
| Abstract | All | Week 3 | ❌ Not submitted, scored 0. Emailed professor 11/11 | |
| Group charter | All | Week 3 to 4 | ✅ Done | |
| Research: ClinicalTrials.gov API and data fields | Woosik | Week 4 to 5 | ✅ Done | Used to build the data pipeline |
| Research: FDA Snapshots and existing tools | Sanjana | Week 4 to 5 | ✅ Done 11/6 | 7 sources and a draft comparison table in [RESEARCH.md](RESEARCH.md) |
| Research: Disease prevalence data (CDC, NCI) | Saurabi | Week 4 to 5 | ❓ Confirm | |
| Research: Trial diversity studies and PPR | Sneha | Finish Week 6 | ❓ Confirm | |
| Pick conditions | All | Week 5 to 6 | ✅ Proposed | Breast cancer, prostate cancer, type 2 diabetes, heart failure. Team to confirm (see above). |
| Pull and clean trial demographic data | Woosik | Week 5 to 6 | ✅ Done 11/4 | 4,494 rows, 4,415 unique trials |
| Count trials that did not report race | Woosik | Week 6 | ✅ Done 11/4 | Breast 304, prostate 169, type 2 diabetes 507, heart failure 170 (1,140 unique trials) |
| Fix "Race and Ethnicity Not Collected" label bug | Woosik | Week 6 | ✅ Done 11/4 | 261 rows moved from own categories to not reported |
| Add trial locations to the data pull | Woosik | Before PPR charts | ✅ Done 11/4 | `us_only` and `any_us_site` flags filled by a full data pull. Other numbers did not change. |
| Decide if there are enough `us_only` trials for PPR | All | Week 6 to 7 | ❌ Not started | Counts are in section 4 |
| Build charts and filters | Woosik | Week 7 to 8 | ✅ First version 11/4 | Ethnicity and average age charts added 11/11. Record type filter added 11/17. |
| Host site on GitHub Pages | Woosik | Week 6 | ✅ Done 11/4 | |
| Site pages and wireframe (rough layout) | Sanjana | Week 6 | ✅ Done 11/21 | [SITE_PLAN.md](SITE_PLAN.md) has the page structure, layouts, and the team's open questions with answers. The plan was built (next row). |
| Redesign the site into six pages, easier to read and more accessible | Sanjana | Week 9 | ⚠️ Merged 11/21 (pull request #7) | Home, Explore, Data gaps, Learn, Compare, About. Every chart says how many trials it uses and what is missing. Still to do: team review, a free accessibility checker (WAVE or axe), keyboard and screen reader check, and a look at the live data after deploy. See [SITE_PLAN.md](SITE_PLAN.md). |
| Collect patient demographics per condition | Saurabi | Week 6, moved to Week 9 | ⚠️ Partial 11/21 | Breast and prostate cancer SEER counts are complete, including White and Black (includes Hispanic), and feed 5 PPR groups each. Survey estimates for type 2 diabetes (27 rows, CDC NHIS) and heart failure (12 rows, CDC NHANES) were added 11/21. 9 heart failure rows are still marked `verify_source`. |
| Resource list (10+ sources) | Saurabi | Through Week 9 | ⚠️ Partial | [RESEARCH.md](RESEARCH.md) has 32 unique sources as of 12/2. 28 have author, title, date, and link. 4 are missing a date: the two SEER Explorer rows, ICER, and American Pharmaceutical Review. The About page links to the list. |
| FDA Snapshots comparison section | Sanjana | Week 7 to 8, moved to Week 9 | ⚠️ Merged 11/21 (pull request #7) | The section is now the Compare page, `docs/compare.html`, built from the draft table in [RESEARCH.md](RESEARCH.md). Still to do: check each claim against the FDA's own reports, which we could not open as PDFs. |
| Explainer text (phases, PPR, data limits) | Sneha | Week 7 to 8, moved to Week 9 | ✅ Done 11/20 | Sneha's explainers are on the Learn page, `docs/learn.html`. |
| PPR charts | Woosik | Week 7 to 9 | ⚠️ Partial 12/1 | Breast and prostate cancer are on the site for 5 of 6 groups each. Type 2 diabetes and heart failure are not shown, and the site explains why (issue #12). Using the survey estimates is a follow up in section 5. |
| Make `build_ppr.py` read the new `prevalence.csv` format | Woosik | Week 8 | ✅ Done 11/16 | It crashed after the format change on 11/12. PPR values for breast and prostate cancer are unchanged. Groups and conditions without a usable patient share come out as pending. |
| AI disclosure on the site | Woosik | Week 8 | ✅ Done 11/16 | Footer line on every page and a "How we used AI" section on the About page. The 11/21 redesign replaced the old "How to read this" section. |
| README contact and maintenance notes | Woosik | Week 8 | ✅ Done 11/16 | Contact is Woosik. Ongoing updates: none after the course ends on 12/11, decided 12/2. |
| Daily data refresh (GitHub Actions) | Woosik | Week 8 | ✅ Live 11/17 | Pages source switched to GitHub Actions 11/17. Runs daily and on every push to `main`. See section 3. |
| Sources and methods on the site | Woosik | Week 8 | ✅ Done 11/17 | Source line under every chart, a "Sources and methods" section on the About page, contact in the footer, and maintenance under "Contact and upkeep" on the About page |
| Record type filter (with or without study phase) | Woosik | Week 8 | ✅ Done 11/17 | Changes stats, charts, and table. Does not change PPR (see section 5) |
| PPR with the largest trial left out | Woosik | Week 8 | ✅ Done 11/17 | Shown as a hollow marker next to each PPR value |
| Status line instead of "Prototype" | Woosik | Week 8 | ✅ Done 11/17, replaced 11/21 | Built from the PPR data. The 11/21 redesign removed the banner, and the Data gaps page now shows which comparisons are complete. |
| Accessibility and phone check | Woosik | Week 8 | ✅ Done 11/17 | Link contrast, phone width, keyboard focus, and condition button roles fixed. Automated check (axe) finds no issues |
| Invite instructor and TA as repo collaborators | Woosik | Week 8 | ⏳ Invited 12/2 | Invited 12/2, waiting for them to accept. |
| Progress Update #4 | All | Week 8 | ⚠️ Draft | Gantt chart and text are drafted. Decide who submits. |
| Group Reflection #1 | All | Due 11/22 | ✅ Written 11/21 | [GROUP_REFLECTION_1.md](GROUP_REFLECTION_1.md). All four sections are in: Woosik 11/17, Sneha 11/20, Sanjana and Saurabi 11/21. |
| Group Reflection #2 | All | Due 11/30 | ⚠️ Section 1 empty as of 12/2 | [GROUP_REFLECTION_2.md](GROUP_REFLECTION_2.md). Sections 2 (Saurabi), 3 (Sneha), and 4 (Woosik) are in. Section 1 (Sanjana) still says "[Write here]". |
| Final presentation | All | Due 12/7 | ⚠️ Slides done 12/2, Woosik recorded 12/3 | [presentation.pdf](presentation.pdf). Parts: Woosik slides 1 to 3, Saurabi 4 and 5, Sneha 6 to 8, Sanjana 9 to 11. Each member writes and records their own part by Saturday 12/5 and adds it to `presentation_video/` as `2_saurabi.mp4`, `3_sneha.mp4`, `4_sanjana.mp4` (1920×1080 if possible). Woosik's part is `presentation_video/1_woosik.mp4` (1:31). Video, slides, and transcript due 12/7. |
| Outreach email | All | Due 11/30, sent during Week 10 | ❌ | |
| Team review and edits | All | Week 9 | ❌ | |
| Final polish, submission, AI chat logs | All | Week 10 to Finals | ❌ | |

---

## 2. Work log

### Week 3 (10/12 to 10/16)
- Each member pitched a topic idea. Team chose clinical trial representation.
- Checked for existing tools. FDA Drug Trials Snapshots already shows participant demographics for newly approved drugs, so we justified our project under **added depth**: comparing participants with real patient populations (PPR), showing how often demographic data is missing, and covering trials beyond FDA approved drugs.
- Submitted the group charter.
- Abstract: not submitted, scored 0. Emailed professor 11/11.

### Week 4 (10/19 to 10/23)
- Split research into 4 parts (see status board).
- Made the baseline Gantt chart through Finals Week.
- **Missed:** the progress update was not submitted. Each of us thought another member had submitted it.

### Week 5 (10/26 to 10/30)
- Extended the research phase through the end of Week 5.
- **Missed:** the progress update was not submitted for the same reason.

### Week 6 (11/2 to 11/6)
- 11/4: TA (Uliyaah) flagged the missing Week 5 and Week 6 updates. We confirmed it was a miscommunication and are submitting them.
- Week 4, 5, and 6 progress updates: not submitted, scored 0. Emailed professor 11/11.
- 11/4: Proposed 4 conditions to focus on.
- 11/4: Built and ran the data pipeline (4,494 trials).
- 11/4: Built the working prototype and published it on GitHub Pages.
- 11/4: Created this backlog.
- 11/4: Checked the backlog numbers against the raw data and found a race label bug. ClinicalTrials.gov lists "Race and Ethnicity Not Collected" as a baseline measure, and the script counted those 261 rows as own categories. Fixed it, rebuilt the data from the saved raw files, and changed the banner from "live" to the snapshot date.
- 11/4: Set roles and this week's tasks for all 4 members, and agreed how to compare trial and patient data (see section 3).
- 11/4: Team decided on overlapping trials, US vs global data, unknown race, and neutral wording (see section 5). Implemented the site and script changes.
- 11/4: Ran a full data pull with trial locations and counted the trials and participants available for PPR (see section 4).
- 11/6: Sanjana drafted the site plan and wireframes in [SITE_PLAN.md](SITE_PLAN.md).
- 11/6: Sanjana added FDA Snapshots and existing tools research to [RESEARCH.md](RESEARCH.md), with a draft comparison table for the Week 7 to 8 section.

### Week 7 (11/9 to 11/13)
- 11/11: Corrected the submission records, fixed 3 flagged sources, completed citations for all sources, added the required README sections, and passed the location flags to the site.
- 11/11: Agreed how trial race and ethnicity groups match SEER groups, and to leave trials also listed under breast cancer out of prostate cancer PPR (see section 5).
- 11/11: Added `build_ppr.py` and `prevalence.csv`, and put PPR for breast and prostate cancer on the site with a reference line at 1.0.
- 11/11: Added ethnicity and average age charts to the site, and fixed the intro text to match what the site measures.
- 11/11: Woosik emailed Prof. Munyaka about the abstract and progress updates that were never submitted on Canvas.
- 11/12: Saurabi changed `prevalence.csv` to a new structure and added rows for type 2 diabetes and heart failure.
- 11/14: Saurabi added 11 hand picked trials in `Clinical Trials.csv` and their participant demographics in `Clinical Trial Demographics.csv`.

### Week 8 (11/16 to 11/22)
- 11/16: Found that `build_ppr.py` crashed on the new `prevalence.csv` structure. Updated it to read the new structure without changing Saurabi's file. Breast and prostate PPR values are unchanged.
- 11/16: Added the AI use disclosure to the site.
- 11/16: Filled the README contact and maintenance notes.
- 11/16: Built a daily data refresh with safety checks (see section 3). It publishes the site without committing data, so the commit history is not filled with daily data commits.
- 11/16: Added [GROUP_REFLECTION_1.md](GROUP_REFLECTION_1.md) with the prompt, one section per member, and the Week 9 readings.
- 11/16: Drafted Progress Update #4 with an updated Gantt chart.
- 11/17: Switched the Pages source to GitHub Actions, so the daily refresh now publishes the live site.
- 11/17: Added a source line under every chart, a "Sources and methods" section, and contact and maintenance notes in the site footer.
- 11/17: Added a record type filter. About 27% of records list no study phase, and in breast cancer and heart failure those records hold close to half of all participants. The intro now describes what is included without saying trials decide which treatments reach the public.
- 11/17: Added PPR with the largest trial left out. For example, one breast cancer trial supplies 55.7% of American Indian or Alaska Native participants, and leaving it out moves that PPR from 3.1 to 1.38. The largest contributor to three breast cancer groups is a screening study with no phase listed (NCT06177795).
- 11/17: Replaced "Prototype" in the banner with a status line built from the data.
- 11/17: Documented Saurabi's two hand picked CSV files in the README. The site does not use them.
- 11/17: Fixed link contrast, phone width, and keyboard focus. Marked slots in `docs/index.html` for Sneha's explainer text and Sanjana's FDA comparison.
- 11/21: Sanjana redesigned the site as six pages (Home, Explore, Data gaps, Learn, Compare, About) to make it easier to read at a glance and more accessible. The professor asked us to show only complete data and make clear which data is missing, so each chart now says how many trials it uses and what was left out, and a new Data gaps page shows what is missing for each condition. Sneha's explainer text and the sources and AI sections moved unchanged to Learn and About. Wrote the Compare page for the FDA Snapshots comparison. Checked each page on desktop and a phone-sized view with a script that tests contrast, headings, labels, and tap target size. This is not a full accessibility audit.

### Week 10 (11/30 to 12/6)
- 11/30: Sanjana added "Interpret with care" notes to the patient comparison on Explore. A group is marked when fewer than 1,000 participants are in it, or when one trial supplies 40% or more of its participants. With the current data this marks 3 of the 10 groups: American Indian or Alaska Native in breast and prostate cancer, and Asian or Pacific Islander in prostate cancer. The limits are constants at the top of `docs/explore.js`. They are our own choice, so the team should confirm them (see section 5), and "About this chart" says so.
- 11/30: Added two CSV downloads at the bottom of Explore: the chart numbers and one row per trial, for the condition and filters the reader picked. Titles that start with `=`, `+`, `-`, or `@` get a leading apostrophe so a spreadsheet does not run them as a formula.
- 11/30: Each "What is missing?" link now names its chart for screen reader users.
- 11/30: Rewrote the "pending" wording for type 2 diabetes and heart failure on Explore, Data gaps, and Compare. It used to say patient counts were "still being added", but Saurabi added survey estimates on 11/21. They are not used yet because they are survey estimates, not registry counts, and their groups still need to be matched to the trials' groups (issue #12). The text for each condition is in `PENDING_WHY` in `docs/explore.js`. Update it when #12 is done. `README.md` and `docs/learn.html` still say "waiting" or "pending", and were left for their owners.
- 11/30: Redesigned the trials table on Explore. The title now comes first with the trial ID below it, phase and race reporting are small labels, and a bar shows size against the largest trial. On a phone each trial is a card.
- 12/1: Decided to explain why type 2 diabetes and heart failure have no PPR yet, instead of computing it before Dec 7 (issue #12). `README.md`, the `docs/learn.html` sentence, and the `build_ppr.py` notes now match the Data gaps page: survey estimates exist, they are a different kind of number from the cancer registry counts, and they are still being checked. No calculation changed.

---

## 3. How the data pipeline works

**Step 1: Pull data (`fetch_trials.py`)**
- ClinicalTrials.gov has an **API**, a way for a program to request data from the site automatically.
- Filters: one of the 4 conditions, **interventional** trials (testing a treatment), started 2010 or later, with **posted results**.
- Each trial's location countries are requested too.
- Raw responses are saved in `trials_raw/`, one JSONL file per condition.

**Step 2: Clean data (same script)**
- Each trial reports **baseline characteristics**, a table of who enrolled with a "Total" column.
- From the Total column we take sex, race (standard NIH/OMB categories), ethnicity, and average age.
- Each trial's race reporting is labeled **standard categories**, **own categories** (custom labels the script does not try to combine), or **not reported**.
- Each trial gets two location flags: **`us_only`** (all sites in the US) and **`any_us_site`** (at least one US site). Both are blank if the trial lists no location.
- Output: `trials_clean.csv` (one row per trial per condition) and `summary_by_condition.csv`.

- The script also writes the download time to `data_updated.txt`.

**Step 3: Prepare for the site (`build_site_data.py`)**
- Converts the CSV into `docs/data.js`, which the web page loads. It also passes along the download time, which the site shows as "Data last updated".

**Step 4: Compute PPR (`build_ppr.py`)**
- Reads `trials_clean.csv` and Saurabi's `prevalence.csv`, and writes `ppr_by_condition.csv` and `docs/ppr.js`.
- It uses a patient row only when the row has a patient count and is not marked `verify_source`. A rate inside one group, such as cases per 100,000 people, cannot be used, because PPR needs each group's share of all patients.
- A group or condition with no usable patient share comes out as **pending**, with a trial share but no PPR.

**Step 5: Website (`docs/`)**
- Six pages: `index.html` (home), `explore.html`, `gaps.html`, `learn.html`, `compare.html`, `about.html`. They share `style.css` and `common.js`. `home.js`, `explore.js`, and `gaps.js` draw each page's charts in the browser, and `explore.js` also handles the filters.
- The site shows sex, race, ethnicity, average age, and PPR.

**Step 6: Publish and refresh daily (`.github/workflows/daily-refresh.yml`)**
- **GitHub Actions** is GitHub's service for running scripts on a schedule. Our job runs every day at 10:37 UTC, when someone clicks "Run workflow" on the Actions tab, and when a change is pushed to `main`.
- The job runs steps 1 to 4 on a fresh copy of the repo, runs the safety checks in `check_refresh.py`, and publishes `docs/` to GitHub Pages.
- The job does not commit anything. The live site gets fresh data, and the repo keeps the 11/4 snapshot. This keeps daily data commits out of the commit history.
- If a check fails, the job stops and the live site keeps its previous data. The checks: no condition may lose more than 10% of its trials compared with the snapshot, no column may be missing, the site data may not be empty, and the PPR values for breast and prostate cancer must still be computed.

**To refresh the data by hand:**
```bash
python3 fetch_trials.py
python3 build_site_data.py
python3 build_ppr.py
```

Then open `docs/index.html` in a browser. To update the snapshot in the repo, also run `git add . && git commit -m "Refresh data snapshot" && git push`.

To change only the cleaning logic, run `python3 fetch_trials.py --from-raw` in place of the first command. It rebuilds the CSVs from `trials_raw/` without downloading anything. The script also prints trial counts per condition for each location flag and saves them in `summary_by_condition.csv`.

**How we compare the data**

For each condition we show two numbers side by side:
1. A group's share of trial participants (Woosik's data)
2. That group's share of actual patients (Saurabi's data)

PPR = (1) divided by (2). A value below 1 is what we mean by underrepresented. The site defines that term once in the explainer and does not label individual groups.

For PPR, (1) uses only `us_only` trials with standard race categories and leaves "Unknown or Not Reported" out of the denominator.

Example with made-up numbers: if a group is 10% of trial participants and 20% of patients, its PPR is 0.5.

---

## 4. Key findings so far

| Condition | Trials | Participants | Reported race at all | Standard categories | Own categories | Not reported | Female participants |
|---|---|---|---|---|---|---|---|
| Breast cancer | 1,534 | 383,508 | 80.2% | 60.1% | 20.1% | 19.8% | 95.9% |
| Prostate cancer | 872 | 121,579 | 80.6% | 64.3% | 16.3% | 19.4% | 6.3% |
| Type 2 diabetes | 1,417 | 698,473 | 64.2% | 43.4% | 20.8% | 35.8% | 42.8% |
| Heart failure | 671 | 419,286 | 74.7% | 53.8% | 20.9% | 25.3% | 41.5% |

Each row counts its own condition, so overlapping trials count in each one. We deduplicate only for totals across conditions. Across all 4 conditions there are 4,415 unique trials and 1,596,387 participants.

Participant race, from trials in any country using standard categories. Race shares are among participants with known race. The unknown column is a share of all participants in those trials. AI/AN means American Indian or Alaska Native. Race shares do not sum to 100% because Native Hawaiian or Other Pacific Islander and More than one race are not shown here.

| Condition | White | Black | Asian | AI/AN | Unknown race |
|---|---|---|---|---|---|
| Breast cancer | 75.0% | 11.5% | 11.5% | 1.1% | 5.7% |
| Prostate cancer | 79.9% | 10.0% | 8.6% | 0.6% | 5.1% |
| Type 2 diabetes | 70.6% | 8.2% | 15.9% | 2.9% | 2.0% |
| Heart failure | 78.4% | 11.0% | 7.4% | 1.2% | 1.8% |

These are trial participant shares only. They become meaningful once compared with patient prevalence through PPR (Participation to Prevalence Ratio: a group's share of trial participants divided by its share of people with the condition).

**Trials and participants available for PPR.** PPR will use `us_only` trials (all sites in the US) with standard race categories. `any_us_site` means at least one US site.

| Condition | All trials | With locations | `us_only` | `any_us_site` | Usable for PPR | Participants with known race | Share of those participants in the 10 largest trials |
|---|---|---|---|---|---|---|---|
| Breast cancer | 1,534 | 1,506 | 965 | 1,275 | 677 | 85,512 | 46.4% |
| Prostate cancer | 872 | 862 | 624 | 772 | 455 | 28,509 | 23.7% |
| Type 2 diabetes | 1,417 | 1,325 | 596 | 947 | 333 | 51,486 | 51.3% |
| Heart failure | 671 | 668 | 397 | 527 | 247 | 39,548 | 43.2% |
| All (unique trials) | 4,415 | 4,285 | 2,535 | 3,450 | 1,679 | | |

Participants in those usable trials, by race. These counts are not PPR values and do not show representation until compared with patient data. NHPI means Native Hawaiian or Other Pacific Islander.

| Condition | White | Black | Asian | AI/AN | NHPI | More than one race |
|---|---|---|---|---|---|---|
| Breast cancer | 65,481 | 14,853 | 3,433 | 864 | 139 | 742 |
| Prostate cancer | 23,131 | 4,242 | 718 | 149 | 69 | 200 |
| Type 2 diabetes | 35,220 | 12,329 | 1,469 | 902 | 493 | 1,073 |
| Heart failure | 27,780 | 9,502 | 927 | 388 | 161 | 790 |

A few large trials carry a lot of weight in these totals. The 10 largest trials hold 50.5% of heart failure participants, 33.6% for breast cancer, 24.9% for type 2 diabetes, and 14.1% for prostate cancer. The median trial is small (44 to 114 participants).

---

## 5. Open issues and decisions

**Decisions made (11/4)**
- **Overlapping trials:** keep trials listed under multiple conditions in each condition's stats. The trial table shows "Also listed under: [condition]", and the data limits explainer says so. Deduplicate only when computing cross-condition totals. For context, 79 trials appear under two conditions (56 of them under both breast and prostate cancer). Those 56 trials hold 5,551 of the 7,587 female participants in prostate cancer. Without them the female share is 1.8%, not 6.3%.
- **US vs global:** participant charts stay global. `fetch_trials.py` adds location countries and the `us_only` and `any_us_site` flags. PPR will use `us_only` trials.
- **Unknown race:** exclude "Unknown or Not Reported" from the denominator for race shares used in PPR. The site shows the unknown share separately, as "X% of participants had unknown race". The site's race chart now uses the same denominator, so its shares match the shares PPR will use.
- **Neutral wording:** "Is demographic data even reported?" is now "How often do trials report participants' race?". Individual groups are not labeled as underrepresented. PPR charts will show each value with a reference line at 1.0, and the explainer defines the term once.

**Decisions made (11/11)**
- **Matching trial groups to SEER groups:** White and Black compare with SEER's groups that include Hispanic patients. Asian plus Native Hawaiian or Other Pacific Islander compares with Non-Hispanic Asian / Pacific Islander. American Indian or Alaska Native compares with Non-Hispanic American Indian / Alaska Native. Hispanic or Latino uses the trials' ethnicity data and compares with Hispanic (any race). More than one race has no SEER group, so it gets no PPR. The two Non-Hispanic SEER groups make those comparisons approximate. Full mapping is in `build_ppr.py`.
- **Prostate cancer overlap:** leave trials also listed under breast cancer out of prostate cancer PPR. That leaves 429 US trials with standard race categories.

**Decisions made (11/16)**
- **Which patient rows PPR uses:** only rows with a patient count that are not marked `verify_source`. Rates inside one group are never used. The plain "White" and "Black" SEER rows are not used, because trial counts include Hispanic participants.
- **Rows marked `verify_group_label`:** the Asian and American Indian / Alaska Native SEER rows still feed 4 PPR values, so the site did not change. The counts for all groups add up to 99.9% of the breast cancer total, which fits the Non-Hispanic labels we assumed. Saurabi still needs to confirm the labels. One setting in `build_ppr.py` (`USE_UNCONFIRMED_GROUP_LABELS`) turns these 4 values to pending.
- **Daily refresh:** the live site refreshes daily and the repo keeps a manual snapshot. Figures in our reflections and presentation cite the snapshot date.
- **Contact person:** Woosik Kim.

**Decisions made (11/17)**
- **PPR and the filters:** PPR uses every US record, whatever the record type and phase filters say. This keeps the values fixed and matching `ppr_by_condition.csv`, and stops groups from shrinking to a handful of people.
- **How much one trial matters:** for each group, `build_ppr.py` leaves out the trial that contributed the most participants to that group and computes the share and PPR again. The site shows both values and labels no group.
- **Teammates' text:** Sneha's explainers are on `docs/learn.html` and Sanjana's comparison is on `docs/compare.html`. They write and commit the text themselves.

**Decisions made (12/1)**
- **Type 2 diabetes and heart failure PPR (issue #12):** not computed for the final submission. The site explains why instead. The survey estimates in `prevalence.csv` stay as they are, and `build_ppr.py` still reads only the two cancers.

**Follow up: compute approximate PPR from survey estimates, labeled as approximate**
- [ ] Nine heart failure rows are still marked `verify_source`. Check whether the twelve confirmed rows are enough.
- [ ] The rows are survey based estimates (`derived_estimate`), and the cancer rows are SEER registry counts. If we use them, the site must say so next to the chart.
- [ ] Group definitions differ between sources. Confirm each trial group to patient group match with Saurabi.

**Next step on these decisions**
- **Are there enough `us_only` trials?** Counts are in section 4. Decide on a rule for small groups before seeing any PPR values. Keeping only `us_only` trials leaves 18.8% of type 2 diabetes participants with known race, 25.6% for heart failure, 45.3% for prostate cancer, and 53.8% for breast cancer, compared with the global totals.
- **Small groups:** the smallest counts are NHPI in prostate cancer (69), breast cancer (139), and heart failure (161), and AI/AN in prostate cancer (149). In some cases one trial supplies most of a group: NCT03270436 holds 76.7% of NHPI participants in type 2 diabetes, and NCT04259762 holds 55.7% of AI/AN participants in breast cancer. Decide whether the site should flag values like these. **Proposed 11/30:** the site now marks any PPR group with fewer than 1,000 participants, or with 40% or more of its participants from one trial, as "Interpret with care". Team to confirm or change the two limits (`CAUTION` in `docs/explore.js`).

**Decisions for the team**
- **Broad search:** the condition search also returns trials that are not mainly about that condition. Decide whether to narrow it.
- **Own race categories:** about 1 in 5 trials use their own race labels and are excluded from the race chart. Explain this on the site. Many of these labels look close to the standard ones (Asian, White), so decide whether to map the clear matches.
- **PPR inputs (Woosik and Saurabi):** agree on these before Saurabi collects the data:
  - **Shares, not rates:** PPR needs each group's share of patients. A rate such as "cases per 100,000 people" in that group is not a share. Record patient counts where possible.
  - **Patient measure:** choose prevalence (people living with the condition) or incidence (new cases), and use the same one across conditions if possible.
  - **Race categories:** a source may combine groups (Asian/Pacific Islander) or mix race with Hispanic origin (White Non-Hispanic). The trial data keeps race and ethnicity separate, so write down how each category maps.
  - **Diabetes type:** our trials cover type 2. Check whether each CDC figure separates type 2 from all diabetes.
  - **Heart failure source:** confirm that CDC publishes heart failure patients by race and sex. If not, choose another source.
- **Condition list:** confirm the 4 conditions as a team, or add Alzheimer's disease.

**Smaller data checks**
- **Phase filter:** 1,243 unique trials (28%) appear only under "All phases" because they have no phase, or are Early Phase 1. Combined phases such as Phase 1/2 count under both phases.
- **Race totals:** in 41 rows the race total differs from the baseline participant count, 9 of them with a race total of 0. Not yet examined. 4 trials have two standard race tables and the script keeps only the last.
- **No Total group:** 3 trials have no group the script can identify as "Total", so their demographics are blank.
- **Unusual labels:** a few standard race tables use variant labels the script does not match, such as "Multiracial or other". Measures titled only "Ethnicity" (16) are skipped.

**Process**
- **Research tasks:** Sanjana, Saurabi, and Sneha to confirm status on the board.
- **Updates after finals:** decided 12/2. The team will not update this project after the course ends on 12/11. The daily refresh may keep running for a while with nobody monitoring it, until GitHub pauses it after 60 days with no activity in the repo.
- **Type 2 diabetes patient data:** resolved 11/21. Saurabi replaced the all diabetes rows with type 2 estimates from CDC NHIS (see [RESEARCH.md](RESEARCH.md)). Using them is the follow up under "Decisions made (12/1)".
- **Hand picked trials:** decide how the 21 trials in `eligible_clinical_trials.csv` will be used on the site. One row (NCT03565835) links to a different trial (NCT02854436).

---

## 6. AI tool usage

The course requires us to submit AI conversations with the final deliverables. Log each use here.

| Date | Member | Tool | Used for |
|---|---|---|---|
| 10/15 to 10/16 | Woosik | Claude | Topic brainstorming, checking existing tools, abstract drafting |
| 10/15 | Woosik | Claude | Group charter draft |
| 10/23 to 10/29 | Woosik | Claude | Gantt charts and progress update text |
| 11/4 | Woosik | Claude | Data pipeline scripts, prototype website, this backlog |
| 11/4 | Woosik | Claude | Checking code and backlog numbers against the raw data, plain-language project summary, backlog update |
| 11/4 | Woosik | Claude | README draft, implementing team decisions on overlapping trials, trial locations, unknown race, and wording |
| 11/5 | Woosik | Claude | RESEARCH.md draft and reading the seeded sources for key findings |
| 11/6 | Sanjana | Claude | Site plan and wireframe draft |
| 11/6 | Sanjana | Claude | Finding and reading sources on FDA Snapshots and existing tools |
| 11/11 | Woosik | Claude | Fixing records and sources, README sections, PPR calculation and chart, ethnicity and age charts |
| 11/16 | Woosik | Claude | PPR script fix, AI disclosure, daily data refresh and safety checks, group reflection skeleton, Progress Update #4 draft and Gantt chart |
| 11/17 | Woosik | Claude | Sources on the site, record type filter, PPR with the largest trial left out, status line, README updates, accessibility pass |
| 11/21 | Sanjana | Claude | Site redesign into six pages, Data gaps page, FDA Snapshots Compare page, accessibility checks, site plan and backlog updates |
| 11/30 | Sanjana | Claude | Resolving the git merge, "Interpret with care" notes on the patient comparison, CSV downloads, clearer "What is missing?" links |
| 12/1 | Woosik | Claude | Making the README, Learn page, and script notes agree with the Data gaps page about type 2 diabetes and heart failure |

---

## 7. Presentation outline (draft)

1. The problem: who is missing from clinical trials and why it matters
2. What already exists (FDA Snapshots) and what we add
3. Our data: source, filters, and how we cleaned it
4. Live demo of the site: condition tabs, phase filter, charts, trial table
5. Key findings: reporting gaps and participant demographics (plus PPR once added), shown without rating any trial
6. Limits of the data: posted results only, excluded race labels, overlapping trials, large trials dominating totals, US categories in global trials
7. What we learned, including the label bug we caught and how AI tools were used and checked
8. How the site stays public after the quarter

Speakers: to be decided as a team.
