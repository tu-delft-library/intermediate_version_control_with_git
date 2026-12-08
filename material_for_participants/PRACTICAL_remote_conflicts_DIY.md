# PRACTICAL | Conflicts with Remote Repositories (Solo Exercise)

In this practical you will play **two roles on your own**:

- **You** work in your usual `free_fall` folder, the one that is connected to your GitHub repository.
- **Partner** works in a **second copy** of your repository that you will clone to your Desktop under a different name: `free_fall_partner`.

The two folders are completely independent copies. They only communicate through GitHub, exactly like two real collaborators would. Switching between the two folders lets you experience both sides of a conflict.

> **Tips to keep the two roles apart**
> - Open **two terminal windows (or tabs)** side by side. Use one only for `free_fall` and the other only for `free_fall_partner`.
> - Before you run any Git command, check where you are with `pwd`. Most mistakes in this practical come from running a command in the wrong folder!
> - Each step below is labelled with the role that performs it and the folder it happens in.
> - Never copy files between the two folders. Everything must travel through GitHub (`push` and `pull`).
> - Both copies use your Git identity, so the commit author will always be you. That is fine: the commit messages tell you who "did" what.

## What is a remote conflict?

When you and a partner both change the same file and try to share your work through a shared remote repository, Git will stop and ask you to sort it out. This happens in two situations:

- **Push rejected** — you try to upload your work, but your partner pushed first. Git won't overwrite their changes.
- **Pull conflict** — you download your partner's changes, but they clash with edits you've already made locally.

Git will never silently overwrite work. A rejected push or a pull conflict is Git protecting your team's work — not a sign that something has broken.

---

## Setup

### Step 1 — Check the `free_fall` repository

**You**, in your `free_fall` terminal:

- Navigate to your `free_fall` local repository
- Check the status of git. You should be on `main` with no local changes
- Check that `origin` points to **your own** GitHub repository
- If `main` has commits that are not on GitHub yet, push them so that GitHub is up to date

<details>
<summary>🔍 Click here for hints! </summary>

- To see the status use `git status`. It should say `Your branch is up to date with 'origin/main'`
- To see the remote repositories use `git remote -v`
- To push to remote use `git push origin main`
</details>

### Step 2 — Add the starting file

**You**, in your `free_fall` folder:

- Create `velocity_height.py` using nano and add the text below:
  ```python
  # Final velocity of an object dropped from a given height
  gravity = 9.81
  height = 20
  import math
  velocity = math.sqrt(2 * gravity * height)
  print("An object dropped from", height, "m hits the ground at", velocity, "m/s")
  ```
- Run `python velocity_height.py`. You should see `An object dropped from 20 m hits the ground at 19.809088823063014 m/s`
- Stage `velocity_height.py` and commit with the message `Add velocity_height.py`
- Push to the remote repository


<details>
<summary>🔍 Click here for hints! </summary>

- To create a new file with nano use `nano name_of_file`
- To stage a file use `git add name_of_file`
- To commit use `git commit -m "commit message"`
- To push to remote use `git push origin main`
</details>

> **Checkpoint:** On GitHub, you should see `velocity_height.py` in the repository `free_fall`

### Step 3 — Create your virtual partner

You already have your own `free_fall` folder. To avoid mixing the two, you will clone your repository into a **different folder name**. This clone is your virtual Partner. You don't need to invite anyone as a collaborator: the clone belongs to you, so it already has access to your repository.

Open a **second terminal window** and, as **Partner**:
- Move into your `Desktop` directory
- Clone your own repository `git@github.com:YOUR-USERNAME/free_fall.git` into a folder named `free_fall_partner`
- Move into the new `free_fall_partner` folder
- List the folder's contents. You should see `velocity_height.py` together with the other `.py` files
- Check the remote. It should point to the same GitHub repository as `free_fall`

<details>
<summary>🔍 Click here for hints! </summary>

- Replace `YOUR-USERNAME` with your actual GitHub username
- To clone into a specific folder use `git clone url_of_repo name_of_folder`
- You can find the url of your repository with `git remote -v` in your `free_fall` folder, or with the green **Code** button on GitHub (choose SSH)
</details>

> **Checkpoint:** You now have two copies of the repository on your computer, both containing `velocity_height.py` and both pointing to the same GitHub repository. From now on: works in `free_fall`, works in `free_fall_partner`.

---

## 💪 Conflict 1: Push rejected

