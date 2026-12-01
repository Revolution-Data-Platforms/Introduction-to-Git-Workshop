# Presenter Guide: Introduction to Git Workshop

This guide supports the full workshop format for Revolution Data Platforms (RDP), a hands-on session paced for about 2.5 hours, including three short breaks, in a 3 hour booking, run remotely on Microsoft Teams. Every command below matches `docs/tutorial.md`, so attendees who follow the tutorial see the same commands in the same order.

The deck includes spaced retrieval checkpoints: 14 "Rewind" questions and 3 "Draw it" group drawings on a shared whiteboard, for a small group of about 10 people. The question pack is in [quiz-questions.md](quiz-questions.md).

## 1. Format at a glance

| Format | Length | Deck | Attendee activity | Presenter activity |
| --- | --- | --- | --- | --- |
| Full workshop: hands-on, remote | About 2.5 hours including three short breaks, in a 3 hour booking | `presentation/introduction-to-git-workshop.pptx` and `presentation/introduction-to-git-workshop.pdf` (66 slides) | Follow `docs/tutorial.md` on their own machine, answer the Rewind questions and draw on a shared whiteboard. | Demo briefly, then let attendees work. Run the checkpoints. |

Deck file paths are relative to the repository root. The deck ships as a PowerPoint file and a PDF.

## 2. Before the session checklist

Presenter setup:

- [ ] Latest Git installed. Run `git --version`. It must be 2.28 or newer.
- [ ] Signed in to GitHub in the browser, under the presenter account.
- [ ] An empty GitHub repository named `git-workshop-demo` under the presenter account, for your own demonstration. No README, no `.gitignore`, no licence. An empty repository means the first push has nothing to clash with.
- [ ] Terminal font size large, light theme. Attendees must read the shared screen.
- [ ] Python 3 installed. Run `python --version`. On macOS or Linux use `python3 --version`. On Windows use `py --version`.
- [ ] The deck open and ready to present.
- [ ] Tutorial link ready to share. See guide Section 7 (Links).
- [ ] Workshop repository link ready to share. See guide Section 7 (Links).
- [ ] The tutorial Section 8 refactored code ready in a scratch file, so you can paste it if you show that step.
- [ ] Run `git config --global --list` and note your real name and email first, so you can restore them after your demonstration.
- [ ] To show the sign-in during your demonstration, delete the `git:https://github.com` entry in Windows Credential Manager beforehand. If you have never signed in on this machine, there is no entry to delete.

Checkpoint setup:

- [ ] **Mentimeter account.** Create a free account at mentimeter.com. The free plan allows 50 participants per month across all presentations. Check your account's current limit before the session, because Mentimeter's free plan terms depend on when the account was created.
- [ ] **Check the quiz.** In the Introduction to Git Workshop Mentimeter, slide 1 is the title, the self-assessment is slides 2 to 6, the warm-up question is slide 7, and the 14 Rewind questions are on slides 11 to 30, with leaderboards, text slides and audience Q&A slides between the batches. The Q&A slides are 10, 18, 23 and 32. Add leaderboard is switched on only for the warm-up and questions 5, 7 and 14, which is what creates the leaderboard slides 8, 16, 21 and 31. Leave these switches as they are, because turning one off deletes its leaderboard slide. Open it and check the answers against [quiz-questions.md](quiz-questions.md). One presentation gives one leaderboard for the whole day.
- [ ] **Rehearse alone.** Run through the quiz yourself on one device. Every participant counts toward the monthly 50, so do not rehearse with colleagues.
- [ ] **Join code.** The self-assessment, warm-up and 14 Rewind slides show the join code 1509 1500. Before the session, check the code in Mentimeter's Share panel, and if it has changed, update the slides with Find and Replace in PowerPoint. The QR code opens the presentation's own link, so it does not depend on the code.
- [ ] **Share the right tab.** Attendees answer at menti.com while you share the Mentimeter browser tab in Teams. Keep it open in its own tab or window. Run the self-assessment (Mentimeter slides 2 to 6), the warm-up question (slide 7) and its leaderboard (slide 8), then park on slide 9 until Part 2. During each Rewind batch, keep the Mentimeter tab shared and read the answers from the speaker notes or [quiz-questions.md](quiz-questions.md). Show the deck's Rewind slides only if Mentimeter fails.
- [ ] **Teams Polls backup.** Before the meeting, create the same 14 questions as Multiple Choice Quiz polls in the meeting's Polls tab, so they are ready if Mentimeter fails. This poll type marks correct answers but has no points or leaderboard, so say the answer aloud. If Mentimeter fails at the start, skip the self-assessment and ask the warm-up question aloud.
- [ ] **Whiteboard.** The drawings use Microsoft Whiteboard in the Teams meeting. Check that your Teams licence includes it. Start it in the meeting (Share, then Whiteboard) at the start of Part 2, and label three areas Part 1, Part 2 and Part 3 so each drawing has its own space. Test beforehand with a second person that attendees can edit the board, not just view it. If they cannot edit, ask them what to draw and draw it yourself.
- [ ] **Prize sound effects.** Deck slide 7 plays a drum roll when it opens, then a crowd "wow" and applause on the cymbal crash. Share your screen or window in Teams with Include sound turned on, and check with a second person that they hear it.

