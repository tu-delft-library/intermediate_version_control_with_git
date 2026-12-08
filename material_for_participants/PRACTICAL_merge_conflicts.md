# PRACTICAL | Understanding Merge Conflicts


## Cheat sheet

| Command | What it does |
|-----------------------|---|
| `git merge --abort` | Cancel the merge entirely - restores everything to the pre-merge state|
| `git merge --quit` |  Forgets about the merge in progress but leaves your working tree and index exactly as they are. Afterward, your working tree may be a messy mix of both sides' changes, and Git won't remember that it was a merge. |
| `git reset --hard HEAD~1` | Equivalent of `undoing` that most recent commit |

## 💪 Conflict 1: Same-line edit

Alice and Bob both want to improve the wording of the **same** `print` line in `time.py`. Their edits are different, but both are good, so we will combine them.


⚠️**If `time.py` is missing from your repo**⚠️

If for some reason the repository is missing the file `time.py`, copy and paste the commands below in your terminal according to your operating system:

<details>
<summary>🔍 MacOS/Linux </summary>

```
echo "# Time for an object to free fall from a given height" > time.py
echo "gravity = 9.81" >> time.py
echo "height = 10" >> time.py
git add time.py
git commit -m "Add constants for free fall time"
echo "import math" >> time.py
echo "time = math.sqrt(2 * height / gravity)" >> time.py
echo 'print("An object dropped from", height, "m reaches the ground after", time, "s")' >> time.py
git add time.py
git commit -m "Add free fall time calculation"
sed -i '' 's/time,/time_round,/g' time.py
sed -i '' '/^print/i\
time_round = round(time, 2)
' time.py
git add time.py
git commit -m "More readable rounded time value"
```
</details>

<details>
<summary>🔍 Windows Git bash </summary>

```
echo "# Time for an object to free fall from a given height" > time.py
echo "gravity = 9.81" >> time.py
echo "height = 10" >> time.py
git add time.py
git commit -m "Add constants for free fall time"
echo "import math" >> time.py
echo "time = math.sqrt(2 * height / gravity)" >> time.py
echo 'print("An object dropped from", height, "m reaches the ground after", time, "s")' >> time.py
git add time.py
git commit -m "Add free fall time calculation"
sed -i 's/time,/time_round,/g' time.py
sed -i '/^print/i time_round = round(time, 2)' time.py
git add time.py
git commit -m "More readable rounded time value"
```
</details>




**Step 1 — Alice's branch**

1. Navigate to your `free_fall` local repository
2. Create a new branch named `alice` and switch to it
3. Confirm you are indeed in the new branch `alice`
4. Open `time.py` for editing
5. Modify the last line (the `print` line) so that `An object dropped from` becomes `A stone dropped from`. The line should now read:
```python
print("A stone dropped from", height, "m reaches the ground after", time_round, "s")
```
6. Check the differences of file `time.py`
7. Stage `time.py` and commit with the message `Alice: say stone instead of object`
8. View the commit graph for all branches


<details>
<summary>🔍 Click here for hints! </summary>

- To see the current branch use `git branch`
- To create and switch in one step, add the flag `-c` to `git switch`
- To see the commit graph for all branches use `git log --oneline --all --graph` or the alias `git lg`
- To see the changes in a file use `git diff name_of_file`
- To stage a file use `git add name_of_file`
- To commit a file use `git commit -m "commit message"`
</details>

**Step 2 — Bob's branch**

9. Bob branches from `main`, not from `alice` branch. So first, switch back to `main`
10. View the commit graph for all branches. Confirm the `HEAD` points to `main`
11. Create a new branch named `bob` and switch to it
12. Open `time.py` for editing
13. Modify the last line (the `print` line) so that `reaches the ground after` becomes `hits the ground after`. The line should now read:
```python
print("An object dropped from", height, "m hits the ground after", time_round, "s")
```
14. Check the differences of file `time.py`
15. Stage `time.py` and commit with the message `Bob: say hits the ground`


<details>
<summary>🔍 Click here for hints! </summary>

- To create use `git branch name_of_branch`
- To switch between branches use `git switch name_of_branch`
- To create and switch in one step, add the flag `-c` to `git switch`
- To see the commit graph for all branches use `git log --oneline --all --graph` or the alias `git lg`
- To see the changes in a file use `git diff name_of_file`
- To stage a file use `git add name_of_file`
- To commit a file use `git commit -m "commit message"`
</details>

**Step 3 — Merge and see the conflict**

16. Switch to `main`
17. View the commit graph for all branches
18. Merge `alice` into `main` (this should work fine)
19. Merge `bob` into `main` (this should create a conflict)
20. Open `time.py` with `nano` — you'll see:

```
<<<<<<< HEAD
print("A stone dropped from", height, "m reaches the ground after", time_round, "s")
=======
print("An object dropped from", height, "m hits the ground after", time_round, "s")
>>>>>>> bob
```