Partner improves the comment at the top of `velocity_height.py`. You add a conversion to km/h at the bottom. You edit **different lines**, but you will still be rejected when pushing.

**Step 1 — Partner pushes first**

**Partner**, in your `free_fall_partner` folder:
- Open `velocity_height.py` for editing
- Modify the first line (the comment) so that it shows the formula. The line should now read:
```python
# Final velocity of an object dropped from a given height: v = sqrt(2 * g * h)
```
- Check the differences in `velocity_height.py`
- Stage `velocity_height.py` and commit with the message `One: add formula to comment`
- Push changes to remote

<details>
<summary>🔍 Click here for hints! </summary>

- To see the changes in a file use `git diff name_of_file`
- To stage a file use `git add name_of_file`
- To commit use `git commit -m "commit message"`
- To push to remote use `git push origin main`
</details>

**Step 2 — You make a different change and try to push**

Switch to your **`free_fall` terminal**. Do **not** pull yet: you don't "know" that Partner has pushed.

**You**, in your `free_fall` folder:
- Open `velocity_height.py` for editing
- Add two new lines at the bottom and save:
```python
velocity_kmh = velocity * 3.6
print("or", velocity_kmh, "km/h")
```
- Check the differences in `velocity_height.py`
- Stage `velocity_height.py` and commit with the message `A: add velocity in km/h`
- Push changes to remote

You will see a rejection message like:

```
! [rejected]        main -> main (fetch first)
error: failed to push some refs to 'github.com:YOUR-USERNAME/free_fall.git'
...
```
<details>
<summary>🔍 Click here for hints! </summary>

- To see the changes in a file use `git diff name_of_file`
- To stage a file use `git add name_of_file`
- To commit use `git commit -m "commit message"`
- To push to remote use `git push origin main`
</details>

> **Reading the message:** Git is saying: "Someone pushed since you last checked. Pull their changes first, then try again."

**Step 3 — You pull, resolve, then push**

**You**, in your `free_fall` folder:
- Pull the latest changes from `origin/main`

Depending on your git settings, there might be a message like:
```
From github.com:YOUR-USERNAME/free_fall
 * branch            main       -> FETCH_HEAD
   7f80970..c4aa29f  main       -> origin/main
hint: You have divergent branches and need to specify how to reconcile them.
...
```

Ask Git to reconcile the branches using `merge` by default:
- Set your pull strategy to merge (`pull.rebase` set to `false`)
- Try to pull again

Since the changes are on **different lines**, Git will merge automatically and generate a new commit. You need to approve the commit message though! Save the changes and exit nano (`^o + ENTER + ^x`).

Check that both changes are in `velocity_height.py` and push:
- View the contents of `velocity_height.py`
- Run `python velocity_height.py`. You should see two lines: `An object dropped from 20 m hits the ground at 19.809088823063014 m/s` and `or 71.31271976302685 km/h`
- View the commit graph. It should look like this:

```bash
*   xxxxxxx (HEAD -> main) Merge branch 'main' of github.com:...
|\  
| * xxxxxxx (origin/main) One: add formula to comment
* | xxxxxxx A: add velocity in km/h
|/  
* xxxxxxx Add velocity_height.py
```
- Push changes to remote

<details>
<summary>🔍 Click here for hints! </summary>

- To pull from remote use `git pull origin main`
- To set your pull strategy to merge use `git config pull.rebase false`
- To see the commit graph use `git log --oneline --graph` or the alias `git lg`
- To push to remote use `git push origin main`
</details>

**Step 4 — Partner syncs**

Switch to your **`free_fall_partner` terminal**.

**Partner**, sync up so both copies are on the same page:
- Pull the latest changes from `origin/main`
- View the contents of `velocity_height.py`
- View the commit graph

> **Success:** In both folders, `velocity_height.py` includes both changes (the new comment and the km/h lines) and the commit graph shows a merge commit.

---

## 💪 Conflict 2: Pull conflict

Both you and Partner improve the wording of the **same** `print` line in `velocity_height.py`. The edits are different, but both are good, so we will combine them.

**Step 1 — You edit and push**

**You**, in your `free_fall` folder:
- Pull the latest changes from `origin/main`
- Open `velocity_height.py` for editing
- Modify the `print` line that starts with `print("An object dropped from"` so that `An object dropped from` becomes `A stone dropped from`. The line should now read:
```python
print("A stone dropped from", height, "m hits the ground at", velocity, "m/s")
```
- Check the differences in `velocity_height.py`
- Stage `velocity_height.py` and commit with the message `A: say stone instead of object`
- Push changes to remote

