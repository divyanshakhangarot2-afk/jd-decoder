# JD Decoder: decode your career fit

**All data here is invented.** The companies, jobs, pay and people are made up for a classroom exercise at Northgate School of Management.

A career-guidance web app for first-year PGDM students. It turns the 40 job descriptions (JDs) in the `jds/` folder into simple, structured information. Students choose the roles and industries they're interested in, add the skills they have, and see what recruiters expect, how well they match, and what to work on before placements.

Live app: https://divyanshakhangarot2-afk.github.io/jd-decoder/

## What it helps you answer

1. What career domains can I explore?
2. What are recruiters looking for in my preferred domain?
3. Which skills do I already have?
4. What skills should I develop before placements?
5. Which roles and companies are the best fit for me?

## Pages

| Page | What it shows |
|---|---|
| **Home** | Choose a role (6 cards) and an industry (4 cards), or neither, then press **Explore My Career Insights**. |
| **Explore Roles** | For each role: what the job involves, and what recruiters expect, split into tools, technical skills, functional skills, soft skills, qualifications and key responsibilities. Then the JDs themselves. The Analytics page also has a December–March prep plan. |
| **My Dashboard** | Built around your interests: number of JDs, companies and industries; the most demanded skills; key responsibilities and qualifications; your match for each role; and your best-fit JDs. |
| **Skill Gap Analysis** | Add or remove your skills. See what you have, what to develop, a priority for each skill, a rough time to learn it and a learning activity. Match percentages update straight away. |
| **Industry Insights** | Bar charts of the most-mentioned skills, with switches for industry, role and type of skill; skill demand by industry; and which industries offer which roles. |
| **Compare JDs** | Pick two to four JDs and see them side by side: company, industry, role, required and preferred skills, responsibilities, eligibility and your match. Shared and unique skills are marked, with a note on which fits you best. |
| **Companies Hiring** | All 16 companies with their industry, roles, required skills, eligibility and number of JDs, filterable by industry and role. |
| **Flags & how we decided** | Things that look odd in the JDs, and the rules behind every number. Linked at the bottom of the sidebar. |

Every number can be clicked. It opens the JDs behind it, by id (e.g. `JD07`) and file name, and each JD can be read in full with a link to its original file.

The roles and industries come from the JDs:

- **Roles:** Marketing / brand, Sales / business development, Analytics, Strategy / consulting, Finance, Operations / supply chain.
- **Industries:** Consumer goods (FMCG), Financial services (BFSI), Internet and tech, Business services (consulting, analytics and logistics).

There are no HR or general-management roles in the JDs.

## Three kinds of information

| Label | Means |
|---|---|
| **From the JDs** | Copied or counted from the files in `jds/` |
| **Calculated** | Worked out from your skills and the JDs, using the rules below |
| **✦ Suggestion** | Written by AI (Claude), not in the JDs and not verified: time to learn, learning activities and the Analytics prep plan |

## How the match works

- **Match for one JD** = the required skills you have ÷ all the skills that JD requires.
- **Match for a role** = the average of your match across that role's JDs, within your chosen industry if you picked one.
- **Priority** of a missing skill: High = required in at least half of the role's JDs; Medium = required in fewer; Low = only nice to have, or the wording is unclear.

Nice-to-have skills are shown, but they don't change the percentage. This is an **indicative skills match, not a prediction of selection**.

By default the app uses only the JDs you can apply for (your graduating year). Untick **Only JDs I can apply for** to see all of them. Only 20 of the 39 unique JDs are open to 2028 graduates, so some roles have very few.

Your interests and skills are saved only in your own browser. Nothing is sent anywhere.

## How to open it

1. Keep all the files together in one folder, with the `jds` folder inside it.
2. Double-click `index.html`. It opens in your web browser.

You don't need the internet, an install, a server or an API key.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app, with its styles and code inside it |
| `data.js` | The data for the app, generated from the JD files |
| `jds/` | The 40 original job descriptions, one file each |
| `BRIEF.md` | The original exercise brief |
| `CLAUDE.md` | Working rules for Claude |
| `README.md` | This file |

`data.js` was generated from the files in `jds/` by a short script that isn't part of this folder, so the wording is copied exactly rather than retyped. Don't edit it by hand. If a JD changes, regenerate `data.js`.

## Publishing changes on GitHub Pages

This repository is published with GitHub Pages from the `main` branch. To change the app, upload new versions of the files (**Add file → Upload files**, then **Commit changes**). The live app updates within a minute or two. GitHub Pages treats capital letters as different, so keep the file names exactly as they are.

## Before you trust it: the numbers rest on judgement calls

- **Role** is our reading of each JD's duties, not its title. Six titles point the wrong way.
- **Required or nice to have** comes from the heading a line sits under, then its wording. Four lines contradict themselves (for example "Tableau is mandatory, preferably") and are marked unclear.
- **Skills** group different wordings, so "Advanced MS Excel" and "Comfort with large spreadsheets and pivot tables" both count as Excel. The sorting into tools, technical, functional and soft skills is also our choice.
- **JD40** is a repost of JD22 and is counted once, so 40 JDs are processed and 39 counted.
- **JD16** asks a summer intern for five years' experience. It is counted, but flagged as unrealistic and left out of the prep plan.
- **Industries:** Orbit Logistics is a best guess, and Pixelpay could also be called financial services.
- **Qualifications:** the JDs only say "Open to PGDM and MBA students graduating in 2027/2028". Only JD16 mentions a professional qualification (CFA Level II).

Only add a skill, or put it on your CV, if you could show it in an interview.