> **Reading the markers:**
> - `<<<<<<< HEAD` → your current branch's version
> - `=======` → dividing line
> - `>>>>>>>` → the incoming branch's version


<details>
<summary>🔍 Click here for hints! </summary>

- To switch between branches use `git switch name_of_branch`
- To merge a branch into the current branch use `git merge incoming_branch`

</details>

**Step 4 — Resolve**

21. Write one line that includes both improvements, e.g.:

```python
print("A stone dropped from", height, "m hits the ground after", time_round, "s")
```

22. Delete all three marker lines (and the version of the `print` line you don't need), save, then:
> **Nano tip:** You can use `^K` to delete a whole line 

23. Check the differences of file `time.py`
24. Stage `time.py` and commit with the message `Merge: combine Alice and Bob`
25. Run `python time.py`. You should see `A stone dropped from 10 m hits the ground after 1.43 s`
26. Check the status of git to make sure there are no local changes
27. View the commit graph for all branches. It should look like this: 

```bash
*   xxxxxxx (HEAD -> main) Merge: combine Alice and Bob
|\  
| * xxxxxxx (bob) Bob: say hits the ground
* | xxxxxxx (alice) Alice: say stone instead of object
|/  
* xxxxxxx Print gravity - correct units
```
28. With the merge complete and the script running, you can delete the branches `alice` and `bob`
29. View the commit graph for all branches. Notice that the graph stays the same but the `tags` of the branches are gone: 

```bash
*   xxxxxxx (HEAD -> main) Merge: combine Alice and Bob
|\  
| * xxxxxxx Bob: say hits the ground
* | xxxxxxx Alice: say stone instead of object
|/  
* xxxxxxx Print gravity - correct units
```

<details>
<summary>🔍 Click here for hints! </summary>

- To delete a branch use `git branch -d name_of_branch name_of_another_branch`

</details>

## 💪 Conflict 2: Delete vs edit

One person deletes the comment at the top of `distance.py`, another person rewrites that same comment. Which change to keep?

**Step 1 — Create the two branches**

1. Switch to `main`
2. Create a new branch named `remove` and switch to it
3. Open `distance.py` for editing
4. Remove the first line (the comment). The content of `distance.py` should look like the text below:
```python
gravity = 1.62
time = 5
distance = 0.5 * gravity * time ** 2
print("After", time,"s the free fall distance on Moon is", distance, "m")
```
5. Check the differences of file `distance.py`
6. Stage `distance.py` and commit with the message `Remove comment`
7. Switch to `main` to create a new branch
8. Create a new branch named `rewrite` and switch to it
9. Open `distance.py` for editing
10. Modify the first line `# Distance that an object free falls during a given time` with `# Free fall distance using formula: d = 0.5 * g * t^2` and save
11. Check the differences of file `distance.py`
12. Stage `distance.py` and commit with the message `Rewrite comment to show the formula`
13. View the commit graph for all branches


<details>
<summary>🔍 Click here for hints! </summary>

- To switch between branches use `git switch name_of_branch`
- To create use `git branch name_of_branch`
- To create and switch in one step, add the flag `-c` to `git switch`
- To see the changes in a file use `git diff name_of_file`
- To see the commit graph for all branches use `git log --oneline --all --graph` or the alias `git lg`

</details>

**Step 2 —  Merge and resolve**

14. Switch to `main`
15. Merge `remove` into `main` (this should be clean)
16. Merge `rewrite` into `main` (this should create a conflict)
17. Check the status of git. You should see something like:
```
You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Unmerged paths:
  (use "git add <file>..." to mark resolution)
	both modified:   distance.py
```

18. Open `distance.py` with `nano` — notice that one side of the conflict is **empty**. That is how Git shows "this side deleted the line":

```
<<<<<<< HEAD
=======
# Free fall distance on the Moon: d = 0.5 * g * t^2
>>>>>>> rewrite
```

19. Remove the comment entirely (keep no comment line), remove conflict markers and save
20. Use `cat` to confirm the contents of `distance.py`
21. Stage `distance.py` and commit with the message `Merge: Confirm removal of comment`
22. View the commit graph. It should look like this: 
```bash
*   xxxxxx (HEAD -> main) Merge: Confirm removal of comment
|\  
| * xxxxxxx (rewrite) Rewrite comment to show the formula
* | xxxxxxx (remove) Remove comment
|/  
*   xxxxxxx Merge: combine Alice and Bob
```

<details>
<summary>🔍 Click here for hints! </summary>

- To switch between branches use `git switch name_of_branch`
- To merge branches, first stand on the branch that will *receive* the changes and then do the merge with `git merge incoming_branch`

</details>

**Step 3 —  Try the opposite**

Undo and resolve the other way:

23. Undo the merge commit with a hard reset to the previous commit
24. View the commit graph for all branches (confirm the merge commit is gone)
25. Merge `rewrite` again to reproduce the conflict
26. Open `distance.py` for editing

Imagine this code will be read by humans who are learning about free fall, so a comment with the formula is worth keeping.

27. Keep `# Free fall distance using formula: d = 0.5 * g * t^2`, remove conflict markers and save
28. Use `cat` to confirm the contents of `distance.py`
29. Stage `distance.py` and commit with the message `Merge: Keep comment with formula`
30. Run `python distance.py` to ensure script still runs!
31. Check the status of git to make sure there are no local changes
32. With the merge complete and the script running, you can delete the branches `rewrite` and `remove`
33. View the commit graph. It should look like this: 
```bash
*   xxxxxx (HEAD -> main) Merge: Keep comment with formula
|\  
| * xxxxxxx Rewrite comment to show the formula
* | xxxxxxx Remove comment
|/  
*   xxxxxxx Merge: combine Alice and Bob
```
<details>
<summary>🔍 Click here for hints! </summary>

- To undo the latest commit (perform a hard reset) use `git reset --hard HEAD~1`
- To delete a branch use `git branch -d name_of_branch name_of_another_branch`

</details>


> **Take home message:** If you resolve this without thinking, you might permanently delete someone's work. In a real project, always ask why something was deleted before accepting "theirs."

## 💪 Conflict 3: Multi-file conflict

Two branches choose different planets. One of them changes **both** files, the other changes only one. Git will only complain about one file, but your intention is for both files to agree.

**Step 1 — Create the two branches**

1. Switch to `main`
2. Create a new branch named `jupiter` and switch to it
3. Open `time.py`, modify gravity from `9.81` to `24.79` (Jupiter)
4. Open `distance.py`, modify gravity from `1.62` to `24.79`
5. Check the differences
6. Stage `time.py` and `distance.py`
7. Commit with the message `Use Jupiter gravity`
8. Switch back to `main`
9. View the commit graph for all branches. Confirm `HEAD` points to `main`
10. Create a new branch named `moon` and switch to it
11. Open `time.py`, modify gravity from `9.81` to `1.62` (Moon)
12. Check the differences
13. Stage `time.py` and commit with the message `Use Moon gravity in time.py`



<details>
<summary>🔍 Click here for hints! </summary>

- To switch between branches use `git switch name_of_branch`
- To create use `git branch name_of_branch`
- To create and switch in one step, add the flag `-c` to `git switch`
- To see the commit graph for all branches use `git log --oneline --all --graph` or the alias `git lg`

</details>

**Step 2 — Merge**

14. Switch to `main`
15. Merge `jupiter` into `main` (this should be clean)
16. Merge `moon` into `main` (this should create a conflict in `time.py`)



<details>
<summary>🔍 Click here for hints! </summary>

- To switch between branches use `git switch name_of_branch`
- To merge branches, first stand on the branch that will *receive* the changes and then do the merge with `git merge incoming_branch`

</details>

**Step 3 — Resolve, then check consistency**

The conflict is only in `time.py`, but `distance.py` now silently uses Jupiter gravity (`24.79`) while its `print` line still says *"on Moon"*. Whatever planet you choose, **all files must use the same gravity**.

17. Open `time.py`, choose the Moon value `gravity = 1.62`, remove all conflict markers, save
18. Open `distance.py`, update the gravity to that of the Moon (`1.62`)
19. Run `python time.py`. You should see `A stone dropped from 10 m hits the ground after 3.51 s`
20. Run `python distance.py`. You should see `After 5 s the free fall distance on Moon is 20.25 m`
21. Stage both files and commit with the message `Merge: Use Moon gravity in all files`


Verify consistency:
Search both `time.py` and `distance.py` for the line containing `gravity =` and compare the results.

> **New command:** `grep` allows you to search files using text patterns.
```bash
grep 'gravity =' *.py
```

Expected output:
```
distance.py:gravity = 1.62
time.py:gravity = 1.62
velocity.py:gravity = 9.81
```
oh oh! we still have one inconsistency on `velocity.py`

**Step 3 — Use amend to flag inconsistency**

Because we are actively working on `velocity.py` on the `main` branch, we do not want to modify it now.

Let's use **amend** to make this clear in the commit message of the latest commit.

22. Run `git commit --amend -m "Merge: Moon gravity in all files - except velocity.py"`
23. Check the status of git to make sure there are no local changes
24. With the merge complete and the scripts running, you can delete the branches `jupiter` and `moon`
25. View the commit graph. It should look like this: 

```bash
*   xxxxxxx (HEAD -> main) Merge: Moon gravity in all files - except velocity.py
|\  
| * xxxxxxx Use Moon gravity in time.py
* | xxxxxxx Use Jupiter gravity
|/  
*   xxxxxxx Merge: Keep comment with formula
```

## Reflection questions

- In Conflict 2, how did you decide whether to keep or remove the comment? What would make that easier in a real project?
- Why does Git pause and ask you to decide, rather than picking the most recent change?
- In Conflict 3, why is it a problem if `time.py`, `distance.py` or `velocity.py` use different gravity values?
- Git reported a conflict in only one file in Conflict 3. Why is a clean merge not always a *correct* merge?
