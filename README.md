# Getting Started with pyenv + virtualenv (macOS)

Guidelines for new data scientists on the team -  who want clean, reproducible Python environments on a Mac.

> **What you'll do, in a nutshell:** install a tool to manage Python *versions* (pyenv), install a tool to manage isolated *project environments* (pyenv-virtualenv), then use both together so every DS project gets its own clean, self-contained Python setup. Roughly 20–30 minutes, most of it waiting for installs.

---

## 1. Why do I need any of this?

By default, your Mac ships with a system Python. Installing packages straight into it (or even into a single "global" Python) causes two classic headaches:

- **Version conflicts** — Project A needs Python 3.9, Project B needs Python 3.11. You can only have one "default" Python otherwise.
- **Dependency conflicts** — Project A needs `pandas==1.5`, Project B needs `pandas==2.1`. Installing both into the same environment breaks one of them.

Two tools solve these two *separate* problems:

| Tool | Problem it solves |
|---|---|
| **pyenv** | Lets you install and switch between multiple **Python versions** |
| **virtualenv** | Lets you create isolated **project-level environments** (separate package installs) for a given Python version |

They're not competitors — they're complementary. `pyenv` picks *which Python interpreter* you're using; `virtualenv` creates *a sandbox* using that interpreter so your packages don't leak between projects.

> **Note:** You may have heard of `uv`, which bundles version management + virtual envs + package installing into one very fast tool. It's a great modern option, but this guide sticks to `pyenv` + `virtualenv` since that's a widely-used, stable combo and a good way to understand what's happening under the hood. For me, I am still transitioning to UV...but yeah i still have the feels for this combo (sucker for pain lol)...

---

## 2. Install Homebrew (if you don't have it)

Homebrew is the standard macOS package manager. Open **Terminal** and run:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Verify it installed:

```bash
brew --version
```

---

## 3. Install pyenv

```bash
brew install pyenv
```

### Check which shell you're using

```bash
echo $SHELL
```

This guide assumes **zsh** (default on modern macOS, config file `~/.zshrc`). If it prints `/bin/bash` instead, swap `~/.zshrc` for `~/.bash_profile` in every step below.

### Back up your config before editing it

```bash
cp ~/.zshrc ~/.zshrc.backup
```

If anything goes wrong later, you can always restore with `cp ~/.zshrc.backup ~/.zshrc`.

### Check if pyenv is already hooked in

Before adding anything, check whether this line is already there (re-adding it won't break anything, but it's messy and unnecessary):

```bash
grep 'pyenv init' ~/.zshrc
```

