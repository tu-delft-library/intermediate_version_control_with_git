# Exercises


## 1 💪 Get familiar with branches

Follow the steps listed below:

- [ ] Create two branches with any name you like
- [ ] Create a new branch and switch in one step
- [ ] Rename them and switch between them
- [ ] Check the status message and the history in each branch you are in

When you are finished:
- [ ] If you have a branch `master`, rename it to `main`
- [ ] Return to the branch `main`
- [ ] Delete all the branches you created in this exercise (**keep `b1` and `b2`**, we need them later)

<details>
<summary>🔍 Click here for hints! </summary>

- [ ] To create use `git branch name_of_branch`
- [ ] To create and switch in one step, add the flag `-c` to `git switch`
- [ ] To rename use `git branch -m current_name_of_branch new_name_of_branch`
- [ ] To switch between branches use `git switch name_of_branch`
- [ ] To check the history of a branch use `git log --oneline`
- [ ] To delete branches use `git branch -d name_of_branch name_of_another_branch`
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

- [ ] Create a branch called `moon` and switch to it
- [ ] Open `velocity.py` in nano
- [ ] Modify line 2 to `gravity = 1.62`
- [ ] Run the script. You should see the text `After 2.0 s ... 3.24 m/s`
- [ ] Commit your changes with the message `Change to Moon gravity`
- [ ] Switch back to main
- [ ] Try to delete `moon` with `git branch -d moon`
- [ ] Git will refuse. Read the error message carefully — why is it blocking you?
- [ ] Follow the hint in the error message to force delete the branch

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


## 2 💪 Commit on a secondary branch

Follow the steps listed below:

- [ ] Move to branch `b2`
- [ ] Open `velocity.py` using nano
- [ ] Confirm that the file `velocity.py` looks like this:
```python
# Final velocity of a free falling object after a given time
gravity = 9.81
time = 2.0
velocity = gravity * time
print("After", time, "s a free falling object reaches", velocity, "m/s")
```

- [ ] Add this line to the file
```python
velocity_kmh = 3.6 * velocity
```
- [ ] Inspect the differences
- [ ] Commit your changes. Specify the branch name in the commit message!
- [ ] Inspect the working tree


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


## 3 💪 Explore differences across branches

Follow the steps listed below:

- [ ] Move to branch `b2`
- [ ] Inspect several previous versions in the history of `b2` using `git diff` with appropriate arguments
- [ ] How far back in the history of branch `b2` can you go?
    - [ ] If you see `:` it means there is more content waiting to be shown.
    - [ ] Press `Enter` to continue scrolling.
    - [ ] When you reach the end, press `q` to exit
- [ ] Inspect the differences between the latest commit of branch `b2` and branch `b1`
- [ ] Inspect the differences between the `main` branch and the parent of the latest commit on branch `b2`

<details>
<summary>🔍 Click here for hints! </summary>


- [ ] To switch between branches use `git switch name_of_branch`
- [ ] To inspect different versions in the history of the current branch use `git diff HEAD~1`
- [ ] To inspect differences between branches use `git diff name_of_branch name_of_another_branch`
- [ ] Add `~1` or `~2` to the name of the branch to refer to earlier commits (e.g. parents)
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

- [ ] Use `git log --oneline --all` or the shortcut `git lg` to list the commits across all branches
- [ ] Use `git diff <hash1> <hash2>` with pairs of commit hashes to narrow down which commit first introduced `print("or", velocity_kmh, "km/h")`
- [ ] Confirm your answer with `git show <hash>` — this shows the full content of a single commit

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


## 4 💪 A first type of merge

Follow the steps listed below:

- [ ] Inspect the differences of `velocity.py` between branches. What lines are there in `velocity.py` in `main` but not in `b2`?
- [ ] Merge `b2` into `main`
- [ ] Solve any conflicts. The equation is equivalent, but it's easier to keep the whole change from `main`
- [ ] Commit the merge
- [ ] Verify the outcome with a graphed `git log`
- [ ] Run the script. You should see the text `After 2.0 s ... 19.62 m/s or 70.632 km/h`
- [ ] With the merge complete and the script running, you can delete the branch `b2`

<details>
<summary>🔍 Click here for hints! </summary>

