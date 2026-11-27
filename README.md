# JD decoder

**All data here is invented.** The companies, jobs, pay and people are made up for a classroom exercise at Northgate School of Management.

A one-page website that shows first-year PGDM students (graduating in 2028) what recruiters ask for, role by role. It is built from the 40 job descriptions (JDs) in the `jds/` folder.

## What the page does

- **Six kinds of role**: marketing / brand, sales / business development, analytics, strategy / consulting, finance and operations / supply chain. Each JD is sorted by what the job involves, not by its title, and the page says why.
- **A first-years switch**, on by default, that hides the JDs open only to 2027 graduates and says how many it hides.
- **A skills table** for the selected kind of role, showing how many JDs list each skill as required, nice to have or unclear. The original wording sits next to every count.
- **Compare mode**: two kinds of role side by side.
- **Flags**: things that look odd, such as a repost, an unrealistic JD, pay that doesn't fit, duties that don't fit the company, self-contradicting wording and misleading titles. Each flag says how sure we are.
- **A JD panel** with the full original text, the kind of role and the reason, every skill line with its status, and a link to the original file.
- **A prep plan for Analytics**: what a first-year can realistically do between December and March, with "proof you can show" for each skill.
- **How we decided**: the rules behind every count.

Every number, flag and conclusion can be clicked. It opens the JDs behind it, by id (e.g. `JD07`) and file name.

## How to open it

1. Keep all the files together in one folder, with the `jds` folder inside it.
2. Double-click `index.html`. It opens in your web browser.

You don't need the internet, an install, or a server.

## Files

| File | What it is |
|---|---|
| `index.html` | The page, with its styles and code inside it |
| `data.js` | The data for the page, generated from the JD files |
| `jds/` | The 40 original job descriptions, one file each |
| `BRIEF.md` | The original exercise brief |
| `CLAUDE.md` | Working rules for Claude |
| `README.md` | This file |

`data.js` was generated from the files in `jds/` by a short script that isn't part of this folder, so the wording is copied exactly rather than retyped. Don't edit it by hand. If a JD changes, regenerate `data.js`.

## How to publish it on GitHub Pages

1. Sign in to GitHub and create a new repository (for example `jd-decoder`). It must be public on a free account.
2. Choose **Add file → Upload files**, drag in everything in this folder, including the `jds` folder, and choose **Commit changes**.
3. Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose the `main` branch and the `/ (root)` folder, then **Save**.
4. After a minute or two the page is live at `https://<your-username>.github.io/<repository-name>/`.

Things to watch:

- GitHub Pages treats capitals as different letters. Upload the files with their names unchanged (`index.html`, `data.js`, `jds/JD01_Tarang_Beverages_Brand_Management_Intern.md` and so on).
- On GitHub Pages, some browsers download the original `.md` file instead of showing it when you click "Open the original file". The JD panel shows the same full text either way.

## Before you trust it: the counts rest on judgement calls

The page is a starting point, not an answer. Every count depends on choices a person made, and you should check them against the original files.

- **Kind of role** is our reading of each JD's duties. Six titles point the wrong way.
- **Required or nice to have** comes from the heading a line sits under, and then from its wording. A heading is a weak signal: a "required" skill may be negotiable, and a "nice to have" may still come up in the interview.
- **Unclear** means the wording contradicts itself, for example "Tableau is mandatory, preferably". These four lines are counted in their own column, not guessed.
- **Skill families** group different wordings together. "Advanced MS Excel" and "Comfort with large spreadsheets and pivot tables" are counted as the same family, but a recruiter may not mean the same level.
- **JD16** asks a summer intern for five years' experience. It is still counted in the tables but left out of the prep plan.
- **JD40** is a repost of JD22 and is counted once.
- **Sectors**: Orbit Logistics is a best guess, and Pixelpay could also be called financial services.
- **"Duties don't fit the company" flags** are hunches, not facts. Ask the placement office.

If the page says a skill is required and it isn't, a student may spend weeks on the wrong thing. Check the JDs behind any number before you act on it, and don't put skills on your CV that you can't demonstrate in an interview.
