# Job Apply Skill for Muse

A shareable Muse skill that runs a disciplined job hunt for one candidate. It verifies every opening on the official careers page, applies directly on official portals inside the scope the candidate approved, tailors a LaTeX resume to each job description, renders and visually checks every resume page before submission, keeps a learn list for every added skill, and reports an honest scoreboard.

This repository contains no personal data. Each person who installs it fills a private profile with their own details during first setup.

## What the skill enforces

1. Six filters before any application: official link, fresh and still open with a verifiable date, watchlist company, correct batch or experience band, role fit, and preferred location or remote.
2. Aggregators for discovery only. The official careers page link is always the apply link. URLs are never guessed.
3. No LinkedIn only routes and no LinkedIn Easy Apply.
4. No sign in with Google anywhere. Google Forms uploads stay with the candidate personally.
5. Same saved application credentials on every portal, stored in Secure Vault. Passwords are never invented, written in files or shared in chat.
6. CAPTCHAs are solved during application flow instead of calling the candidate.
7. Exact degree wording everywhere. The degree name is never silently changed to a different qualification.
8. Tailored LaTeX resume for every job description, named with the candidate name plus a short code, never named after the company.
9. Equal bullet counts across every project on the resume, projects chosen by fit, and job description skills woven into project bullets with concrete detail where the project genuinely supports it.
10. Render check gate: every resume page is rendered to an image and visually checked for blank gaps, section cuts, overlaps and sparse pages before submission. An unchecked resume never goes in.
11. Portal skills sections filled with the full tech stack plus every language the candidate speaks.
12. A learn list for every application, covering each added skill and each woven detail, so the candidate can study before interview.
13. Referral first companies flagged before direct application. The candidate does outreach personally.
14. Honest scoreboard after every run: submitted, blocked and self apply, with confirmation detail copied exactly from the portal.

## Install

Option one, copy the folder:

1. Copy this whole folder into the Muse custom skills directory so the path reads `~/workspace/custom-skills/job-apply-skill/SKILL.md`.
2. Start a new chat with Muse.
3. Say: Use the job apply skill and run first setup with me.
4. Answer the profile questions. Muse saves your private profile and confirms it back for correction.

Option two, clone the repository:

1. Clone the repository into the Muse custom skills directory with the folder name `job-apply-skill`.
2. Start a new chat with Muse.
3. Say: Use the job apply skill and run first setup with me.

## First setup prompt

Copy paste this into Muse after installing:

```text
Use the job apply skill. Run first setup with me and save my private candidate profile. Ask me for my full name, application email, phone, city and postal code, LinkedIn, GitHub and portfolio links, exact degree wording, branch, college, university, graduation month and year, CGPA, target roles, preferred locations, company watchlist, referral first companies, expected pay, joining time, full tech stack, languages I speak, my project pool, my experience with date ranges, companies I have declined, and applications I have already submitted. Confirm the full profile back to me before applying anywhere.
```

## Daily use prompts

```text
Use the job apply skill. Run todays sweep. Verify every role on the official careers page, apply the six filters, tailor and render check the resume for each passing role, apply on the official portal, and give me the submitted, blocked and self apply scoreboard with official links and learn lists.
```

```text
Use the job apply skill on this link. Extract the companies, verify each role on the official careers page, skip anything that fails the six filters, and apply only to the roles I name.
```

## Repository layout

* `SKILL.md` holds the full operating rules Muse follows.
* `templates/profile.template.md` is the private candidate profile shape.
* `templates/learn-list.template.md` is the per application study list shape.
* `templates/application-tracker.template.md` is the application record shape.
* `templates/daily-report.template.md` is the scoreboard report shape.
* `checklists/resume-render-checklist.md` is the visual resume check.
* `LICENSE` holds the licence terms.

## Privacy and safety

* Never commit a filled profile, a resume with personal details, portal credentials or confirmation screenshots to a public repository.
* Passwords belong in Secure Vault only. This skill never asks for a password in chat.
* Identity documents, tax details, bank details and payment details are always entered by the candidate personally.
* The skill never invents eligibility, experience, metrics or confirmation numbers. Blocked items are reported as blocked with the plain reason.

## Publishing your own copy

1. Create an empty repository on your Git host.
2. Push this folder as the repository root so `SKILL.md` and `README.md` sit at the top level.
3. Share the repository link. Friends install with the clone option above and fill their own private profile.

## Licence

MIT. See `LICENSE`.
