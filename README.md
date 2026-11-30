# ARCH 540 · Student work (Fall 2026)

Page: https://genenv.github.io/arch540-2026-projects/ (repository renamed from arch540-final-project on 2026-11-05; the old Pages address no longer serves)

One page, two sections, both read at load time from the class submissions sheet ("ARCH540 Mid-review submissions", Google Sheets, UBC account):

- **Final project: mid-review** reads the `Mid-review` tab. One row per student: project title, proposal, repository, app, video (a Google Drive link or a direct mp4), thumbnail, notes.
- **Assignment 1: Vancouver Regulation Toolkit** reads the `Assignment 1` tab: the fifteen tools from the October 2 review with the discussion notes. The cross-cutting remarks come from `projects.json` on the Assignment 1 page (https://genenv.github.io/arch540-a1-toolkit/).

Students edit their own row in the sheet; nothing in this repository has to change for the page to update. The page tolerates the usual slips: a GitHub page title pasted into the repository cell, a GitHub Pages address in place of the repository, a missing title, a missing video.

- `index.html` is the whole site. The sheet id and the tab gids are in the `SHEET` and `TABS` constants at the top of the script.
- `APP_MOVED` (next to those constants) maps an app address that has moved to its current one, for a row whose sheet cell still holds the old address. Kevin Jinn's app (`1982-viewer` to `gp-nt-code`, 2026-11-30) is the only entry; remove it once the `App URL` cell in his row is updated.
- `data/midreview.csv` and `data/assignment1.csv` are a saved copy of the two tabs, used only when the sheet cannot be reached (the page then says so). `./refresh_data.sh` updates them; commit the result.
- `video/` and `img/` hold the clips cut from the mid-review recording (and their poster frames) for students who had no accessible video of their own; `data/review_clips.json` lists them. The page uses a clip only when the sheet and the Drive folder give nothing playable, and labels it "Clip from the mid-review recording". A release would keep the repository smaller; the files are in the repository because creating releases is blocked from the Claude session.
- Comments posted on the page go to the same Google Form as the Assignment 1 page and are shown from its response sheet; delete a row there to remove a comment. Mid-review comments are stored with the key `<title> (mid-review)`.
- Page views are counted by GoatCounter (site `arch540`).
