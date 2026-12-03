# Who Is in the Trial?

Clinical trials produce much of the evidence behind which treatments reach the public and how doctors use them. When the people in a trial do not reflect the people who have the condition, it is harder to know how well the results apply to everyone. Many trials also leave out participant demographics or report them in ways that are hard to compare. This project makes that information easier to see by showing who took part in clinical trials for four common conditions, and how those trials reported race. The site does not rate trials or push a conclusion. It lets readers explore the data and interpret it themselves.

**Live site:** https://woosik-study.github.io/clinicals

Current numbers are on the site. This file explains the project and does not repeat them, because the site refreshes its trial data every day.

## Quick start

To view the site on your own computer, you need only Git and a web browser. You do not need Python or a connection to ClinicalTrials.gov. In a terminal, run:

```bash
git clone https://github.com/woosik-study/clinicals.git
cd clinicals
```

Without Git, open the repo on GitHub, click **Code**, then **Download ZIP**, and unzip it.

Then open `docs/index.html` in a web browser, for example by double clicking it. The site runs on the data snapshot saved in the repo, and each page shows the snapshot date as "Data updated".

To rebuild the site files from that snapshot, you also need Python 3.7 or newer. The scripts use only Python's standard library, so there is nothing to install. From the `clinicals` folder, run:

```bash
python3 build_site_data.py
python3 build_ppr.py
```

