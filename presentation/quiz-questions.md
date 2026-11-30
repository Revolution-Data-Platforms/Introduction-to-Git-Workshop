# Quiz Question Pack: Introduction to Git Workshop

Thirteen "Rewind" questions for the workshop deck. Each one covers an earlier part than the one being taught, never the current one, so it doubles as spaced practice. Questions are conceptual and do not depend on command syntax.

The quiz is built in the Introduction to Git Workshop Mentimeter, on slides 10 to 26, after the self-assessment and the warm-up question, in the launch order below, so a single leaderboard builds up across the whole session. See the setup checklist in [presenter-guide.md](presenter-guide.md).

## When to run them

Run the questions in three batches, each about the part just finished:

- Questions 1 to 5 at the start of Part 2, about Part 1.
- Questions 6 and 7 at the start of Part 3, about Part 2.
- Questions 8 to 13 in the wrap-up, about Part 3.

In the Introduction to Git Workshop Mentimeter, slide 1 is the title, the self-assessment is on slides 2 to 6, and the warm-up question is on slide 7, followed by a leaderboard on slide 8. Run them, then park on slide 9 until Part 2.

- Slide 9: "Back to the workshop" text slide. Park here until Part 2.
- Slides 10 to 14: questions 1 to 5, then slide 15, a leaderboard.
- Slide 16: text slide. Park here until Part 3.
- Slides 17 and 18: questions 6 and 7, then slide 19, a leaderboard.
- Slide 20: text slide. Park here until the wrap-up.
- Slides 21 to 26: questions 8 to 13, then slide 27, the final leaderboard.

The text slides give you a safe place to stop between batches, so the next questions are not shown early. In Mentimeter, a question's Add leaderboard switch creates the leaderboard slide straight after it. It is on for the warm-up and questions 5, 7 and 13, and off for every other question. Leave the switches as they are: turning one off deletes its leaderboard slide, and turning on the others adds a leaderboard after every question, which costs several minutes.

## Warm-up question

The self-assessment includes a teaser, "What best describes a Git commit?" (Mentimeter slide 7, straight after the self-assessment). Deck slide 7 shows the same question with four options, A to D. The correct answer is A, a snapshot of the project at a point in time. Keep the Mentimeter version to the same four options.

## Rebuilding the Mentimeter quiz

The quiz is already built in the Introduction to Git Workshop presentation. To rebuild it:

1. Create one presentation in a free Mentimeter account and add 13 **Select Answer** slides from the **Quiz Competition** section (the scored multiple choice type), in the order below.
2. Paste the question and the four options exactly as written. Mark the correct option and set the timer to 15 seconds. Switch Add leaderboard on only for the last question of each batch (questions 5, 7 and 13), which adds a leaderboard slide straight after it.
3. Keep scoring on. Add a "Back to the workshop" text slide before each batch.
4. The self-assessment, warm-up and 13 Rewind slides show the join code 1509 1500. If the code changes, or you rebuild the presentation, copy the new code into the slides with Find and Replace in PowerPoint. If you rebuild, also replace the QR code, because it links to the old presentation.
5. Rehearse alone, on one device. Every participant counts toward the free plan's monthly limit of 50, so avoid rehearsing with colleagues. Check Mentimeter's current free plan limits before the session.

## Backup: Teams meeting Polls

Create the same 13 questions in advance under **Polls** in the Teams meeting, using the **Multiple Choice Quiz** type, so they are ready if Mentimeter fails. Launch each one from the matching Rewind slide. This poll type marks correct answers but has no points or leaderboard, so say the correct answer aloud after each poll closes.

## Questions in launch order

| Launch order | Slide | Covers | Correct |
| --- | --- | --- | --- |
| 1 | 19 | Section 1 | B |
| 2 | 20 | Section 2 | C |
| 3 | 21 | Section 3 | A |
| 4 | 22 | Section 4 | D |
| 5 | 23 | Conventional Commits | B |
| 6 | 32 | Section 5 | D |
| 7 | 33 | Section 6 | C |
| 8 | 47 | Section 7 | A |
| 9 | 48 | Section 8 | A |
| 10 | 49 | Section 10 | D |
| 11 | 50 | Section 11 | B |
| 12 | 51 | Section 12 | A |
| 13 | 52 | Section 12 (cloning) | C |

### Question 1: Section 1

Deck slide 19. Run at the start of Part 2.

**Why does Git need your name and email?**

- A. To sign you in to GitHub
- B. To record who made each commit (correct)
- C. To send notifications about your repository
- D. To decide who may push

Why: Misconception (A): the name and email are not your GitHub sign-in. Git writes them into each commit. Signing in to GitHub comes later, in Section 5.

### Question 2: Section 2

Deck slide 20. Run at the start of Part 2.

**You delete the hidden `.git` folder. What happens?**

- A. Your files are deleted along with the history
- B. Nothing, because Git keeps a backup elsewhere
- C. The history is gone but your files stay (correct)
- D. Only the staging area is cleared