🔔 **Do NOT pull in `free_fall_partner` yet!** We are simulating a case where Partner edits the same line without "knowing" there are changes on the remote.

**Step 2 — Partner edits the same line without pulling first**

Switch to your **`free_fall_partner` terminal**.

**Partner**, in your `free_fall_partner` folder:
- Open `velocity_height.py` for editing
- Modify the **same** `print` line so that `hits the ground at` becomes `hits the Earth's surface at`. The line should now read:
```python
print("An object dropped from", height, "m hits the Earth's surface at", velocity, "m/s")
```
- Check the differences in `velocity_height.py`
- Stage `velocity_height.py` and commit with the message `One: say Earth surface`


**Step 3 — Partner pulls and sees the conflict**

**Partner**, in your `free_fall_partner` folder:
- Pull the latest changes from `origin/main`

Depending on the git settings of this folder, there might be a message like:
```
From github.com:YOUR-USERNAME/free_fall
 * branch            main       -> FETCH_HEAD
   7f80970..c4aa29f  main       -> origin/main
hint: You have divergent branches and need to specify how to reconcile them.
...
```
Ask Git to reconcile the branches using `merge` by default:
- Set your pull strategy to merge (`pull.rebase` set to `false`)
- Try to pull again

> `git config` without `--global` only applies to the repository you are in. `free_fall_partner` is a separate repository, so the setting you made in `free_fall` does not carry over.

Git stops as it finds a conflict. Since the changes are on **the same line**, Git asks you to manually solve the conflict.
```
CONFLICT (content): Merge conflict in velocity_height.py
...
```

- Check the status of git. `velocity_height.py` should be listed as `both modified`
- Open `velocity_height.py` with `nano` — you'll see:

```
<<<<<<< HEAD
print("An object dropped from", height, "m hits the Earth's surface at", velocity, "m/s")
=======
print("A stone dropped from", height, "m hits the ground at", velocity, "m/s")
>>>>>>> <HASH>
```

> **Reading the markers:**
> - `<<<<<<< HEAD` → the local version (Partner's)
> - `=======` → dividing line
> - `>>>>>>> <HASH>` → the version from the remote (yours, pushed from `free_fall`)

**Step 4 — Resolve and push**

Both changes are valid. Write one line that combines them:
```python
print("A stone dropped from", height, "m hits the Earth's surface at", velocity, "m/s")
```
> **Nano tip:** Use `^K` to delete a whole line.

**Partner** deletes all three marker lines (and the versions of the `print` line you don't need), saves, then:
- Use `cat` to confirm the contents of `velocity_height.py`
- Run `python velocity_height.py`. You should see `A stone dropped from 20 m hits the Earth's surface at 19.809088823063014 m/s` followed by the km/h line
- Check the differences in `velocity_height.py`
- Stage `velocity_height.py` and commit with the message `Resolve: combine stone and Earth surface`
- Push changes to remote

<details>
<summary>🔍 Click here for hints! </summary>

- To pull from remote use `git pull origin main`
- To set your pull strategy to merge use `git config pull.rebase false`
- To see the status use `git status`
- To push to remote use `git push origin main`
</details>

**Step 5 — You pull the resolved version**

Switch to your **`free_fall` terminal**.

**You**, in your `free_fall` folder:
- Pull the latest changes from `origin/main`
- View the contents of `velocity_height.py`
- View the commit graph

> **Success:** `velocity_height.py` has no conflict markers in either folder. `git push` was accepted. The commit graph shows a new merge commit on `main`.


## Clean up (optional)

Once you are done with the practical, you can remove your virtual partner. Make sure you are **not** inside the folder you are deleting:

```console
cd ~/Desktop
rm -rf free_fall_partner
```

Your `free_fall` repository and the GitHub repository are not affected.

---

## Reflection questions

- In Conflict 1, you edited a different line than Partner. Why was the push still rejected?
- What is the difference between a **push rejected** and a **pull conflict**? At which moment does Git detect each of them?
- Why does Git ask you to pull before you push, rather than just overwriting the remote?
- In the optional challenge, why is it useful to work on separate branches and merge with a PR instead of everyone pushing straight to `main`?
- What habits would help you and your collaborators run into fewer conflicts in a real project?
- What did you find harder or easier about playing both roles yourself compared to working with a real partner?