Ask attendees beforehand:

- [ ] Install Git from git-scm.com and confirm `git --version` shows 2.28 or newer.
- [ ] Install Python 3 and confirm `python --version`, or `py --version` on Windows.
- [ ] Have a text editor ready. On Windows, use VS Code or Notepad, because `nano` works only in Git Bash.
- [ ] Create a GitHub account, sign in at github.com and check that you can create a repository. Company-managed GitHub accounts may block personal repositories or collaborators, so use a personal account if yours does.
- [ ] Windows attendees can use PowerShell or Git Bash. Both work with Git for Windows.
- [ ] Have a phone or second device ready for the quiz, because the screen is full of terminal and tutorial windows.
- [ ] Attendees can pair up for the Section 11 review step. Pairs swap GitHub usernames so they can add each other as collaborators.

## 3. Timing and structure

The workshop is paced for about 2.5 hours, including three short breaks, and the rest of the 3 hour booking is buffer. The time boxes below are a guide, not a strict schedule: extend a work block when most people are still going.

The plan has about 33 minutes of presenting (including the close, which is mostly questions), 70 minutes of hands-on work, 34 minutes of checkpoints, 7 minutes for the self-assessment and 15 minutes of breaks.

Each part follows the same pattern: a short demo, then a work block where attendees work through the tutorial sections on their own while you watch the Teams chat. The Rewind questions and the drawing run at the start of the next part and cover the part before it.

| Block | Starts at | Time box | Slides | What happens |
| --- | --- | --- | --- | --- |
| Opening | 0:00 | 7 min | 1 to 7 | Cover, session plan, before you start, the workshop repository, how to use the materials, the quiz and the leaderboard prize. |
| Self-assessment and warm-up | 0:07 | 7 min | 8 to 9 | Slide 8 shows the Mentimeter join code and QR code. Run the self-assessment (Mentimeter slides 2 to 6), then the warm-up question on Mentimeter slide 9 with deck slide 9 on screen. |
| Part 1 demo | 0:14 | 8 min | 10 to 17 | What Git does, the three areas, then a one-minute demo of Sections 1 to 4 and Conventional Commits. |
| Part 1 work | 0:22 | 15 min | 18 | Attendees do Sections 1 to 4. |
| Break | 0:37 | 5 min | 19 | Optional. Extend it, shorten it or skip it depending on the time. |
| Part 2 checkpoints | 0:42 | 11 min | 20 to 27 | Rewinds 1 to 5 (about 5 min) and Draw it: Part 1 (about 6 min: 3 to draw, 2 for two or three people to explain, 1 for the model answer). |
| Part 2 demo | 0:53 | 5 min | 28 to 30 | Section 5, signing in and Section 6. |
| Part 2 work | 0:58 | 20 min | 31 | Attendees do Sections 5 and 6. |
| Break | 1:18 | 5 min | 32 | Optional. Extend it to 10 minutes if the group is tired, or skip it if you are running late. |
| Part 3 checkpoints | 1:23 | 9 min | 33 to 37 | Rewinds 6 and 7 (about 2 min) and Draw it: Part 2 (about 7 min). |
| Part 3 demo | 1:32 | 8 min | 38 to 47 | Branches and merging, the pull request flow, the merge options and a short demo of Sections 7 to 12, ending with cloning your repository. |
| Part 3 work | 1:40 | 35 min | 48 | Attendees do Sections 7 to 12, including the clone step. |
| Break | 2:15 | 5 min | 49 | Optional. The last break. Skip it if you are past about 2 hours 30 minutes. |
| Wrap-up checkpoints | 2:20 | 14 min | 50 to 59 | Rewinds 8 to 14 (about 7 min) and Draw it: Part 3 (about 7 min). |
| Close | 2:34 | 5 min | 60, 65, 66 | Troubleshooting, recap and questions. Undo commands, the fork route and merge conflicts (slides 61 to 64) are optional. |