Why: Git keeps the whole history inside .git, and your files live beside it. Option A is the common fear. Option B is wrong because no backup exists.

### Question 3: Section 3

Deck slide 21. Run at the start of Part 2.

**You edit `main.py` after `git add main.py`. Is the new edit staged?**

- A. No, only the version you added is staged (correct)
- B. Yes, Git now tracks the file, so the edit is staged too
- C. No, Git locks a file once it is staged
- D. No, and the version you added is discarded

Why: Misconception (B): staging does not track a file, it stores a snapshot of the version you added. Run `git add` again to stage the new edit. git status shows the file as both staged and not staged.

### Question 4: Section 4

Deck slide 22. Run at the start of Part 2.

**You changed two files but staged only one. What goes in the commit?**

- A. Both files, because both changed
- B. Nothing, until every changed file is staged
- C. The staged file, and the other file's changes are lost
- D. Only the staged file (correct)

Why: A commit takes only what is staged. The other file's changes stay in the working directory for a later commit.

### Question 5: Conventional Commits

Deck slide 23. Run at the start of Part 2.

**In `feat(calculator): accept user input`, what does `feat` tell you?**

- A. The commit was made on a feature branch
- B. The change adds new behaviour (correct)
- C. The part of the code that changed
- D. The commit is part of a pull request

Why: Misconception (A): the type describes what the change does, not where it was made. The Section 8 commit is feat because it adds input handling, even though the branch is called feature/refactor-calculator. C describes the scope, calculator.

### Question 6: Section 5

Deck slide 32. Run at the start of Part 3.

**Why create the GitHub repository empty?**

- A. A README on GitHub would overwrite your local files
- B. An empty repository uploads faster
- C. GitHub only accepts one push to a new repository
- D. A README on GitHub adds a commit you do not have (correct)

Why: Option A is the common worry. Nothing is overwritten. The first push is rejected because GitHub has a commit your computer does not have.

### Question 7: Section 6

Deck slide 33. Run at the start of Part 3.

**After `git push`, what is on GitHub?**

- A. Your working directory, kept in sync as you edit
- B. Your staged changes as well as your commits
- C. Copies of your commits (correct)
- D. Nothing until you open a pull request

Why: Misconception (A): working files do not sync. Only committed work is pushed, and staged changes stay on your computer (B).

### Question 8: Section 7

Deck slide 47. Run at the wrap-up.

**What is a branch?**

- A. A label that points to a commit (correct)
- B. A copy of all your files
- C. A separate repository on GitHub
- D. A folder on your computer

Why: Misconception (B): a branch is not a copy of the files. It is a movable label on a commit, which is why creating one is instant.

### Question 9: Section 8

Deck slide 48. Run at the wrap-up.

**You commit on the feature branch. What happens to `main`?**

- A. Nothing, main stays where it was (correct)
- B. main gets the new commit too
- C. main is locked until the branch is merged
- D. main catches up when you switch back to it

Why: Only the branch you are on moves. Option B is the common mistake.

### Question 10: Section 10

Deck slide 49. Run at the wrap-up.

**What does opening a pull request do?**

- A. It merges your branch into main
- B. It uploads your commits to GitHub
- C. It locks main until the review is finished
- D. It proposes a merge for others to review (correct)

Why: The push already uploaded the commits (B). A pull request asks for the merge and starts the review. Nothing is merged until someone selects merge.

### Question 11: Section 11

Deck slide 50. Run at the wrap-up.

**`main` has not moved since you branched, and you run `git merge` on the command line. What happens?**

- A. Git adds a new merge commit
- B. main fast-forwards to your last commit (correct)
- C. Git refuses, because the branches differ
- D. Git squashes your commits into one

Why: Misconception (A): a merge does not always create a merge commit. When main has not moved, git merge on the command line just moves the label forward. GitHub's default merge button is different: it always creates a merge commit.

### Question 12: Section 12

Deck slide 51. Run at the wrap-up.

**Why does `git branch -d` warn after a squash merge?**

- A. One new commit on main replaced your commits (correct)
- B. The branch is still checked out
- C. The branch is already deleted on GitHub
- D. Squash merges leave the branch unpushed

Why: A squash merge adds one new commit to main and leaves your branch commits out of main's history, so Git cannot see that the branch was merged. In the tutorial's order, git branch -d warns and still deletes the branch. If Git refuses with "not fully merged" instead, check the pull request is merged, then use git branch -D.

### Question 13: Section 12 (cloning)

Deck slide 52. Run at the wrap-up.

**You clone your repository on a second computer. What do you get?**

- A. Only the latest version of the files
- B. An empty repository linked to GitHub
- C. Every commit, with origin already set (correct)
- D. A copy that updates whenever GitHub changes

Why: Misconception (A): a clone is not just a download of the files. It has the whole history and an origin remote. Misconception (D): a clone does not stay in sync. It changes only when you pull.
