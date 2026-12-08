> Adapted from *Version Control and Collaborative Development for Research Software — GitCoDev*, TUDelft, licensed [CC-BY 4.0](https://4turesearchdata-carpentries.github.io/GitCoDev/licensing.html).

# Branching and Merging with Git — DIY Tutorial

In this tutorial you will learn how to work with **branches**, how to **merge** them, how to **resolve conflicts**, and how to keep your local and remote repositories in sync. You can follow it at your own pace: read the explanations, type the commands in your terminal, and then try the 💪 exercises on your own. Every exercise has hints and a solution that you can unfold when you need them.

**How to use this tutorial**

- 💻 Type the commands yourself in a terminal. Lines starting with `#` are comments that explain what is happening, you don't need to type them.
- 💪 Exercises: try them first, open the hints if you are stuck, and open the solution only to compare.
- 🚀 Optional challenges are for when you want to go a bit deeper.
- 💻 **PRACTICAL** sections are longer exercises that live in their own files. Work through them on your own (or with a colleague).

---

## Check your starting point

Today we continue in the `free_fall` repository that you started in *Git fundamentals* (day one) and finished with the home assignment. Move into it and check its state:

```console
cd ~/Desktop/free_fall
git status                  # clean working tree
git remote -v               # origin points to your own GitHub repository

ls                          # LICENSE   README.md
                            # distance.py   time.py   velocity.py
                            # if you didn't pull fresh - untracked files: data  debug.log
cat velocity.py
```

`velocity.py` should look like this:

```python
# Final velocity of a free falling object after a given time
gravity = 9.81
time = 2.0
velocity = gravity * time
print("After", time, "s a free falling object reaches", velocity, "m/s")
```

Now look at your history:

```console
git log --oneline
```

You should see something similar to this (the exact number of commits will differ):

- the commits from day one
- 3 commits for creating and editing `velocity.py`
- 1 `.gitignore` commit on top

And `git status` should say that your branch is up to date with `origin/main`.

If you did not finish the home assignment, or your repository got messy, rebuild the starting point by following [the solution to the home assignment](https://github.com/tu-delft-library/introduction_to_version_control_with_git/blob/main/material_for_participants/PRACTICAL_putting_it_all_together.md#%EF%B8%8Fsolution-to-start-this-practical%EF%B8%8F) (`PRACTICAL_putting_it_all_together.md`).

---

## Introduction to branches

So far every commit we made went on a single line of history. A **branch** lets history split into several lines, so you can try out something new (a feature, an experiment, a fix) without touching the work that is already stable.

Some key ideas before we start typing:

- A commit is a snapshot of your project. Each commit knows its parent(s), so commits form a chain.
- A **branch** is just a movable label that points to a commit. When you commit while standing on a branch, the label moves forward to the new commit.
- `main` is the default branch. It is a branch like any other, only named by convention.
- `HEAD` is a pointer that tells you *where you are standing*: which branch (and therefore which commit) your working directory currently reflects.
- Switching branches changes the files in your working directory to match the branch you move to.
- Branches are cheap. Creating one does not copy your project, it only creates a new label.

Later we will bring branches back together with a **merge** (or a **rebase**), and we will see what happens when Git cannot decide on its own how to combine two changes: a **conflict**.

---

## New commands for branching

As we add branches, the output of `git log` becomes more crowded. So let's change one thing in our settings to make it easier to read:

```console
git config --global log.excludeDecoration 'refs/remotes/origin/HEAD'
```

This hides the position of the `HEAD` in the remote. That is rarely useful, so there is no harm in hiding it. We still keep the `origin/main` label, which tells us where in the history the remote is.

Now let's play with branches:

```console
git branch              # list branches. The * marks the branch you are standing on (main)
git branch b1           # add an argument to create a new branch
git branch              # verify the branch was created (output: b1, *main)
```

`b1` is just a name. It can be any name. Recommendation: use lowercase letters and underscores or dashes.

```console
git status              # on branch main / nothing to commit
python velocity.py      # After 2.0 s ... 19.62 m/s
git log --oneline       # (HEAD -> main, origin/main, b1): all three labels point to the same commit
git branch -m b1 b2     # rename a branch (-m for move)
git log --oneline       # branch b1 was renamed to b2: (HEAD -> main, origin/main, b2)
git branch -d b2        # delete the branch
git log --oneline       # verify main is the only branch (local and remote)
git branch -d main      # fails - you can't delete the branch you are standing on
git branch b1           # create branch b1 again
git log --oneline       # verify
git switch              # fails - no branch name given
git switch b1           # stand on branch b1
git log --oneline       # verify: HEAD -> b1
git branch b1           # fails - the branch already exists
git switch -c b2        # create and switch to b2 in one step
git log --oneline       # notice HEAD -> b2
git switch main         # switch back to main
git log --oneline       # notice HEAD -> main
```

Your output should look similar to this (the order of the decorations may differ):

```text
hash (HEAD -> main, origin/main, b2, b1) Ignore log and data files
```

You should now have three branches: `main`, `b1` and `b2`. Check with `git branch`. We will use `b1` and `b2` in the next sections, so keep them!

### 1 💪 Get familiar with branches

Follow the steps listed below:

1. Create two branches with any name you like
2. Create a new branch and switch in one step
3. Rename them and switch between them
4. Check the status message and the history in each branch you are in

When you are finished:

5. If you have a branch `master`, rename it to `main`
6. Return to the branch `main`
7. Delete all the branches you created in this exercise (**keep `b1` and `b2`**, we need them later)

<details>
<summary>🔍 Click here for hints! </summary>

- To create use `git branch name_of_branch`
- To create and switch in one step, add the flag `-c` to `git switch`
- To rename use `git branch -m current_name_of_branch new_name_of_branch`
- To switch between branches use `git switch name_of_branch`
- To check the history of a branch use `git log --oneline`
- To delete branches use `git branch -d name_of_branch name_of_another_branch`
</details>

<details>
<summary>✅ Solution </summary>

```console
git branch pa
git branch pe
git switch -c pi
git branch -m pa po
git switch po
git log --oneline
git switch pe
git log --oneline
git switch main         # stand on main to delete the other branches
git branch -d pe pi po
git log --oneline
```

If your default branch is still called `master`, rename it with:

```console
git branch -m master main
```
</details>

#### 🚀 Optional challenge — safe delete vs force delete

1. Create a branch called `moon` and switch to it
2. Open `velocity.py` in nano
3. Modify line 2 to `gravity = 1.62`
4. Run the script. You should see the text `After 2.0 s ... 3.24 m/s`
5. Commit your changes with the message `Change to Moon gravity`
6. Switch back to main
7. Try to delete `moon` with `git branch -d moon`
8. Git will refuse. Read the error message carefully — why is it blocking you?
9. Follow the hint in the error message to force delete the branch

<details>
<summary>✅ Solution </summary>

```console
git switch -c moon
nano velocity.py            # line 2: gravity = 1.62
python velocity.py          # After 2.0 s ... 3.24 m/s
git add velocity.py
git commit -m "Change to Moon gravity"
git switch main
git branch -d moon          # error: the branch 'moon' is not fully merged
git branch -D moon          # force delete, as suggested by the error message
```
</details>

<details>
<summary>🔍 Explanation! </summary>

- `-d` is a safe delete — Git refuses if the branch has commits that have not been merged into the current branch. It is protecting you from losing work.
- `-D` is a force delete — Git deletes it regardless. The commits are not immediately gone but they are hard to recover.

>**As a rule of thumb:** if `-d` refuses, pause and ask yourself whether those commits are actually needed before forcing with `-D`
</details>

---

## Develop on different branches

Now let's make some changes on different branches. We start on `main`:

```console
git status                  # confirm you are on branch main
python velocity.py          # After 2.0 s ... 19.62 m/s
nano velocity.py
```

Add a new line to convert the velocity to km/h:

```python
velocity_kmh = velocity * 3.6
```

```console
git diff
git add velocity.py
git commit -m "Convert velocity to km/h"    # commit the change on main
git status
git switch b1               # IMPORTANT: check that Git confirms the switch
                            # Switched to branch 'b1'
git branch                  # if in doubt, check which branch you are on
git log --oneline
nano velocity.py            # make the same change on b1
```

```python
velocity_kmh = velocity * 3.6
```

```console
git diff
git add velocity.py
git commit -m "Convert velocity to km/h on b1"   # commit the change on b1
git status                                  # nothing to commit
cat velocity.py                             # see the content in b1
git switch main
cat velocity.py                             # same content of the file in main and b1
git log --oneline --all --graph             # NEW COMMAND: see all branches + graph
```

Notice the `HEAD` pointing to the `main` branch. The **commits are different** even though the changes are the same. A commit stores metadata (such as its parent and its timestamp) next to the content, so each one gets its own hash.

This command is long and we will type it many times. Let's make a shortcut (an *alias*). The option `-n 10` shows only the last 10 commits.

```console
git log --oneline --all --graph -n 10      # limit to the last 10 commits
git config --global alias.lg "log --oneline --all --graph -n 10"
git lg                      # same output, much shorter to type
```

From now on we use `git lg`.

### 2 💪 Commit on a secondary branch

Follow the steps listed below:

1. Move to branch `b2`
2. Open `velocity.py` using nano
3. Confirm that the file `velocity.py` looks like this:
```python
# Final velocity of a free falling object after a given time
gravity = 9.81
time = 2.0
velocity = gravity * time
print("After", time, "s a free falling object reaches", velocity, "m/s")
```

4. Add this line to the file
```python
velocity_kmh = 3.6 * velocity
```
5. Inspect the differences
6. Commit your changes. Specify the branch name in the commit message!
7. Inspect the working tree

<details>
<summary>🔍 Click here for hints! </summary>

- To switch between branches use `git switch name_of_branch`
- To inspect the differences use `git diff`
- To inspect the working tree use `git status`
</details>

<details>
<summary>✅ Solution </summary>

```console
git switch b2
nano velocity.py
```

Add the conversion formula (the same formula, but with the factors in a different order):

```python
velocity_kmh = 3.6 * velocity
```

```console
git diff
git add velocity.py
git commit -m "Convert velocity to km/h on b2"
git status
git lg
```
</details>

---

## Explore differences across branches

Let's keep adding to our history:

```console
git status              # confirm there are no local changes
git lg                  # see the last three commits on the 3 branches
git switch main
nano velocity.py        # on main: add a print line (with a mistake - wrong unit)
```

```python
print("or", velocity_kmh, "m/s")
```

```console
git diff
python velocity.py          # prints the number with the WRONG unit: or 70.632 m/s
git add velocity.py
git commit -m "Print velocity on main (wrong unit)"
git switch b1
nano velocity.py            # add a print statement with the correct unit
```

```python
print("or", velocity_kmh, "km/h")
```

```console
git diff                    # the new print line
python velocity.py          # prints the number with the CORRECT unit: or 70.632 km/h
git add velocity.py
git commit -m "Print velocity on b1"
git lg                      # so many little changes!
```

With so many little changes it is easy to get confused about what was done on which branch. Let's see how to investigate the differences:

```console
git switch main
git diff                # changes from the working tree to the latest commit
git diff HEAD~1 HEAD    # REMEMBER: changes between the commit before the latest and the latest commit
git diff main b1        # changes between main and b1
git diff main b1~1      # changes between main and the parent of the latest commit on branch b1
git diff main~1 b1~1    # changes between the parent of the latest commit on main and the parent of
                        # the latest commit on b1. No difference here: both files have the same content
```

### 3 💪 Explore differences across branches

Follow the steps listed below:

1. Move to branch `b2`
2. Inspect several previous versions in the history of `b2` using `git diff` with appropriate arguments
3. How far back in the history of branch `b2` can you go?
    - If you see `:` it means there is more content waiting to be shown.
    - Press `Enter` to continue scrolling.
    - When you reach the end, press `q` to exit
4. Inspect the differences between the latest commit of branch `b2` and branch `b1`
5. Inspect the differences between the `main` branch and the parent of the latest commit on branch `b2`

<details>
<summary>🔍 Click here for hints! </summary>

- To switch between branches use `git switch name_of_branch`
- To inspect different versions in the history of the current branch use `git diff HEAD~1`
- To inspect differences between branches use `git diff name_of_branch name_of_another_branch`
- Add `~1` or `~2` to the name of the branch to refer to earlier commits (e.g. parents)
</details>

<details>
<summary>✅ Solution </summary>

```console
git switch b2
git diff HEAD
git diff HEAD~1
git diff HEAD~2
git diff HEAD~3
git diff HEAD~50        # fails -> unknown revision, our history is not that long
git diff b2 b1
git diff main b2~1
```
</details>

#### 🚀 Optional challenge — detect a specific change

1. Use `git log --oneline --all` or the shortcut `git lg` to list the commits across all branches
2. Use `git diff <hash1> <hash2>` with pairs of commit hashes to narrow down which commit first introduced `print("or", velocity_kmh, "m/s")`
3. Confirm your answer with `git show <hash>` — this shows the full content of a single commit

<details>
<summary>✅ Solution </summary>

The approach is the same whatever change you are looking for:

```console
git lg                      # list the commits and copy the hashes
git diff <hash1> <hash2>    # compare two commits: does the change show up between them?
```

Pick a commit in the middle of the history. If the change is already there, it was introduced at or before that commit, so look at older commits. If it is not there yet, it was introduced later. Repeat until two neighbouring commits are left: the newer of the two introduced the change.

```console
git show <hash>             # confirm: shows the message and the diff of that single commit
```
</details>

---

## Merging branches and conflict resolution

We are done with developing on `b1` and want to bring its changes into `main`. For this we first *stand* on the branch that will **receive** the changes (with `switch`) and then apply the merge:

```console
git switch main                     # on branch main
git diff main b1                    # verify what will come in
git merge -m "Merge b1" velocity.py # wrong syntax - merge expects a branch, not a file
git merge -m "Merge b1" b1          # right syntax, but it fails because of a conflict
git status                          # see which files are in conflict
git diff velocity.py                # verify the differences
```

A conflict happens when both branches changed the same part of a file and Git cannot decide which version to keep. Git then writes **both** versions in the file and asks you to decide.

> **Reading the markers:**
>
> - `<<<<<<< HEAD` -> your current branch's version
> - `=======` -> dividing line
> - `>>>>>>>` -> the incoming branch's version

To resolve the merge conflict:

1. Edit the conflicting sections manually: keep the current branch's version (aka `ours`), keep the incoming branch's version (aka `theirs`), combine them, or write something entirely different.
2. Remove the conflict markers.

```console
nano velocity.py         # edit the file within the conflict markers
                         # keep the line with "km/h"
                         # tip: in nano, ^K (Ctrl+K) deletes a whole line
```

`velocity.py` should look like this:

```python
# Final velocity of a free falling object after a given time
gravity = 9.81
time = 2.0
velocity = gravity * time
print("After", time, "s a free falling object reaches", velocity, "m/s")
velocity_kmh = velocity * 3.6
print("or", velocity_kmh, "km/h")
```

In this example, the conflict has been resolved by keeping the changes from branch `b1` (the line with the wrong `m/s` label is gone).

```console
git status
git diff             # diff shows nothing! During a merge the file is in a special state, similar to staging
```

During a merge, conflicting files go into a different state while you resolve the conflict, until you make the merge commit. The easiest way to see the state of the file is to show its content with `cat`.

```console
python velocity.py          # now it runs
git add velocity.py         # mark the conflict as resolved
git status                  # verify that files are not in conflict

```
You should see something like this:
```
On branch main

...

All conflicts fixed but you are still merging.
  (use "git commit" to conclude merge)

Changes to be committed:
	modified:   velocity.py
```
Then you can conclude the merge
```
git commit -m "Merge changes from b1 into main"   # conclude the merge
git status                  # verify: nothing to commit, working tree clean
git lg                      # see the merge visually
```

> **ADVANCED** If you really want to see the differences during a merge use: `git diff :1:velocity.py :2:velocity.py`

### 4 💪 A first type of merge

Follow the steps listed below:

1. Inspect the differences of `velocity.py` between branches. What lines are there in `velocity.py` in `main` but not in `b2`?
2. Merge `b2` into `main`
3. Solve any conflicts. The equation is equivalent, but it's easier to keep the whole change from `main`
4. Commit the merge
5. Verify the outcome with a graphed `git log`
6. Run the script. You should see the text `After 2.0 s ... 19.62 m/s or 70.632 km/h`
7. With the merge complete and the script running, you can delete the branch `b2`


<details>
<summary>🔍 Click here for hints! </summary>

- To inspect differences between branches use `git diff name_of_branch name_of_another_branch`
- To merge branches, first stand on the branch that will *receive* the changes with `git switch target_branch` and then do the merge with `git merge incoming_branch`
- Use `nano file_in_conflict` to edit the file manually
- To delete a branch use `git branch -d name_of_branch`
</details>

<details>
<summary>✅ Solution </summary>

```console
git diff main b2                # show the differences in all files
```

The equation is written differently, and the print line is in `main` but not in `b2`:

```diff
-velocity_kmh = velocity * 3.6
-print("or", velocity_kmh, "km/h")
+velocity_kmh = 3.6 * velocity
```

```console
git switch main                 # stand on main
git merge b2                    # merge b2 into main
nano velocity.py                # fix the conflict
```

```text
<<<<<<< HEAD
velocity_kmh = velocity * 3.6
print("or", velocity_kmh, "km/h")
=======
velocity_kmh = 3.6 * velocity
>>>>>>> b2
```

The equation is equivalent, but it's easier to keep the whole change from `main`. Delete the marker lines and the `b2` version.

```console
git add velocity.py
git commit -m "Merge b2 into main"
git lg                          # verify: b2 is merged into main
python velocity.py              # it still runs! After 2.0 s  ... or 70.632 km/h
git branch -d b2                # the history stays, only the 'label' of the branch is deleted
git lg
```
</details>

#### 🚀 Optional challenge — read the graph

After the merge is done, look at the graph with `git log --oneline --all --graph`.
Now try to answer these questions just by reading the graph — without using `cat` or `diff`:

- Which commit introduced the conflict?
- Which branch was ahead before the merge?

Then verify your answers by inspecting the commits directly with
`git diff <hash1> <hash2>`.

<details>
<summary>✅ Solution </summary>

Your hashes will differ, but the top of your history should look similar to this:

```text
*   0d2693a (HEAD -> main) Merge b2 into main
|\  
| * 2ced3e1 Convert velocity to km/h on b2
* |   90ddd67 Merge changes from b1 into main
|\ \  
| * | a9e5c1c (b1) Print velocity on b1
| * | 4e1fb37 Convert velocity to km/h on b1
| |/  
* | 2fdac7d Print velocity on main (wrong unit)
* | f6d12d7 Convert velocity to km/h
|/
* db71beb (origin/main) Ignore log and data files
```

- **The commit that introduced the conflict** is the one on `b2` (`Convert velocity to km/h on b2`). It changed the same line as `main` did (the `velocity_kmh` formula) but in a different way.
- **The branch that was ahead** was `main`: it had several commits that `b2` did not have. `b2` also had one commit of its own that `main` lacked, which is why the two branches had diverged and a real merge commit was needed.

Verify by comparing the commit on `b2` with the one before the merge on `main`, using `git diff <hash1> <hash2>`.
</details>

### 5 💪 Undo a bad merge

Merges don't always go as planned. In this exercise you will practice how to cancel a merge while it is in progress.

1. Make sure you are on the `main` branch
2. Create a new branch called `bad-merge` and step into it
3. Open `velocity.py` with nano
4. Add the line (yes we are using the wrong units on purpose)
```python
print("under a gravity of", gravity, "km/s2")
```
> ⚠️ **Watch out:** Make sure there are no double quotes `"` between the variable (gravity) and the commas `,`
5. Run the script. You should see the new line `under a gravity of 9.81 km/s2`
6. Commit your changes with the message `Print gravity wrong units`
7. Switch back to `main`
8. Open `velocity.py` with nano
9. Add the line
```python
print("under a gravity of", gravity, "m/s2")
```
10. Run the script. You should see the new line `under a gravity of 9.81 m/s2`
11. Commit your changes with the message `Print gravity correct units`
12. Merge `bad-merge` branch into `main`
13. Use `cat` to see the content of `velocity.py`
14. Check the status of git. You should see something like:
```
You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Unmerged paths:
  (use "git add <file>..." to mark resolution)
	both modified:   velocity.py
```
15. You notice the changes from `bad-merge` do not make sense. So you decide to take a step back.
16. Use the command `git merge --abort` to cancel the merge process
17. Check the status of git
18. Use `cat` to see the content of `velocity.py`
19. Check the history of git and confirm there was no merge commit created
20. Force delete the `bad-merge` branch using `git branch -D bad-merge`

<details>
<summary>🔍 Click here for hints! </summary>

- To create use `git branch name_of_branch`
- To switch between branches use `git switch name_of_branch`
- To merge branches, first stand on the branch that will *receive* the changes with `git switch target_branch` and then do the merge with `git merge incoming_branch`
- To check the status of git use `git status`
- To check the history of a branch use `git log --oneline --all --graph` or the alias `git lg`
</details>

<details>
<summary>✅ Solution </summary>

```console
git switch main
git branch bad-merge
git switch bad-merge
```

In `velocity.py` add (yes - wrong units):

```python
print("under a gravity of", gravity, "km/s2")
```

```console
git add velocity.py
git commit -m "Print gravity - wrong units"
git switch main
```

In `velocity.py` add:

```python
print("under a gravity of", gravity, "m/s2")
```

```console
git add velocity.py
git commit -m "Print gravity - correct units"
git merge bad-merge         # conflict!
cat velocity.py             # conflict markers are visible
git status                  # velocity.py listed as "both modified"
git merge --abort
git status                  # clean - back to where you were before the merge
cat velocity.py             # conflict markers are gone, the file is as it was on main
git lg                      # no merge commit was created
git branch -D bad-merge     # force-delete (it was never cleanly merged)
git lg                      # back to a clean main
```

`git merge --abort` is only available **while a merge is in progress**.

The top of your history should look like this (hashes will differ, and remote decorations depend on what you have pushed):

```text
* d6565ee (HEAD -> main) Print gravity - correct units
*   41bccfb Merge b2 into main
|\
| * f6a3c41 Convert velocity to km/h on b2
* |   834ba50 Merge changes from b1 into main
|\ \
| * | 34c33d1 (b1) Print velocity on b1
| * | 9de488c Convert velocity to km/h on b1
* | | 1d1f992 Print velocity on main (wrong unit)
* | | 8dd6d57 Convert velocity to km/h
|/ /
* 9c793c1 (origin/main) Ignore log and data files
* 9bfc0aa Show result in human readable format
```
</details>

---

## 💻 PRACTICAL — Understanding merge conflicts

Open and follow 👉 [`PRACTICAL_merge_conflicts.md`](PRACTICAL_merge_conflicts.md)

Take your time with it. Once you are done, think about which concepts still feel a bit confusing. Those are the best parts to revisit.

---

## Remote operations revisited

So far we have mostly worked locally. Let's look again at how your local repository talks to a remote one (such as GitHub). There are three key operations:

- **Fetching**: downloading new data (commits, branches, or tags) from a remote repository into your local repository, **without modifying your working files**.
- **Pushing**: uploading your local commits to the remote repository.
- **Pulling**: `git pull` is `git fetch` + `git merge` in one step.

Things get interesting when branches **diverge**: both your local `main` and the remote `main` have moved forward independently (for example because a colleague pushed while you were committing locally). Git cannot simply move one pointer to the other, so it has to try to reconcile the two lines of history.

The two most common ways to do it are:

- `merge`: combine both histories and create a merge commit.
- `rebase`: replay your commits on top of the other history, which gives a straight line.

We will try both in the following sections.

---

## Remote operations: hands-on

We made some local changes before that are not pushed yet. Let's push them so that our remote repository is up to date:

```console
git push origin main
```

Confirm in GitHub that you can see the changes. Notice that only the `main` branch was pushed. You can push other branches by specifying the branch name, or by using the flag `--all`:

```console
git push origin b1
git push origin --all
```

Check in GitHub that you can see the branches.

Similarly, you can pull from a specific branch:

```console
git pull origin b1
```

If you want to sync **all** the branches from the remote to your local repository, use `fetch`. Remember that `fetch` downloads the data but does not modify your files. It does not attempt to merge anything.

```console
git fetch --all
```

---

## Solve a conflict when pushing

First, let's create a situation where the remote has something we don't have. Make a small edit directly on GitHub (via the web editor):

1. Open `velocity.py` on GitHub
2. Modify the last line to mention `Earth`, like this: `print("under Earth gravity of", gravity, "m/s2")`
3. Commit with the message `Mention Earth in print - GitHub`

Now, back in the terminal, make a **different** local change **without pulling**:

```console
nano velocity.py
```

```python
gravity = 1.62
...
print("under Moon gravity of", gravity, "m/s2")
```

```console
git add velocity.py
git commit -m "Use Moon gravity in velocity.py"
git push origin main        # fails! rejected - the remote contains work you do not have
```

Let's ask Git to use `merge` by default when pulling:

```console
git config pull.rebase false      # merge
```

Now resolve it:

```console
git pull origin main        # fetch + attempt to merge -> conflict in velocity.py
git status                  # velocity.py listed as "both modified"
```

Our current task is to unify the gravity values across files, so we want to keep the Moon gravity and the Moon print statement:

```text
print("or", velocity_kmh, "km/h")
<<<<<<< HEAD
print("under Moon gravity of", gravity, "m/s2")
=======
print("under Earth gravity of", gravity, "m/s2")
>>>>>>> 55236b36a361c706133116bd4ef1b61164f01c8d
```

Notice that the incoming change is labelled with a hash. This is the commit that comes from the remote repository.

```console
nano velocity.py            # keep the print mentioning Moon
python velocity.py
```

```text
After 2.0 s a free falling object reaches 3.24 m/s
or 11.664000000000001 km/h
under Moon gravity of 1.62 m/s2
```

```console
git add velocity.py
git commit -m "Merge remote and local changes to velocity.py"
git push origin main        # now it succeeds
```

Visit GitHub and confirm the resolved file is there.

> **Key message:** the conflict resolution steps are identical whether the divergence comes from a colleague or from your own edit on GitHub. **Pull before you push.**

---

## Rebase instead of merge

We can use rebase when the changes touch different files or clearly separate parts of a file. This way the rebase is a clean, non-conflicting replay of history.

Let's make the output more readable. We will round the value stored in the variable `velocity_kmh` to only 2 decimals. We used this operation in the `PRACTICAL_collaboration.md` in the last session.

### 6 💪 Rebase instead of merge

We can use rebase when the changes touch different files or clearly separate parts of a file. This way the rebase is a clean, non-conflicting replay of history.

Let's make the output more readable. We will round the value stored in the variable `velocity_kmh` to have only 2 decimals. We used this operation in the `PRACTICAL_collaboration.md` in the last session.

1. Pull the latest `main` from remote
2. Create a new branch called `round` from `main` and switch to it
3. Open `velocity.py` and change `velocity_kmh = round(velocity * 3.6, 2)`
4. Run the script. You should see
```python
After 2.0 s a free falling object reaches 3.24 m/s
or 11.66 km/h
under Moon gravity of 1.62 m/s2
```
5. Stage and commit it with the message `Round velocity_kmh to have 2 decimals`

> ⚠️ **Don't skip the steps below:** Steps 7-10 are similar to steps 3-5. So they can be easily overlooked.


6. Switch back to `main`
7. You decide to ensure the variable `velocity` also has two decimals
8. Open `velocity.py` and change `velocity = round(gravity * time, 2)`
9. Run `velocity.py`. You should see
```python
After 2.0 s a free falling object reaches 3.24 m/s
or 11.664000000000001 km/h
under Moon gravity of 1.62 m/s2
```
10. Stage and commit it with the message `Round velocity to have 2 decimals`
11. Inspect the result with `git lg` (or the longer version `git log --oneline --all --graph`).
12. Notice that the two branches (`main` and `round`) have now diverged
13. Switch back to `round` and run `git rebase main`. You should see:
```
Successfully rebased and updated refs/heads/round.
```
14. Inspect the result with `git lg` (or the longer version `git log --oneline --all --graph`)

    Compare what you see with the graph from the previous merges:
    - Where does `round` sit relative to `main`?
    - What happened to the original commit on `round`?

15. Switch to `main` and merge `round` with `git merge round`
16. Check the graph again — notice that instead of a merge, Git just slides the `main` pointer up to match, like `fast-forwarding` a video to where you already know it ends.

> ⚠️ Rebase rewrites commit history. It is safe on a local branch that you
> have not shared with anyone. Avoid rebasing branches that have already been pushed.

<details>
<summary>🔍 Click here for hints! </summary>

- To pull from the remote use `git pull origin main`
- To create a branch and switch to it in one step use `git switch -c name_of_branch`
- To stage and commit use `git add velocity.py` and `git commit -m "message"`
- To rebase, first stand on the branch that you want to move, then run `git rebase branch_to_rebase_onto`
- To check the history use `git lg`
</details>

<details>
<summary>✅ Solution </summary>

```console
git pull origin main
git switch -c round
nano velocity.py        # modify: velocity_kmh = round(velocity * 3.6, 2)
git diff
git add velocity.py
git commit -m "Round velocity_kmh to have 2 decimals"
git switch main
nano velocity.py        # modify: velocity = round(gravity * time, 2)
git diff
git add velocity.py
git commit -m "Round velocity to have 2 decimals"
git switch round
git rebase main         # Successfully rebased and updated refs/heads/round
git lg                  # round now sits in front of main: a straight line
```

> Don't clear your screen here, so that you can see the effect of the rebase: the original commit on `round` has been replayed on top of `main` (it now has a new hash).

```console
git switch main
git merge round         # Fast-forward
git lg                  # the main label moves forward
```

Notice that instead of a merge, Git just slides the `main` pointer up to match, like *fast-forwarding* a video to where you already know it ends.

```console
python velocity.py      # both changes are in the script
```

```text
After 2.0 s a free falling object reaches 3.24 m/s
or 11.66 km/h
under Moon gravity of 1.62 m/s2
```
</details>

---

## 💻 PRACTICAL — Conflicts with remote repositories

Open and follow 👉 [`PRACTICAL_remote_conflicts.md`](PRACTICAL_remote_conflicts_DIY.md)

Take your time with it. Once you are done, think about which concepts still feel a bit confusing. Those are the best parts to revisit.

---

## Optional: Interactive Git

🚀 Go to https://learngitbranching.js.org/ and play with your favorite episode.

---

## Wrap up

Well done! In this tutorial you have learned how to:

- create, rename, switch between and delete **branches**
- commit on different branches and **compare** them with `git diff` and `git lg`
- **merge** branches, resolve **conflicts**, and cancel a merge in progress with `git merge --abort`
- use `fetch`, `pull` and `push` to sync **remote** branches, and solve a conflict when pushing
- use **rebase** to get a linear history, and know when *not* to use it
- do the most common Git operations from **VS Code**

Remember the golden rules: check which branch you are on before you commit, **pull before you push**, and never rebase commits that you have already shared.
