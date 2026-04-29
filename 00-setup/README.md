# Module 00 — Setup (macOS)

**Time: ~90 minutes** (most of which is downloads — go make a coffee).

This module gets your Mac ready to write and run Python. Don't skip steps. Don't change tools. The exact toolchain below is chosen so you spend the rest of the course learning Python, not debugging your environment.

## What you're installing and why

| Step | Tool | Why |
|---|---|---|
| 1 | **Homebrew** | macOS's missing package manager. Installs everything else cleanly. |
| 2 | **pyenv + Python 3.12** | Lets you have any Python version, isolated from the one Apple ships. |
| 3 | **VS Code** | Your code editor. Free, fast, Microsoft-made. |
| 4 | **Virtual environment + Jupyter** | An isolated Python environment for this course, plus the notebook tool. |
| 5 | **Git + GitHub** | How you save and share your work. |

## Order

1. [Install Homebrew](01-install-homebrew.md)
2. [Install Python via pyenv](02-install-python.md)
3. [Install VS Code](03-install-vscode.md)
4. [Create a virtualenv & launch Jupyter](04-virtualenv-and-jupyter.md)
5. [Set up Git & GitHub](05-git-and-github.md)

## Definition of Done

You can do all of the following from memory, on a fresh terminal:

- [ ] `brew --version` prints a version
- [ ] `pyenv version` shows Python 3.12.x
- [ ] You can open VS Code by typing `code .` in any folder
- [ ] `source .venv/bin/activate` followed by `jupyter lab` opens Jupyter in your browser
- [ ] `git status` and `gh repo view` work without errors

If any of those fail, go back and re-do that step before moving to Module 01.
