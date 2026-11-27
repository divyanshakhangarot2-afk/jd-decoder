# JD Decoder: decode your career fit

**All data here is invented.** The companies, jobs, pay and people are made up for a classroom exercise at Northgate School of Management.

A one-page dashboard for first-year PGDM students (graduating in 2028). It is built from the 40 job descriptions (JDs) in the `jds/` folder. Students tick the skills they have and see how well they match each kind of role, what to work on, and which companies are hiring.

Live page: https://divyanshakhangarot2-afk.github.io/jd-decoder/

## What the page shows

- **Overview:** 40 JDs analysed (39 unique, because JD40 is a repost of JD22), 4 industries, 6 kinds of role, 16 companies.
- **My skills:** tick the skills you could show in an interview, and choose your graduating year. Your ticks are saved only in your own browser.
- **My role match:** the six kinds of role ranked by percentage match, plus an overall readiness score.
- **Skill gap:** for one kind of role, each skill shows how many JDs ask for it, whether you have it, a priority (High, Medium or Low) and a rough time to learn it.
- **Most in-demand skills** across all JDs, and **skill demand by industry**.
- **Companies hiring:** each company, its industry, roles and eligibility, and your best match there.
- **Flags and how we decided:** things that look odd in the JDs (a repost, pay that doesn't fit, misleading titles and more), and the rules behind every number.

Every number can be clicked. It opens the JDs behind it, by id (e.g. `JD07`) and file name, and each JD can be read in full.

## Three kinds of information

| Label | Means |
|---|---|
| **From the JDs** | Copied from the files in `jds/` |
| **Calculated** | Worked out from your ticks and the JDs, using the rules below |
| **✦ AI suggestion** | Written by Claude and not in the JDs: only the "time to learn" column |

## How the percentages work

- **Match for one JD** = the required skills you've ticked ÷ all the skills that JD requires.
- **Role match** = the average of your match across that role's JDs that are open to your graduating year.
- **Readiness** = the share of required skills you have across all the JDs open to you. A skill required by five JDs counts five times.
- **Priority** in the skill gap: High = required in at least half of that role's JDs; Medium = required in fewer; Low = only nice to have, or the wording is unclear.

Nice-to-have skills and lines with unclear wording are shown, but they don't change the percentages. A percentage is a rough measure of skill overlap, not your chance of getting a job.

## How to open it

1. Keep all the files together in one folder, with the `jds` folder inside it.
2. Double-click `index.html`. It opens in your web browser.

You don't need the internet, an install, or a server.

## Files

| File | What it is |
|---|---|
| `index.html` | The dashboard, with its styles and code inside it |
| `data.js` | The data for the page, generated from the JD files |
| `jds/` | The 40 original job descriptions, one file each |
| `BRIEF.md` | The original exercise brief |
| `CLAUDE.md` | Working rules for Claude |
| `README.md` | This file |

`data.js` was generated from the files in `jds/` by a short script that isn't part of this folder, so the wording is copied exactly rather than retyped. Don't edit it by hand. If a JD changes, regenerate `data.js`.

## How to publish changes on GitHub Pages

This repository is already published with GitHub Pages from the `main` branch. To change the page, upload new versions of the files to the repository (**Add file → Upload files**, then **Commit changes**). The live page updates within a minute or two.

GitHub Pages treats capitals as different letters, so keep the file names exactly as they are.

## Before you trust it: the numbers rest on judgement calls

Every number depends on choices a person made. Check them against the original files.

- **Kind of role** is our reading of each JD's duties, not its title. Six titles point the wrong way.
- **Required or nice to have** comes from the heading a line sits under, then its wording. Four lines contradict themselves (for example "Tableau is mandatory, preferably") and are marked unclear.
- **Skills** group different wordings together. "Advanced MS Excel" and "Comfort with large spreadsheets and pivot tables" both count as Excel, but a recruiter may not mean the same level.
- **JD16** asks a summer intern for five years' experience. It is counted, but flagged as unrealistic.
- **Sectors**: Orbit Logistics is a best guess, and Pixelpay could also be called financial services.
- **Time to learn** is a suggestion, assuming 3–4 hours a week alongside coursework.

Only tick a skill, or put it on your CV, if you could show it in an interview.
