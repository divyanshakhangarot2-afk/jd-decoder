# Instructions for Claude: JD decoder

This folder is a classroom exercise for first-year business students who do not write code. All data here is invented.

## Context

A group of first-year PGDM students at Northgate School of Management wants to understand what recruiters ask for, role by role, from 40 internship and management-trainee job descriptions.

## Files

- `jds/`: 40 job descriptions in Markdown, one per file; the file name is the JD's id

## Prefer the simpler option

Ask these in order, and only move to the more complex answer when the simpler one can't work:

1. Can it be done entirely in HTML and JavaScript? If not, use Python for the backend.
2. Can it run as a single page? If not, agree a clear folder structure with the student first.
3. Can it work without calling an AI model from inside the app? If not, agree with the student how any API key is stored before building, and never put a key inside a page.
4. Can it run on a double-click? If not, stop and say so: a local server is beyond this course.

## How to work

- Explain your plan in plain English before you build anything, and wait for the student to agree.
- Keep everything simple: one HTML page that opens by double-clicking, with its data in a separate `data.js` file loaded by a `<script>` tag. No server, no build step, no external libraries or internet access.
- Every number, flag or conclusion the page shows must point back to the rows or files it came from, using their ids or file names, so a student can click through and check it.
- When you are unsure, say so in the data rather than guessing.
- Decide what kind of role a JD is from what the job involves, not only from its title, and say why.
- Read how each skill is worded before deciding whether it is required or nice to have.
- Use the JD file name as the evidence for every count.
- Write in plain British English. Students are not programmers, so explain what you changed after each step in a sentence or two.