- To inspect differences between branches `git diff name_of_branch name_of_another_branch`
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
git diff
git add velocity.py
git commit -m "Merge b2 into main"
git lg                          # verify
python velocity.py              # it still runs!
git branch -d b2                # the history stays, only the 'label' of the branch is deleted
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
```

- **The commit that introduced the conflict** is the one on `b2` (`Convert velocity to km/h on b2`). It changed the same line as `main` did (the `velocity_kmh` formula) but in a different way.
- **The branch that was ahead** was `main`: it had several commits that `b2` did not have. `b2` also had one commit of its own that `main` lacked, which is why the two branches had diverged and a real merge commit was needed.

Verify by comparing the commit on `b2` with the one before the merge on `main`, using `git diff <hash1> <hash2>`.
</details>


## 5 💪 Undo a bad merge

Merges don't always go as planned. In this exercise you will practice how to cancel a merge while it is in progress.

- [ ] Make sure you are on the `main` branch
- [ ] Create a new branch called `bad-merge` and step into it
- [ ] Open `velocity.py` with nano
- [ ] Add the line (yes we are using the wrong units on purpose)
```python
print("under a gravity of", gravity, "km/s2")
```
> ⚠️ **Watch out:** Make sure there are no double quotes `"` between the variable (gravity) and the commas `,`
- [ ] Run the script. You should see the new line `under a gravity of 9.81 km/s2`
- [ ] Commit your changes with the message `Print gravity - wrong units`
- [ ] Switch back to `main`
- [ ] Open `velocity.py` with nano
- [ ] Add the line
```python
print("under a gravity of", gravity, "m/s2")
```
- [ ] Run the script. You should see the new line `under a gravity of 9.81 m/s2`
- [ ] Commit your changes with the message `Print gravity - correct units`
- [ ] Merge `bad-merge` branch into `main`
- [ ] Use `cat` to see the content of `velocity.py`
- [ ] Check the status of git. You should see something like:
```
You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Unmerged paths:
  (use "git add <file>..." to mark resolution)
	both modified:   velocity.py
```
- [ ] You notice the changes from `bad-merge` do not make sense. So you decide to take a step back.
- [ ] Use the command `git merge --abort` to cancel the merge process
- [ ] Check the status of git
- [ ] Use `cat` to see the content of `velocity.py`
- [ ] Check the history of git and confirm there was no merge commit created
- [ ] Force delete the `bad-merge` branch using `git branch -D bad-merge`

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


## 6 💪 Rebase instead of merge
We can use rebase when the changes touch different files or clearly separate parts of a file. This way the rebase is a clean, non-conflicting replay of history.

Let's make the output more readable. We will round the value stored in the variable `velocity_kmh` to have only 2 decimals. We used this operation in the `PRACTICAL_collaboration.md` in the last session.

- [ ] Pull the latest `main` from remote
- [ ] Create a new branch called `round` from `main` and switch to it
- [ ] Open `velocity.py` and change `velocity_kmh = round(velocity * 3.6, 2)`
- [ ] Run the script. You should see
```
After 2.0 s a free falling object reaches 3.24 m/s
or 11.66 km/h
under Moon gravity of 1.62 m/s2
```
- [ ] Stage and commit it with the message `Round velocity_kmh to have 2 decimals`
- [ ] Switch back to `main`
- [ ] You decide to ensure the variable `velocity` also has two decimals
- [ ] Open `velocity.py` and change `velocity = round(gravity * time, 2)`
- [ ] Run `velocity.py`. You should see
```python
After 2.0 s a free falling object reaches 3.24 m/s
or 11.664000000000001 km/h
under Moon gravity of 1.62 m/s2
```
- [ ] Stage and commit it with the message `Round velocity to have 2 decimals`
- [ ] Inspect the result with `git lg` (or the longer version `git log --oneline --all --graph`).
- [ ] Notice that the two branches (`main` and `round`) have now diverged
- [ ] Switch back to `round` and run `git rebase main`. You should see:
```
Successfully rebased and updated refs/heads/round.
```
- [ ] Inspect the result with `git lg` (or the longer version `git log --oneline --all --graph`)

    Compare what you see with the graph from the previous merges:
    - Where does `round` sit relative to `main`?
    - What happened to the original commit on `round`?

- [ ] Switch to `main` and merge `round` with `git merge round`
- [ ] Check the graph again — notice that instead of a merge, Git just slides the `main` pointer up to match, like `fast-forwarding` a video to where you already know it ends.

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

Notice that instead of a merge, Git just slides the `main` pointer up to match, like `fast-forwarding` a video to where you already know it ends.

```console
python velocity.py      # both changes are in the script
```

```text
After 2.0 s a free falling object reaches 3.24 m/s
or 11.66 km/h
under Moon gravity of 1.62 m/s2
```
</details>


## 7 🚀 Optional: Interactive Git 

- Go to this link https://learngitbranching.js.org/
- Play with your favorite episode