On Windows, type `python` instead of `python3`. The first command prints how many trials it wrote. The second prints a table with a PPR value or "pending" for each condition and group. Reload the page to see the result. To download fresh trial data first, see [Run the refresh yourself](#run-the-refresh-yourself).

## What the site shows now

It covers breast cancer, prostate cancer, type 2 diabetes, and heart failure. The Data gaps page lists, for each condition and group, whether the patient comparison is shown. It updates itself from the data.

- **Filters:** a button for each condition, a record type filter, and a study phase filter. A study phase is a stage of testing a drug, from small safety tests to large comparisons with existing care. The record type filter shows all records, only trials with a study phase, or only records with no phase listed, such as screening, behavioral, or device studies. All three filters change the summary stats, the charts, and the trial table. They do not change PPR.
- **Summary stats:** number of trials, number of participants, share of trials that reported race, and share of participants who were female.
- **Race of participants:** a bar chart of race shares among participants with known race, using only trials that reported race in the standard categories. The share with unknown race is shown separately.
- **Ethnicity of participants:** Hispanic or Latino share among participants with known ethnicity, in trials that reported ethnicity.
- **Average age:** how trials are spread across average age ranges. Averages mix means and medians.
- **PPR:** for breast and prostate cancer, each group's share of trial participants compared with its share of patients, next to a reference line at 1.0. Uses only trials with all sites in the US. A second, hollow marker shows each value with the single largest trial for that group left out.
- **Race reporting:** a bar chart of how many trials used standard categories, used their own categories, or did not report race.
- **Trial table:** the 10 largest trials in the current view, with a button to show the 50 largest, each linked to its ClinicalTrials.gov page. A trial listed under another condition says so.
- **Sources:** a line under every chart saying which data and filters it uses, plus a "Sources and methods" section on the About page that links to this README and to [RESEARCH.md](RESEARCH.md).
- **Explainers:** short notes on study phases, PPR, the limits of the data, and how we used AI.

## PPR comparison

The site compares trial participants with real patient populations using the **Participation to Prevalence Ratio (PPR)**. Breast and prostate cancer are on the site now, for 5 of 6 groups each. The sixth group, More than one race, has no matching patient group. Type 2 diabetes and heart failure are not shown yet. We have patient estimates for both from national health surveys (CDC NHIS for diabetes, CDC NHANES for heart failure), but the script does not use them yet. They are a different kind of number from the cancer registry counts (records of diagnosed cases) behind the cancer comparisons, and we are still checking that the surveys' race and ethnicity groups match the trial groups. For each group, the site shows two numbers side by side:

1. The group's share of trial participants, from ClinicalTrials.gov
2. The group's share of people who have the condition, from NCI SEER for the cancers. CDC survey estimates exist for diabetes and heart failure but are not used yet

PPR is (1) divided by (2). A value below 1 means the group makes up a smaller share of trial participants than of patients. PPR uses only trials with all sites in the US and leaves participants with unknown race or ethnicity out of the shares. Each value appears next to a reference line at 1.0, and individual groups are not labeled. The participant charts stay global.

PPR uses every US record, whatever the record type and phase filters are set to. We chose this so the values stay fixed and match `ppr_by_condition.csv`, and so the groups do not shrink to a handful of people when a filter is applied.

**How much one trial matters:** for each group, `build_ppr.py` also leaves out the single trial that contributed the most participants to that group and computes the share and PPR again. The site shows both values. When they are far apart, the result depends heavily on one trial.

How trial groups are matched to SEER groups:

| Trial group | SEER group |
|---|---|
| White | White (includes Hispanic) |
| Black or African American | Black (includes Hispanic) |
| Asian plus Native Hawaiian or Other Pacific Islander | Non-Hispanic Asian / Pacific Islander |
| American Indian or Alaska Native | Non-Hispanic American Indian / Alaska Native |
| Hispanic or Latino (ethnicity) | Hispanic (any race) |
| More than one race | None, so no PPR |

The two Non-Hispanic SEER groups leave out Hispanic patients while the trial groups include them, so those two comparisons are approximate. For prostate cancer, trials also listed under breast cancer are left out.

A group or condition shows as pending when the script has no patient share it can use. That happens when `prevalence.csv` has no usable patient count for it, or when the patient numbers exist but the script does not read them yet, as with the survey estimates for type 2 diabetes and heart failure. PPR needs each group's share of all patients, so a rate inside one group, such as cases per 100,000 people, cannot be used.

## Data

**Source:** the [ClinicalTrials.gov API v2](https://clinicaltrials.gov/data-api/api), a way for programs to request trial records directly from ClinicalTrials.gov.

**Filters:**

- Condition search for one of the four conditions
- Interventional trials, meaning trials that test a treatment
- Start date in 2010 or later
- Posted results

**Fields requested:** trial ID, title, phase, start date, enrollment count, study type, location countries, and the baseline characteristics module. Baseline characteristics are a trial's table of who enrolled.

**Fields extracted:** values come from the "Total" group in the baseline table.

- Sex: female and male counts
- Race: NIH/OMB categories, which are the standard US federal categories
- Ethnicity: NIH/OMB categories
- Average age: the reported value and whether it is a mean or a median
- Locations: the countries where a trial has sites, plus two flags, `us_only` (all sites in the US) and `any_us_site` (at least one US site). Both flags are blank when a trial lists no location.

Each trial's race reporting is labeled `omb` (standard categories), `customized` (the trial's own categories), or `none` (not reported). The site shows sex, race, ethnicity, and average age.

**Limits:** see [Limitations](#limitations) below, and the open issues in [BACKLOG.md](BACKLOG.md).

## Repo layout

| Path | What it is |
|---|---|
| `fetch_trials.py` | Downloads trial records, then writes the raw files and both CSVs |
| `build_site_data.py` | Converts `trials_clean.csv` into `docs/data.js` |
| `prevalence.csv` | Patient data by condition, sex, and group. `build_ppr.py` uses only rows that have a patient count and are not marked for checking |
| `build_ppr.py` | Computes PPR from `trials_clean.csv` and `prevalence.csv`, and writes `ppr_by_condition.csv` and `docs/ppr.js` |
| `ppr_by_condition.csv` | PPR, trial share, patient share, and participant counts for each condition and group, plus the same share and PPR with the largest trial left out |
| `docs/` | The website, published by GitHub Pages: six pages (`index.html`, `explore.html`, `gaps.html`, `learn.html`, `compare.html`, `about.html`), `style.css`, the scripts `common.js`, `home.js`, `explore.js`, `gaps.js`, and the data files `data.js` and `ppr.js` |
| `data_updated.txt` | When the trial data was last downloaded. The site shows it as "Data last updated" |
| `check_refresh.py` | Safety checks that the daily refresh runs before it publishes the site |
| `.github/workflows/daily-refresh.yml` | The daily refresh job, run by GitHub Actions (GitHub's service for running scripts on a schedule) |
| `trials_raw/` | Raw API records, one JSONL file per condition (JSONL has one JSON record per line) |
| `trials_clean.csv` | One row per trial per condition |
| `summary_by_condition.csv` | Race reporting rates, participant race shares, unknown race share, female share, and location counts for each condition |
| `BACKLOG.md` | Task board, work log, findings, open issues, AI usage log, and presentation outline |
| [`SITE_PLAN.md`](SITE_PLAN.md) | Plan for the final site's pages, with a rough layout of each |
| [`RESEARCH.md`](RESEARCH.md) | Shared list of sources and key findings for the site's resource list |
| [`GROUP_REFLECTION_1.md`](GROUP_REFLECTION_1.md) | Our group reflection on accountability, one section per member |
| [`GROUP_REFLECTION_2.md`](GROUP_REFLECTION_2.md) | Our group reflection on power, representation, and equity, one section per member |
| [`presentation.pdf`](presentation.pdf) | Slides for our final presentation video |
| `presentation_video/` | Each member's recorded part of the final presentation, numbered in speaking order |
| `eligible_clinical_trials.csv` | Saurabi's hand picked sample of 21 completed trials across the four conditions, with condition, phase, status, completion date, enrollment, eligibility, and a link. The site and the scripts do not use it |
| `clinical_trial_demographics.csv` | Participant demographics for the same 21 trials, as reported on each trial's page, with one row per trial and group (226 rows). The site and the scripts do not use it |

## Refresh the data

**The live site refreshes itself every day.** A scheduled job downloads the latest trial data from ClinicalTrials.gov, rebuilds the site files, runs safety checks, and publishes the site. It runs at 10:37 UTC, and again whenever a change is pushed to `main`. The site shows the time of its last download as "Data last updated".

The job does not commit anything. The data files in this repo are a manual snapshot, and `data_updated.txt` holds the snapshot's date. That is why the live site can show newer numbers than the files here.

If a safety check fails, the job stops and the live site keeps its previous data. The checks are in `check_refresh.py`: no condition may lose more than 10% of its trials compared with the snapshot, no column may be missing, the site data may not be empty, and the PPR values for breast and prostate cancer must still be computed.

### Run the refresh yourself

You need Python 3.7 or newer and an internet connection that can reach clinicaltrials.gov. The scripts use only the standard library, so there is nothing to install. In a terminal, run:

```bash
git clone https://github.com/woosik-study/clinicals.git
cd clinicals
python3 fetch_trials.py
python3 build_site_data.py
python3 build_ppr.py
```

On Windows, type `python` instead of `python3`. The download took about 20 seconds in our daily job and prints its progress. If ClinicalTrials.gov cannot be reached, the script retries for a short while, then stops with an error that starts with `RuntimeError: failed:`. It changes no files when that happens, so the last two commands still work on the snapshot in the repo. Then open `docs/index.html` in a browser. The "Data updated" line near the top of each page shows the time of your download.

When new patient counts are added to `prevalence.csv`, run only `python3 build_ppr.py`.

### Run the daily job by hand

On GitHub, open the **Actions** tab, choose **Daily data refresh**, and click **Run workflow**.

### Update the snapshot in the repo

Team members only. After running the commands above:

```bash
git add . && git commit -m "Refresh data snapshot" && git push
```

Other options for `fetch_trials.py`:

| Command | When to use it |
|---|---|
| `python3 fetch_trials.py --from-raw` | Rebuild the CSVs from `trials_raw/` without downloading, for example after changing the cleaning logic |
| `python3 fetch_trials.py --test` | Pull 5 trials per condition as a quick check |

`--test` overwrites `trials_raw/`, both CSVs, and `data_updated.txt` with the small sample. To restore the full data afterward, run:

```bash
git checkout -- trials_raw trials_clean.csv summary_by_condition.csv data_updated.txt
```

## Limitations

What the data and the site cannot tell you:

- The data covers only trials with posted results on ClinicalTrials.gov.
- Only trials that started in 2010 or later are included. The participant charts include trials from every country, while PPR uses only trials with all sites in the US and compares them with US patient data.
- Trials that report race in their own custom categories are left out of the race charts.
- About 27% of records have no study phase. ClinicalTrials.gov uses "Not Applicable" for trials without FDA defined phases, such as device or behavioral studies. Some of these are very large, so they can move the totals a lot. The record type filter shows the numbers with or without them.
- Some PPR values rest on few participants or mostly on one trial. The site shows each value with and without the largest trial so readers can judge this.
- SEER counts new cases, not people living with a condition.
- SEER treats Hispanic as a separate group, while trials record Hispanic origin as ethnicity, separately from race. Trial and SEER race groups therefore do not match exactly.
- Trials listed under two conditions count in each condition.
- The site does not rate trials or give medical advice. A PPR value does not by itself show whether a trial was fair or well run.
- Numbers change as trials post new results. Figures in our reflections and presentation reflect the snapshot date we cite, so the live site can differ from them.

## Sources

The full resource list is in [RESEARCH.md](RESEARCH.md).

## AI use

We used AI tools (Claude) to help write code and edit text. The team reviewed all of the work. Our AI conversations are included in our final submission.

## Maintenance

- **Last updated:** the live site refreshes its trial data every day and shows the time as "Data last updated". The data files in this repo are a manual snapshot from 2026-11-04.
- **Daily refresh:** GitHub pauses scheduled jobs in a repo that has had no activity for 60 days. After that, someone on the team has to turn the job back on from the Actions tab.
- **Ongoing updates:** none. After the course ends on December 11, 2026, the team will not update this project. No one will add features, fix issues, or check the numbers after that date. The automated daily data refresh may keep running for a while, but nobody monitors it, and GitHub pauses scheduled jobs after 60 days without repository activity. The "Data updated" date on the site shows when the data last refreshed.
- **Contact:** see Contact below

## Contact

Woosik Kim, wok017@ucsd.edu

We reply within 24 hours through Friday of finals week.

## Team

Woosik Kim, Sanjana, Saurabi, and Sneha

CSE 194, UC San Diego, Fall 2026