The plan ends at about 2:39. Start times assume every block uses its full time box.

The blocks add up to about 2 hours 39 minutes, including three 5-minute breaks, which leaves about 21 minutes of the 3 hour booking as buffer. Without the breaks the plan is about 2 hours 24 minutes. The work blocks are 15, 20 and 35 minutes: Part 1 is a few short local commands, Part 2 depends mostly on signing in, and Part 3 has the most steps. The tutorial itself is estimated at 2 to 3 hours of hands-on time, and the work blocks give 70 minutes, so expect people to need more time, especially for signing in and Section 8. Use the buffer to extend a work block rather than cutting a checkpoint, and skip a break first if time is short. Anything unfinished can be completed afterwards with `docs/tutorial.md`.

If you run long, skip the breaks, starting with the last one, and the optional slides 61 to 64, keep all three drawings, and trim the Rewinds to the ones that target the strongest misconceptions (3, 5, 8 and 11).

If you have about 15 minutes of buffer left at the close, run the optional merge conflict segment before the recap. Merge conflicts are an intermediate topic, so give it time only after the main route is done. Show slide 63 to explain how two branches that change the same line collide, then slide 64 to show the conflict markers and the fix, in about 5 minutes. Then give attendees about 10 minutes to work through the tutorial appendix "Optional: Resolve a Merge Conflict" in either copy of their `git-workshop-demo` repository, the original folder or the clone in `clone-practice`. If there is no time, point people to the appendix as follow-up practice.

Running a part:

1. Show the demo slides for the part. Demo each section for about a minute and let attendees run it themselves.
2. Show the "Your turn" slide, start a timer and tell attendees to work through the tutorial. Ask them to type each command themselves and copy only fiddly items such as URLs, email addresses and the Section 8 code. Walk the Teams chat and answer questions.
3. At the start of the next part, run the Rewind questions about the part before, then the drawing, then the next demo.

The full deck runs to 66 slides in this order:

| Slide | Title | Slide | Title |
| --- | --- | --- | --- |
| 1 | Cover | 34 | Rewind 6 (Section 5) |
| 2 | Session plan | 35 | Rewind 7 (Section 6) |
| 3 | Before you start | 36 | Draw it: Part 2 |
| 4 | The workshop repository | 37 | Model answer: Part 2 |
| 5 | How to use the materials | 38 | Branches and merging |
| 6 | The quiz | 39 | Section 7: Creating a branch |
| 7 | Leaderboard prize (a joke) | 40 | Section 8: Changing and committing |
| 8 | Self-assessment | 41 | Section 9: Pushing the branch |
| 9 | Warm-up question | 42 | The pull request flow |
| 10 | Part 1 divider | 43 | Section 10: Opening a pull request |
| 11 | What Git does | 44 | Section 11: Reviewing and merging |
| 12 | The three areas | 45 | Section 11: Merge options |
| 13 | Section 1: Your Git identity | 46 | Section 12: Cleaning up |
| 14 | Section 2: Creating a repository | 47 | Section 12: Cloning your repository |
| 15 | Section 3: Staging files | 48 | Your turn: Part 3 |
| 16 | Section 4: Your first commit | 49 | Break |
| 17 | Conventional Commits | 50 | Rewind 8 (Section 7) |
| 18 | Your turn: Part 1 | 51 | Rewind 9 (Section 8) |
| 19 | Break | 52 | Rewind 10 (Section 10) |
| 20 | Part 2 divider | 53 | Rewind 11 (Section 11) |
| 21 | Rewind 1 (Section 1) | 54 | Rewind 12 (Section 12, pulling) |
| 22 | Rewind 2 (Section 2) | 55 | Rewind 13 (Section 12, deleting the branch) |
| 23 | Rewind 3 (Section 3) | 56 | Rewind 14 (Section 12, cloning) |
| 24 | Rewind 4 (Section 4) | 57 | Draw it: Part 3 |
| 25 | Rewind 5 (Conventional Commits) | 58 | Model answer: fast-forward and merge commit |
| 26 | Draw it: Part 1 | 59 | Model answer: squash merge |
| 27 | Model answer: Part 1 | 60 | Troubleshooting |
| 28 | Section 5: An empty GitHub repository | 61 | Optional: Undo commands |
| 29 | Signing in to GitHub | 62 | Optional: contributing through a fork |
| 30 | Section 6: Linking and pushing | 63 | Optional: how a merge conflict happens |
| 31 | Your turn: Part 2 | 64 | Optional: resolving a merge conflict |
| 32 | Break | 65 | Recap and next steps |
| 33 | Part 3 divider | 66 | Questions |

