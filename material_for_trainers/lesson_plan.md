> Adapted from *Version Control and Collaborative Development for Research Software —GitCoDev*, TUDelft, licensed [CC-BY 4.0](https://4turesearchdata-carpentries.github.io/GitCoDev/licensing.html).

## 9:00 - 🚀 Prepare for take off - 20'

### Room setup

- Make sure to plug your computer to electricity. Otherwise the display will feed electricity to the laptop and potentially turn itself off.
- Test the microphone
- Write the edu.nl link pointing to `material_for_participants/links.md` document on the whiteboard
  - Use dark marker on the board (not red)
- Place the list of the participants on a table at the entrance so that they can check their name (roll call)
- [Optional] bring jugs with water and snacks (if you brought any)

### Laptop setup

#### start autopush

Make sure to set up the bash history forwarding before workshop day as explained in `materials_for_trainers/pre_workshop_checklist.md`

Open another Terminal window. Let's call this the `hidden terminal` i.e. NOT to be shown during the workshop.

On the `hidden terminal` forward only the last line of the history to `command.log`

```console
tail -n 0 -f ~/.bash_history | tee -a <local-repo-directory>/material_for_participants/command.log
```

Open another tab in the `hidden terminal`, `cd` to `<local-repo-directory>` and run autopush every 2-5 seconds

```console
gitautopush --sleep 10 .
```

#### Open vevox
- Open vevox in different browser tab [TuDelft Vevox](https://tudelft.vevox.com/#/meetings)
- Open `Branching and merging with Git`
- Present and keep it open for later

#### Open slides

Slides work better if you open them in your device: [slides](https://tud365.sharepoint.com/:p:/r/sites/ResearchDataServices/Gedeelde%20documenten/Training/Research_Software_Training/lesson_plans/resources/Intermediate%20version%20control%20with%20Git.pptx?d=w33d15b9f24e94794aaa7624d5b908dd3&csf=1&web=1&e=rgIzM0)

## 9:20 - Buffer - 10'

## 9:30 - Participants land - 5' - CATA

☕ Remind them about coffee at the entrance of library

## 9:35 - Housekeeping - 5' - CATA

- ✅ Roll call + 🤝 Code of Conduct
- 🙋 Getting help (🆘 red ✅ green stickers)

## 9:40 - Icebreaker - 5' - CATA

🎥 Icebreaker instructions on slides

> *START AUTOPUSH*

## 9:45 - Check your starting point - 10' - CATA

> Because we are doing trainer split, both trainers work on the same remote repository. Before the workshop: 
> - ensure your `free_fall` repository is at the same state after `Git fundamentals` day one` + home assignment. Check [the solution from the home assignment](https://github.com/tu-delft-library/introduction_to_version_control_with_git/blob/main/material_for_participants/PRACTICAL_putting_it_all_together.md#%EF%B8%8Fsolution-to-start-this-practical%EF%B8%8F)
> - The owner of the repo should add the other trainer as collaborator.

Today we continue in the repository we started last time. Everyone moves into it and checks the state:

```console
cd ~/Desktop/free_fall
git status                  # clean working tree
git remote -v               # origin points to my own GitHub repository
          
ls          # LICENSE	README.md	
            # distance.py	time.py	velocity.py 
            # if you didn't pull fresh - untracked files data debug.log
cat velocity.py
```

`velocity.py` should look like this:

```python
# Final velocity of a free falling object after given time
gravity = 9.81
time = 2.0
velocity = gravity * time
print("After", time, "s a free falling object reaches", velocity, "m/s")
```
```console
git log --oneline 
```
Ask if everyone has a similar history (the exact number of commits will differ):

- the commits from day one
- 3 commits for creating and editing `velocity.py`
- 1 `.gitignore` commit on top

And that `git status` says the branch is up to date with `origin/main`.

Ask participants who did not finish the home assignment, or whose repo got messy, to rebuild the starting point. Follow the solution [from the home assignment](https://github.com/tu-delft-library/introduction_to_version_control_with_git/blob/main/material_for_participants/PRACTICAL_putting_it_all_together.md#%EF%B8%8Fsolution-to-start-this-practical%EF%B8%8F)

> 🆘 red ✅ green stickers


## 9:55 - Introduction to branches - 10' - CATA

🎥 Use [slides](https://tud365.sharepoint.com/:p:/r/sites/ResearchDataServices/Gedeelde%20documenten/Training/Research_Software_Training/lesson_plans/resources/Intermediate%20version%20control%20with%20Git.pptx?d=w33d15b9f24e94794aaa7624d5b908dd3&csf=1&web=1&e=rgIzM0)

## 10:05 - New commands for branching - 10' - CATA
As we add branches the output of `git log` becomes more crowded. So let's change one thing in settings to make it easier to read

```
git config --global log.excludeDecoration 'refs/remotes/origin/HEAD'
```
This hides the position of the `head` in the remote. This is rarely useful so there is no harm in hiding it. We still keep the `origin/main` tag which tells us where in the history there remote is.

```console
git branch              # check branches (explain the * pointing to main)
git branch b1           # add argument to create new branch
git branch              # verify branch was created (output: b1, *main)
```

`b1` is a name. It can be any name. Recommendations: use lowercase and underscores/dashes

```console
git status              # on branch main / nothing to commit
python velocity.py      # After 2.0 s ... 19.62 m/s
git log --oneline       # explain (HEAD -> main, origin/main, b1)
git branch -m b1 b2     # rename branch (-m for move)
git log --oneline       # branch b1 was renamed to b2 (HEAD -> main, origin/main, b2)
git branch -d b2        # delete branch
git log --oneline       # verify main is the only branch (local and remote)
git branch -d main      # fails - can't delete current branch
git branch b1           # create again branch b1
git log --oneline       # verify
git switch              # fails - no branch name
git switch b1           # stand on branch b1
git log --oneline       # verify
git branch b1           # branch already exists
git switch -c b2        # create and switch to b2
git log --oneline       # notice HEAD -> b2
git switch main         # switch to main
git log --oneline       # notice HEAD -> main
```

Output should look similar to (`origin/main` decoration may appear in a different order):

```text
hash (HEAD -> main, origin/main, b2, b1) Ignore log and data files
```

## 10:15 - 1 💪 Get familiar with branches - 10' - CATA

See `exercises.md`. There is an optional challenge.

Solution:

```console
git branch pa
git branch pe
git switch -c pi
git branch -m pa po
git switch po
git log --oneline
git switch pe
git log --oneline
git switch main         # stand on main to delete other branches
git branch -d pe pi po
git log --oneline
```

## 10:25 - Develop on different branches - 10' - CATA

```console
git status                  # confirm branch b1
python velocity.py          # After 2.0 s ... 19.62 m/s
nano velocity.py            
```
Add a new line to convert velocity to km/h
```python
velocity_kmh = velocity * 3.6
``` 
```console
git diff
git add velocity.py
git commit -m "Convert velocity to km/h"    # commit changes on main
git status
git switch b1            # IMPORTANT: note if git confirms the switch
                         # Switched to branch 'b1'
git branch               # if in doubt, check in which branch you are                        
git log --oneline
nano velocity.py          # same change on b1
```
```python
velocity_kmh = velocity * 3.6
```
```console
git diff
git add velocity.py
git commit -m "Convert velocity to km/h on b1"   # commit changes on b1
git status                                  # nothing to commit
cat velocity.py                             # see content in b1
git switch main
cat velocity.py                             # see same contents of file in main and b1
git log --oneline --all --graph             # NEW COMMAND: see all branches + graph
```

Notice the HEAD pointing to the main branch. The **commits are different** even if the changes are similar. The commits have the metadata about branch + hash.

This command is long and we will type it many times. Let's make a shortcut (an *alias*). `-n 10` shows only that last 10 commits.

```console
git log --oneline --all --graph -n 10      # limit to last 10 commits
git config --global alias.lg "log --oneline --all --graph -n 10"
git lg                      # same output, much shorter to type
```

From now on we use `git lg`

## 10:35 - 2 💪 Commit in a secondary branch - 5' - CATA

See `exercises.md`.

Solution:

```console
git switch b2
nano velocity.py            
```
Add conversion formula (same formula but different order)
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

## 10:40 - Break - 15'

> **Trainer change** push and pull git@github.com:catactg/free\_fall.git

## 10:55 - Explore differences across branches - 10' - LEILA

> *START AUTOPUSH*

Let's keep adding to our history:

```console
git status              # confirm no local changes
git lg                  # see three last commits on 3 branches          
git switch main
nano velocity.py         # on main: add a print line (with mistake - wrong unit)
```
```python
print("or", velocity_kmh, "m/s")
```
```console
git diff
python velocity.py          # prints number with WRONG units: or 70.632 m/s 
git add velocity.py
git commit -m "Print velocity on main (wrong unit)"
git switch b1
nano velocity               # add print statement with correct units 
```
```python
print("or", velocity_kmh, "km/h")
```
```console
git diff                    # the new print line
python velocity             # prints number with CORRECT units: or 70.632 km/h 
git add velocity.py
git commit -m "Print velocity on b1"
git lg                      # so many little changes
```

Maybe we are confused about what was done on which branch. Let's see how to investigate the changes.

```console
git switch main
git diff                # changes from working tree to latest commit
git diff HEAD~1 HEAD    # REMEMBER: changes between latest and one before latest commit
git diff main b1        # changes between main and b1, in the last commit , on files
git diff main b1~1      # changes between main and parent of the latest commit on branch b1
git diff main~1 b1~1    # changes between parent of latest commit on main and parent of latest commit on b1
                        # No difference on this one. Both files have the same content
```

## 11:05 - 3 💪 Explore differences across branches - 10' - LEILA

See `exercises.md`. There is an optional challenge.

Exercise:
Follow the steps listed below:

- Move to branch `b2`
- Inspect several previous versions in the history of `b2` using `git diff` with appropriate arguments
- How far back in the history of branch `b2` can you go?
`git rev-list --count HEAD` # will give the max number of commits in that branch that are reachable from the HEAD
    - If you see `:` it means there is more content waiting to be shown. 
    - Click `Enter` to continue scrolling. 
    - When you reach the end, press `q` to exit
- Inspect the differences between the latest commit of branch `b2` and branch `b1`
- Inspect the differences between the `main` branch and the parent of the latest commit on branch `b2`

Solution:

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

## 11:15 - Merging branches and conflict resolution - 15' - LEILA

We are done with developing on `b1` and want to merge to `main`. For this we first *stand* on main branch (with `switch`) and then apply the merge.

```console
git switch main                     # on branch main
git diff main b1                    # verify
git merge -m "Merge b1" velocity.py # wrong syntax - merge expects branch not file
git merge -m "Merge b1" b1          # right syntax: fails because of conflict
git status                          # see which files are in conflict
git diff velocity.py                # verify differences
```
> **Reading the markers:**
>
> - `<<<<<<< HEAD` -> your current branch's version
> - `=======` -> dividing line
> - `>>>>>>>` -> the incoming branch's version

To resolve the merge conflict:

1. edit manually the conflicting sections: keep current branch (aka `ours`), incoming branch (aka `theirs`), combine or make entirely different changes.
2. remove the conflict markers


```console
nano velocity.py         # edit the file within the conflict markers
                         # keep line with "km/h"
                         # demo ^k to delete whole line
```

`velocity.py` should look like this:

```python
# Final velocity of a free falling object after given time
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
git diff             # diff shows nothing! merge state - similar to staging
```

During a merge, conflicting files go to a different state while the conflict is resolved and a commit is done. The easiest way to see the state of the file is to show the content using `cat`.

```console
python velocity.py          # now it runs
git add velocity.py         # mark resolution
git status                  # verify
git commit -m "Merge changes from b1 into main" # conclude merge 
git status                  # verify
git lg                      # see merge visually
```

> **ADVANCED** If you really want to see the differences during a merge use: `git diff :1:velocity.py :2:velocity.py`

## 11:30 - 4 💪 A first type for merge and 5 💪 Undo a Bad Merge - 15' - LEILA

See `exercises.md`. There is an optional challenge under exercise 4.

Exercise 4:

Follow the steps listed below:

- Inspect the differences of `velocity.py` between branches. What lines are there in `velocity.py` in `main` but not in `b2`? 
- Merge `b2` into `main`
- Solve any conflicts. The equation is equivalent, but it's easier to keep the whole change from `main`
- Commit the merge
- Verify the outcome with a graphed `git log`
- Run the script. You should see the text `After 2.0 s ... 19.62 m/s or 70.632 km/h`
- With the merge complete and the script running, you can delete the branch `b2`

Solution 4:

```console
git diff main b2                # show differences all files
```
The equation is different and the print line is `main` but not on `b2`

```diff
-velocity_kmh = velocity * 3.6
-print("or", velocity_kmh, "km/h")
+velocity_kmh = 3.6 * velocity
```

```console
git switch main                 # stand on main
git merge b2                    # merge b2 into main
nano velocity.py                # fix conflicts

<<<<<<< HEAD
velocity_kmh = velocity * 3.6
print("or", velocity_kmh, "km/h")
=======
velocity_kmh = 3.6 * velocity
>>>>>>> b2
```

The equation is equivalent, but it's easier to keep the whole change from `main`. Delete the marker lines.
```console
git diff
git add velocity.py
git commit -m "Merge b2 into main"
git lg                          # verify
python velocity                 # it still runs!
git branch -d b2                # the history stays but 'tags' of the branch is deleted
```
Exercise 5:

Merges don't always go as planned. In this exercise you will practice how to cancel a merge while it is in progress.

- Make sure you are on the `main` branch
- Create a new branch called `bad-merge` and step into it
- Open `velocity.py` with nano
- Add the line
```python
print("under a gravity of", gravity, "km/s2")
```
- Run the script. You should see the new line `under a gravity of 9.81 km/s2`
- Commit your changes with the message `Print gravity - wrong units`
- Switch back to `main`
- Open `velocity.py` with nano
- Add the line
```python
print("under a gravity of", gravity, "m/s2")
```
- Run the script. You should see the new line `under a gravity of 9.81 m/s2`
- Commit your changes with the message `Print gravity - correct units`
- Merge `bad-merge` branch into `main`
- Use `cat` to see the content of `velocity.py`
- Check the status of git. You should see something like:
```
You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Unmerged paths:
  (use "git add <file>..." to mark resolution)
	both modified:   velocity.py
```
- You notice the changes from `bad-merge` do not make sense. So you decide to take a step back.
- Use the command `git merge --abort` to cancel the merge process
- Check the status of git
- Use `cat` to see the content of `velocity.py`
- Check the history of git and confirm there was no merge commit created
- Force delete the `bad-merge` branch using `git branch -D bad-merge`

Solution 5:

```console
git switch main
git branch bad-merge
git switch bad-merge
```
in `velocity.py` add (yes - wrong units)
```python
print("under a gravity of", gravity, "km/s2")
```
```console
git add velocity.py
git commit -m "Print gravity - wrong units"
git switch main
```
in `velocity.py` add
```python
print("under a gravity of", gravity, "m/s2")
```
```console
git add velocity.py
git commit -m "Print gravity - correct units"
git merge bad-merge          # conflict!
cat velocity.py             # conflict markers are visible
git status                  # velocity.py listed as "both modified"
git merge --abort
git status                  # clean - back to where you were before the merge
cat velocity.py             # conflict markers are gone, file is as it was on main
git lg                      # no merge commit was created
git branch -D bad-merge     # force-delete (it was never cleanly merged)
git lg                      # back to a clean main
```

`git merge --abort` is only available **while a merge is in progress**

The top of the history should look like this (hashes will differ, and remote decorations depend on what you have pushed):

```text
* d6565ee (HEAD -> main) Print gravity - correct units
*   41bccfb Merge b2 into main
|\  
| * f6a3c41 Convert velocity to km/h on b2
* |   834ba50 Merge changes from b1 into main
|\ \  
| * | 34c33d1 (b1) Print velocity on b1
| * | 9de488c Convert velocity to km/h on b1
| |/  
* | 1d1f992 Print velocity on main (wrong unit)
* | 8dd6d57 Convert velocity to km/h
|/  
* 9c793c1 (origin/main) Ignore log and data files
* 9bfc0aa Show result in human readable format
```

## 11:45 - Break - 15'

## 12:00 - 💻 PRACTICAL - Understanding merge conflicts - 30' - CATA

see `PRACTICAL_merge_conflicts.md`

Do not solve the PRACTICAL live. Just ask questions, share experiences or highlight concepts that you noticed were still a bit confusing.

## 12:30 - Lunch - 60'

## 13:30 - Remote operations revisited - 10' - LEILA

🎥 Use [slides](https://tud365.sharepoint.com/:p:/r/sites/ResearchDataServices/Gedeelde%20documenten/Training/Research_Software_Training/lesson_plans/resources/Intermediate%20version%20control%20with%20Git.pptx?d=w33d15b9f24e94794aaa7624d5b908dd3&csf=1&web=1&e=rgIzM0)

Explain remote operations:

- **Fetching**: downloading new data (commits, branches, or tags) from a remote repository into your local repository, without modifying your working files.
- **Pushing**: uploading your local commits to the remote repository.
- **Pulling**: `git pull` is `git fetch` + `git merge` in one step.

Explain **divergent branches**: both the local and remote `main` have moved forward independently. Git can try to reconcile the branches.

Explain the two most common options: `merge` and `rebase`.

## 13:40 - Remote operations live coding - 10' - LEILA

We made some local changes before lunch that are not pushed yet. So let's do that to ensure our remote repo is up to date

```console
git push origin main
```

We confirm in GitHub that we see the changes. Notice that only the `main` branch was pushed. You can push other branches by specifying the branch name or by using the flag `--all`

```console
git push -u origin b1 # move to that branch b1 and push also 
git push origin --all # it will push all commits from different branches to ther upstream remote
```

Check in GitHub that you can see the branches.

Similarly, you can pull from a specific branch

```console
git pull origin b1
```

If you want to sync all the branches from the remote to your local repo, you need to use `fetch`. Remember that `fetch` downloads the data but does not modify your files. It does not attempt to merge.

```console
git fetch --all
```

## 13:50 - Solve a conflict when pushing - 10' - LEILA


Make a small edit directly on GitHub (via the web editor):

1. Open `velocity.py` on GitHub
2. Modify the last line mention `Earth` like this `print("under Earth gravity of", gravity, "m/s2")`
3. Commit with message `Mention Earth in print - GitHub`

Now, back in the terminal, make a **different** local change without pulling:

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
git push origin main        # fails! rejected - remote contains work you do not have
```

Let's ask Git to use `merge` by default

```console
git config pull.rebase false      # merge
```

Resolve it:

```console
git pull origin main        # fetch + attempt merge -> conflict in velocity.py
git status                  # velocity.py listed as "both modified"
```
Since our current task is to unify the gravity values across files, we want to keep the moon gravity and moon print statement.
```text
print("or", velocity_kmh, "km/h")
<<<<<<< HEAD
print("under Moon gravity of", gravity, "m/s2")
=======
print("under Earth gravity of", gravity, "m/s2")
>>>>>>> 55236b36a361c706133116bd4ef1b61164f01c8d
```
Notice the incoming change has a `hash` this is the one coming from the remote repository
```console
nano velocity.py            # keep print mentioning moon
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
git push origin main        # now succeeds
```

Visit GitHub and confirm the resolved file is there.

> **Key message:** the conflict resolution steps are identical whether the divergence comes from a colleague or from your own edit on GitHub. **Pull before you push.**

## 14:00 - 6 💪 Rebase instead of merge - 15' - LEILA

Exercise:

We can use rebase when the changes touch different files or clearly separate parts of a file. This way the rebase is a clean, non-conflicting replay of `history`.

Let's make the output more readable. We will round the value stored in the variable `velocity_kmh` to have only 2 decimals. We used this operation in the `PRACTICAL_collaboration.md` in the last session.

- Pull the latest `main` from remote
- Create a new branch called `round` from `main` and switch to it
- Open `velocity.py` and change `velocity_kmh = round(velocity * 3.6, 2)`
- Run the script. You should see
```
After 2.0 s a free falling object reaches 3.24 m/s
or 11.66 km/h
under Moon gravity of 1.62 m/s2
```
- Stage and commit it with the message `Round velocity_kmh to have 2 decimals`
- Switch back to `main`
- You decide the ensure the variable `velocity` also has two decimals
- Open `velocity.py` and change `velocity = round(gravity * time, 2)`
- Run `velocity.py`. You should see
```python
After 2.0 s a free falling object reaches 3.24 m/s
or 11.664000000000001 km/h
under Moon gravity of 1.62 m/s2
```
- Stage and commit it with the message `Round velocity to have 2 decimals`
- Inspect the result with `git lg` (or the longer version `git log --oneline --all --graph`).
- Notice that the two branches (`main` and `round`) have now diverged
- Switch back to `round` and run `git rebase main`. You should see:
```
Successfully rebased and updated refs/heads/round.
```
- Inspect the result with `git lg` (or the rebase version `git log --oneline --all --graph`)

    Compare what you see with the graph from the previous merges:
    - Where does `round` sit relative to `main`?
    - What happened to the original commit on `round`?

- Switch to `main` and merge `round` with `git merge round`
- Check the graph again — notice that instead of a merge, Git just slides the `main` pointer up to match, like `fast-forwarding` a video to where you already know it ends.

Solution:

```console
git pull origin main
git switch -c round
nano velocity.py        # modify velocity_kmh = round(velocity * 3.6, 2)
git diff
git add velocity.py
git commit -m "Round velocity_kmh to have 2 decimals"
git switch main
nano velocity.py        # modify velocity = round(gravity * time, 2)
git diff
git add velocity.py
git commit -m "Round velocity to have 2 decimals"
git switch round
git rebase main        # Successfully rebased and updated refs/heads/round
git lg                 # round sits in front of main
```

> *DO NOT* clear screen here. So that participants can see the effect of rebase

```console
git switch main
git merge round          # Fast-forward
git lg                   # main label moves forward
```
Notice that instead of a merge, Git just slides the `main` pointer up to match, like `fast-forwarding` a video to where you already know it ends.
```console
python velocity.py      # both changes are in the script

After 2.0 s a free falling object reaches 3.24 m/s
or 11.66 km/h
under Moon gravity of 1.62 m/s2
```

> ⚠️ Rebase rewrites commit history. It is safe on a local branch that you have not shared with anyone. Avoid rebasing branches that have already been pushed.


## 14:15 - 💻 PRACTICAL - Conflicts with Remote Repositories - 40' - CATA


see `PRACTICAL_remote_conflicts.md`

Share experiences or highlight concepts that you noticed were still a bit confusing.

## 14:55 - VS Code demo - 10' - CATA

Some people prefer to use a GUI to work with Git. Let's explore that using VSCode. I will do a short demo.

### Find the repo and explain GUI

- Open VSCode
- Open folder `free_fall`
- Explain file browser
- Click on each file to show content: `velocity.py, time.py.distance.py, .gitignore`
- Explain the left tab to find the git menu
  - Show the log in the bottom left
  - Also open `Git graph` as it is your favorite plugin


### Branch
- Make a new branch `mars`
  - Show how to switch branch + check out
  - Show how to confirm the branch (lower left corner)
- Click on `velocity.py`
  - Change `gravity = 3.72` and `moon -> mars`
  - red deleted
  - green added
- Click on plus to stage
- Write message and click on commit `Using mars gravity in velocity.py`
- Notice the update on the log

### Conflict
- Go back to `main` (double click on `main`)
  - only the HEAD circle moves
- Open `velocity.py` notice the file went back to previous values (`moon`)
- Change values to `jupiter`
  - Change `gravity = 24.79` and `moon -> jupiter`
  - red deleted
  - green added
- Click on plus to stage
- Write message and click on commit `Using jupiter gravity on velocity.py`
- Notice the update on the log

### Merge
- Right click on `mars` branch to say `merge into current branch`

- Solve merge conflict
  - Explain incoming and current branch
  - Show the out of "Accept combination"
  - Show it can also be edited manually

## 15:05 - - 💪 Final Vevox - 10' - CATA

Branching and merging with Git


## 15:15 - Give feedback about the course - 5' - CATA

Go to the link in `links.md`
