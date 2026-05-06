# How to publish this for AI4GOOD submission

You'll need three accounts (all free) and ~20–30 minutes total.

## Step 1 — OSF.io pre-registration (~10 min)

1. Go to <https://osf.io/register> and create a free account.
2. Create a new project: dashboard → "Create new project" → title:
   *Promise-Keeping Under Pressure: A Pre-Registered Protocol*.
3. In the project, click **Registrations** → **New registration**.
4. Choose template: **OSF Standard Pre-Data Collection Registration**.
5. Open [`pre-registration/osf_preregistration.md`](pre-registration/osf_preregistration.md)
   and paste each section into the matching OSF form field.
6. Submit. OSF will time-stamp it permanently.
7. Back in the project settings, enable an **anonymous view-only link**
   (Sharing → Create view-only link → check "anonymize").
8. Copy that anonymous link — paste it into:
   - the top of `pre-registration/osf_preregistration.md`
   - the project page (`docs/index.html`, replace
     `https://osf.io/PROJECT_ID`)
   - the paper draft (replace `[anonymized repository]` in
     `paper_filled.tex`).

**Important:** for double-blind review, you MUST use the *anonymous*
view-only link, not the regular OSF URL — the regular URL shows your
name.

## Step 2 — GitHub repository (~10 min)

1. Go to <https://github.com/signup> and create an account if you don't
   have one. Pick a username that doesn't reveal your real name (e.g.,
   `pkr-anon-2026`) for double-blind review.
2. Create a new public repo: name it something like
   `promise-keeping-under-pressure`.
3. From this directory (`C:\Users\rithi\pgg_release`), open Git Bash
   and run:

   ```bash
   cd /c/Users/rithi/pgg_release
   git init
   git add .
   git commit -m "Initial release of protocol materials"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/promise-keeping-under-pressure.git
   git push -u origin main
   ```

4. On GitHub, go to repo Settings → Pages → Source: "Deploy from a
   branch", Branch: `main`, Folder: `/docs`. Save.
5. Within ~1 minute the page will be live at
   `https://YOUR_USERNAME.github.io/promise-keeping-under-pressure/`.

## Step 3 — Anonymize the GitHub link for review

Reviewers must not see your username. Use one of:

**Option A — anonymous.4open.science (easiest):**
1. Go to <https://anonymous.4open.science/donate>.
2. Paste your GitHub repo URL. The site mirrors it anonymously and
   gives you a `https://anonymous.4open.science/r/XXXX-YYYY/` URL.
3. Use that URL anywhere the paper says
   `[anonymized repository]`.

**Option B — second GitHub account:**
1. Create a throwaway GitHub account with a neutral name (no real
   identity).
2. Push the same code to a repo on that account.
3. Use that repo URL during review; switch to your real account for
   camera-ready.

## Step 4 — Update the paper

After Steps 1–3, in `paper_filled.tex`:

1. Search for `[anonymized repository]` and replace with the
   anonymous.4open.science URL or anonymous GitHub URL.
2. Search for `osf.io` references — replace with your anonymous
   OSF view-only link.
3. Recompile: `pdflatex paper_filled && bibtex paper_filled &&
   pdflatex paper_filled && pdflatex paper_filled`.

## Step 5 — Final review checklist before submission

- [ ] Paper compiles cleanly with no warnings.
- [ ] Both anonymized URLs (OSF + repo) actually work in a private
      browser window.
- [ ] No real names anywhere in the paper, repo, or OSF project
      (check commit author too — `git config user.name` should be
      something neutral like "anon", not your real name).
- [ ] Pre-registration timestamp on OSF is **before** the AI4GOOD
      submission deadline.
- [ ] If you ran any pilot trials before pre-registering, document them
      in `pre-registration/pilot_log.md` and explicitly note them as
      pre-registration. A reviewer who finds undisclosed prior data is
      a paper-killer.

## Important caveat

Pre-registering before running the study is what makes "pre-registered"
mean anything. If you pre-register *after* running data, that's
post-registration and reviewers will (correctly) call it out. Pre-reg
**first**, then collect data.