Checkpoint facilitation:

- **Warm-up.** After the overview, quiz and prize slides, show slide 8 so everyone can join the Mentimeter with the code or QR code. Run the self-assessment (Mentimeter slides 2 to 6), then the warm-up question on Mentimeter slide 7 while deck slide 9 is on screen, and show its leaderboard on Mentimeter slide 8. Then park Mentimeter on slide 9 until Part 2. The warm-up is not one of the 14 Rewinds.
- **Rewind.** Rewinds run in batches at the start of the next part, so each question covers an earlier part than the one you are about to teach. Run Rewinds 1 to 5 at the start of Part 2, 6 and 7 at the start of Part 3, and 8 to 14 in the wrap-up. This is delayed retrieval practice and never a check on what you just taught. Keep the Mentimeter tab shared for the whole batch and open each question in turn. Each question has a 15-second answer timer. When it ends, show the result and say the answer in one sentence. The answer and the misconception it targets are in the speaker notes and in [quiz-questions.md](quiz-questions.md). The deck's Rewind slides are the backup if Mentimeter fails, and they show no answer.
- **Draw it.** Share the Teams whiteboard and give everyone the time box on the slide to add to one drawing. Suggest each person takes one piece, such as one area or one step. Then ask two or three people to explain their piece, fix anything wrong together, and show the model answer on the next slide. If the group prefers, each person can draw their own version in a separate part of the board and explain it instead. Rewind 13 asks why `git branch -d` warns after a squash merge, so use the Part 3 drawing to show it.
- **Leaderboard.** The Mentimeter has a leaderboard slide after the warm-up and after each batch, the last one at the end (slides 8, 16, 21 and 31). Each comes from the Add leaderboard switch on the question before it, and every other question has the switch off. Park on the "Back to the workshop" text slide between batches so the next questions are not shown early. Before the self-assessment, deck slide 6 introduces the quiz and slide 7 announces the joke prize for the winner of the final leaderboard. The drum roll plays as the slide opens and the prize appears on the cymbal crash, with a crowd "wow" and applause. The disclaimer and the fine print, which includes the waiver, then appear together. Congratulate the winner when the final leaderboard appears, and remind them about the waiver. The real prize is bragging rights.

Facilitation tips:

- Slides 4 and 5, "The workshop repository" and "How to use the materials", take about three minutes together during the opening. Say that the workshop repository holds the learning materials, and that attendees read them on GitHub or download them. Ask everyone to open the tutorial in the browser now, next to their terminal, and to confirm that they will work in a new folder of their own called `git-workshop-demo`, created in Section 2, plus an empty GitHub repository of their own, created in Section 5. Say clearly that the main-route exercises do not run inside a clone of the workshop repository. The only time attendees clone the workshop repository is for the optional fork appendix, which uses `main.py` and `examples/main_updated.py`.
- Conventional Commits. Slide 17 shows the pattern `type(scope): description`, where the type says what kind of change it is, the optional scope says which part of the code it touches and the description says what the change does. The scope is optional, so `feat: add basic calculator` is a complete and valid message. The description is required. Say that the tutorial has a full table of types and that teams can agree on their own set. Add the length guideline: aim for 50 characters or fewer in the first line, and never more than 72, because GitHub cuts off longer first lines. The examples panel on that slide shows real messages from this repository, such as `docs(workshop): support PowerShell as well as Git Bash`, and attendees can browse the whole history in the repository's commits on GitHub.
- Signing in is the slow part. Walk the room during Part 2. Watch for browsers showing a password prompt. GitHub stopped accepting account passwords for Git operations on 13 August 2021.
- `master` versus `main`. Some attendees see `master` because Git is older than 2.28 or `init.defaultBranch` is not set. The fix is `git branch -M main`.
- PowerShell versus Git Bash. `ls -la` fails in PowerShell because `ls` is an alias for `Get-ChildItem`. Use `Get-ChildItem -Force`, or run the command in Git Bash. The tutorial shows a **Git Bash, macOS or Linux** block and a **Windows PowerShell** block wherever the commands differ, and everything else works in either shell.
- Pushing to the wrong remote. Check `git remote -v`. If `origin` already exists, change the URL with `git remote set-url origin <url>`.
- Rejected push because the repository was created with a README. GitHub then has a commit the attendee does not have. Run `git pull --rebase origin main`, then `git push -u origin main`.