- **If it prints a matching line** → already set up, skip to [Verify](#verify) below.
- **If it prints nothing** → add it:

```bash
echo 'eval "$(pyenv init -)"' >> ~/.zshrc
source ~/.zshrc
```

> **Safety tip:** `>>` appends to the end of the file without touching anything else — it will never overwrite your existing config. It's safe to run.

### Verify

```bash
pyenv --version
```

Then open a **new** terminal tab (don't close your current one) to confirm the config loads cleanly with no errors on startup.

---

## 4. Install a Python version with pyenv

See what versions are available:

```bash
pyenv install --list
```

(This list is long — search for something like `3.11` with `pyenv install --list | grep 3.11`)

Install a version, e.g.:

```bash
pyenv install 3.11.9
```

### Set it as your default (global) version

```bash
pyenv global 3.11.9
```

Confirm:

```bash
pyenv version
python --version
```

> **Tip:** `pyenv global` sets the default for your whole user account. You can also do `pyenv local 3.11.9` inside a specific project folder — it drops a `.python-version` file there so pyenv auto-switches versions just by `cd`-ing into that folder.

---

## 5. Install the pyenv-virtualenv plugin

`pyenv-virtualenv` is a plugin for pyenv that lets pyenv create and manage your virtual environments directly — so you don't have to juggle `virtualenv` commands and folder paths separately. This is the setup we'll use going forward.

```bash
brew install pyenv-virtualenv
```

Check if it's already hooked into your shell before adding anything:

```bash
grep 'virtualenv-init' ~/.zshrc
```

- **If it prints a matching line** → already set up, skip ahead.
- **If it prints nothing** → add it (this appends below your existing `pyenv init` line, it won't touch anything else):

```bash
echo 'eval "$(pyenv virtualenv-init -)"' >> ~/.zshrc
source ~/.zshrc
```

### Verify

```bash
pyenv virtualenv --version
```

Open a new terminal tab and confirm it still starts up cleanly.

---

## 6. Create and use a virtual environment

Create a named environment tied to a specific Python version:

```bash
pyenv virtualenv 3.11.9 my_ds_project_env
```

This creates an isolated environment called `my_ds_project_env`, built on top of Python 3.11.9.

### Activate it

```bash
pyenv activate my_ds_project_env
```

Your terminal prompt should now show `(my_ds_project_env)` at the start of the line. Any package you install now (`pip install pandas`, `pip install scikit-learn`, etc.) stays inside this environment only. To see what packages u have installed in the environment, u can do `pip list`

### Deactivate it

```bash
pyenv deactivate
```

### Auto-activate per project folder (recommended)

Instead of remembering to activate manually every time, navigate to your project folder and pin the environment to it:

```bash
mkdir my_ds_project
cd my_ds_project
pyenv local my_ds_project_env
```

This drops a `.python-version` file in the folder. From now on, every time you `cd` into `my_ds_project`, the environment activates automatically — and deactivates when you `cd` out.

---

## 7. Putting it together: the mental model

```
pyenv
 └── manages WHICH Python version is available (3.9, 3.10, 3.11...)
       └── pyenv-virtualenv
             └── manages ISOLATED PACKAGE ENVIRONMENTS built on top of
                 whichever Python version you choose
```

A typical workflow per project:

1. `cd` into (or create) your project folder
2. `pyenv virtualenv 3.11.9 my_ds_project_env` → creates an isolated environment using that version
3. `pyenv local my_ds_project_env` → pins this folder to auto-activate that environment
4. `cd` in and out to activate/deactivate automatically
5. `pip install -r requirements.txt` (or install packages as needed)

---

## 8. Quick reference / cheat sheet

| Task | Command |
|---|---|
| List installable Python versions | `pyenv install --list` |
| Install a Python version | `pyenv install 3.11.9` |
| Set global default version | `pyenv global 3.11.9` |
| See current version in use | `pyenv version` |
| Create a pyenv-managed virtualenv | `pyenv virtualenv 3.11.9 env_name` |
| List existing virtualenvs | `pyenv virtualenvs` |
| Activate a virtualenv | `pyenv activate env_name` |
| Deactivate | `pyenv deactivate` |
| Auto-activate per folder | `pyenv local env_name` |
| Delete a virtualenv | `pyenv uninstall env_name` |

---

## 9. Health check: is everything set up correctly?

Run these anytime you want to confirm your setup is intact — useful if it's been a while since you configured things, or after any `.zshrc` edit.

```bash
grep 'pyenv init' ~/.zshrc          # should print a matching line
grep 'virtualenv-init' ~/.zshrc     # should print a matching line
which python                         # should point to ~/.pyenv/shims/python
pyenv version                        # shows the active version/env
python --version                     # should match pyenv version above
```

If all of these come back as expected, your setup is healthy and you don't need to touch `~/.zshrc` again.

---

## 10. What even is `.zshrc`, and how do I look inside it?

You've been editing this mysterious `~/.zshrc` file this whole guide — so let's actually explain what the heck it is. When I was starting, I too had a nervous breakdown staring at that shit.

> **In plain English:** `.zshrc` is a startup script that runs automatically *every time you open a new terminal window or tab*. Think of it like a checklist your terminal reads before it lets you type anything — "set up my prompt, remember my shortcuts, and make sure pyenv/virtualenv are switched on." That's why every `eval "$(pyenv init -)"` line we added earlier needs to live here: it's the terminal's way of loading pyenv every single time, not just once.

A few things worth knowing:
- The `~` means your home folder (e.g. `/Users/yourname`)
- The leading `.` makes it a **hidden file** — it won't show up in Finder or a normal `ls`, by design (macOS hides most config/dotfiles to avoid clutter)
- `rc` stands for "run commands" — an old Unix convention for "a file full of setup commands to run"

### How to look inside it (without opening a scary text editor)

The safest, fastest way — just print the whole file to your terminal:
```bash
cat ~/.zshrc
```
This dumps the contents and immediately hands control back to you. No "exiting" required.

If the file is long and you only care about your pyenv-related lines:
```bash
grep 'pyenv' ~/.zshrc
```
`grep` searches for a keyword and only prints matching lines — much easier to scan than the whole file.

Want line numbers too (handy if you ever need to point someone to a specific line)?
```bash
grep -n 'pyenv' ~/.zshrc
```

### ✏️ How to actually edit it, and exit safely

If you need to add or change something, open it with `nano` (a simple, beginner-friendly terminal editor):
```bash
nano ~/.zshrc
```

Inside nano:
| Want to... | Press |
|---|---|
| Search for a word (e.g. `pyenv`) | `Control + W`, type the word, `Enter` |
| Scroll down a page | `Control + V` |
| Scroll up a page | `Control + Y` |
| Save and exit | `Control + X` → `Y` → `Enter` |
| Exit *without* saving changes | `Control + X` → `N` |

> 🧭 **Getting lost?** Nano shows a menu of shortcuts at the very bottom of the screen at all times — `^` there means "Control", not Shift.

### 🛟 The golden safety rule

Before editing `.zshrc` for real, back it up — it takes 2 seconds and saves you a headache:
```bash
cp ~/.zshrc ~/.zshrc.backup
```
If anything ever looks broken after an edit (weird errors when opening a new tab, `pyenv` command not found, etc.), restore instantly with:
```bash
cp ~/.zshrc.backup ~/.zshrc
```
Then open a **new** terminal tab to confirm it's back to normal. Keeping your current, working tab open while you test in a new one means you're never truly "locked out," even if something goes wrong.

---

## 11. Common beginner gotchas

- **"I installed a package but Python says it's not found."** You probably forgot to activate your environment first. Check for `(env_name)` in your prompt.
- **`pyenv install` seems to hang or fail on macOS.** Often it's missing build dependencies. Run:
  ```bash
  brew install openssl readline sqlite3 xz zlib tcl-tk
  ```
  then retry the install.
- **`python --version` still shows the old version after `pyenv global`.** Make sure `eval "$(pyenv init -)"` is actually in your shell config and you've restarted the terminal (or run `source ~/.zshrc`).
- **`pyenv activate` / `pyenv local` doesn't auto-switch.** Make sure `eval "$(pyenv virtualenv-init -)"` is in your shell config, not just `pyenv init -`.
- **Committing environment files to git by accident.** Add this to `.gitignore`:
  ```
  .python-version
  ```
  (This is optional — some teams like committing `.python-version` so everyone uses the same version. Just be consistent.)

---

## 12. Next steps

Once this feels comfortable, it's worth exploring:
- `requirements.txt` (`pip freeze > requirements.txt`) for reproducible installs
- `pip install -r requirements.txt` to recreate an environment on another machine
- Eventually trying `uv` or `poetry` once the fundamentals of "version vs. environment" click
