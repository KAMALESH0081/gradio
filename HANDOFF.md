# Handoff: gradio guides typo fix

Written 2026-12-20 (Chennai laptop) so work can continue on another laptop.
The Claude session cannot be transferred. Start a new one and give it this file.

## Goal
First open-source contribution: fix typos in `guides/` of gradio-app/gradio.
The user wants to type commands and make edits themselves, with Claude explaining each step and checking the output before moving on.

## Key finding: PRs are paused
gradio-app/gradio CONTRIBUTING.md (line 10) says outside pull requests are paused. The "Open a pull request" button is disabled for non-collaborators.
Maintainers ask outsiders to open a detailed issue instead (CONTRIBUTING.md line 49).
So **do not try to open a PR**. The plan changed to commenting on an existing issue.

## Done
- Forked to `KAMALESH0081/gradio`, cloned (shallow) into `...\open_source\gradio-fork`.
- Remotes: `origin` = the fork, `upstream` = gradio-app/gradio.
- Branch `fix-guide-typos`, one commit `ee3886e8ebe7ed3f6a770091fa7e55bdbfe33c71` "Fix typos in guides": 10 files, 11 one-word fixes, Markdown only. Pushed to the fork.
- Checked: the typos were still on upstream main on Dec 20, 2026, and no competing typo PR existed.
- `scripts\format_backend.bat` and `format_frontend.bat` are NOT needed (Python/JS only; this change is docs only).
- Left alone on purpose: "worl" in the curl guide (streaming output), "lamda" in create-immersive-demo.md (part of a URL).

## The 11 fixes (all under guides/)
- 04_additional-features/08_file-access.md:72 entires -> entries
- 04_additional-features/10_environment-variables.md:130 enviornment -> environment; "no no explicit" -> "no explicit"
- 04_additional-features/11_resource-cleanup.md:37 outptus -> outputs
- 03_building-with-blocks/02_controlling-layout.md:111 indvidual -> individual
- 07_streaming/03_object-detection-from-video.md:127 transfomers -> transformers
- 05_chatbots/02_chatinterface-examples.md:36 directy -> directly
- 11_other-tutorials/deploying-gradio-with-modal.md:65 environement -> environment
- 11_other-tutorials/understanding-gradio-share-links.md:16 particlarly -> particularly
- 08_custom-components/09_documenting-custom-components.md:22 REAMDE -> README
- 09_gradio-clients-and-lite/02_getting-started-with-the-js-client.md:30 Prequisites -> Prerequisites; :53 prototying -> prototyping

## Remaining
1. Post a comment on the existing issue https://github.com/gradio-app/gradio/issues/14069
   ("Docs: duplicate words and typos in user guides", open, 0 comments as of Dec 20).
   It already lists the `10_environment-variables.md:130` typos. The comment should add the OTHER 10 fixes above (9 files), mention the two intentional leave-alones, and optionally link the commit:
   https://github.com/KAMALESH0081/gradio/commit/ee3886e8ebe7ed3f6a770091fa7e55bdbfe33c71
   Status: the user was going to post this themselves. **Ask whether it has been posted.**
2. Wait for maintainer replies. If a maintainer invites a PR or asks for changes, follow them. Don't work around the pause.

## Set up on the new laptop
```
git clone https://github.com/KAMALESH0081/gradio.git gradio-fork
cd gradio-fork
git remote add upstream https://github.com/gradio-app/gradio.git
git fetch origin fix-guide-typos
git checkout fix-guide-typos
git config user.name   # set both if empty
git config user.email  # (use the GitHub no-reply address if you want to keep your email private)
```
Tip: avoid cloning inside OneDrive (many small files). Use something like `C:\dev\`.
If the branch is wanted fresh from upstream later: `git fetch upstream` then `git rebase upstream/main`.

## Starting a new Claude session
Open the project folder in VS Code, start Claude, and say: "Read HANDOFF.md (branch handoff-notes on my fork, or this file) and continue from Remaining."
To get this file: `git fetch origin handoff-notes` then `git show origin/handoff-notes:HANDOFF.md`.