## 4. Your demonstration during the workshop

Attendees work in their own `git-workshop-demo` folder and their own empty GitHub repository. You demonstrate the same workflow in your own `git-workshop-demo` folder, so nobody copies your commands into a folder they do not own.

Work through the tutorial sections in order and run the same commands on your screen. Explain each command once, let the room run it, then move on. Do not narrate every keystroke. Keep your demonstration repository visible while you walk the room, so people can look at it when they hit a problem.

End the Part 3 demo with the clone step on slide 47. From your `git-workshop-demo` folder, go up one level, make a `clone-practice` folder and clone your demonstration repository into it, as if you were on a second computer. Point out that `git log --oneline` shows the same history, that `git remote -v` already lists `origin` without a `git remote add`, and that `git status` says the branch is up to date with `origin/main`. Then say when to clone and when to link: clone a repository you do not have yet, link a folder that already has commits, as in Section 6, and clone only once on each computer, then pull. In PowerShell, `mkdir` also prints a folder listing, which is harmless. If someone sees "destination path 'git-workshop-demo' already exists", they ran `git clone` in the folder that already holds their original repository.

## 5. Resetting your demonstration repository

1. Delete the local folders. Run these commands in the folder that holds `git-workshop-demo`.

**Git Bash, macOS or Linux**

```bash
rm -rf git-workshop-demo
# Only if you made it in Section 12
rm -rf clone-practice
```

**Windows PowerShell**

```powershell
Remove-Item -Recurse -Force git-workshop-demo
# Only if you made it in Section 12
Remove-Item -Recurse -Force clone-practice
```

2. On GitHub, delete the `git-workshop-demo` repository. Open **Settings**, scroll to **Danger Zone**, select **Delete this repository**, then confirm. Create it again with no README, no `.gitignore` and no licence. Use a new name such as `git-workshop-demo-2` if you prefer to skip the deletion.
3. On a shared machine, undo the global config changes. If your demonstration used the values `Demo Presenter` and `demo.presenter@example.com`, put your own values back. Record the previous values first with `git config --global --list` before the session starts. To remove a setting use `git config --global --unset user.name`, `git config --global --unset user.email` or `git config --global --unset init.defaultBranch`. Restore the original values with `git config --global user.name "Original Name"` and `git config --global user.email "original@example.com"` if you noted them.

## 6. Fallback when GitHub or the network fails

Keep your demonstration moving with a local bare repository standing in for GitHub.

```bash
git init --bare ../demo-remote.git
git remote set-url origin ../demo-remote.git
git push -u origin main
```

Use `git remote set-url origin ../demo-remote.git` because `origin` already exists from your demonstration repository (use `git remote add origin ../demo-remote.git` only if no origin exists yet).

Then run the branch, change, commit and push steps as normal, using the same remote path for the branch push. Merge locally with:

```bash
git switch main
git merge feature/refactor-calculator
git push origin main
git log --oneline --graph
git branch -d feature/refactor-calculator
git push origin --delete feature/refactor-calculator
git fetch --prune
```

For the pull request, show the pull request flow diagram slide instead of the GitHub interface. Say that a pull request is the conversation and review step, and that the bare repository stands in for the remote while the network is down.

To show the clone step, use the bare repository as the URL. Give the new folder a name, because Git would otherwise call it `demo-remote`:

```bash
cd ..
mkdir clone-practice
cd clone-practice
git clone ../demo-remote.git git-workshop-demo
cd git-workshop-demo
git remote -v
```

Clean up afterwards. Run these commands from your original `git-workshop-demo` folder.

**Git Bash, macOS or Linux**

```bash
rm -rf ../demo-remote.git
# Only if you showed the clone step
rm -rf ../clone-practice
```

**Windows PowerShell**

```powershell
Remove-Item -Recurse -Force ../demo-remote.git
# Only if you showed the clone step
Remove-Item -Recurse -Force ../clone-practice
```

## 7. Links

Links are relative to this `presentation/` folder.

- Tutorial: [docs/tutorial.md](../docs/tutorial.md)
- Check-in assessment: [docs/check-in-assessment.md](../docs/check-in-assessment.md)
- Diagrams: [presentation/diagrams/](diagrams/). The `.drawio.svg` files open and edit in [draw.io](https://www.drawio.com).
- README: [README.md](../README.md)
- Workshop repository for attendees to read or download: [github.com/Revolution-Data-Platforms/Introduction-to-Git-Workshop](https://github.com/Revolution-Data-Platforms/Introduction-to-Git-Workshop)
