# Step 3 — Install VS Code

## What it is

Visual Studio Code (just **VS Code**) is a free code editor from Microsoft. It's where you'll write Python files, edit notebooks, and view your code. It's the most widely used editor in the industry — what you learn here transfers everywhere.

## Install

```bash
brew install --cask visual-studio-code
```

That puts VS Code in your `/Applications` folder.

## Enable the `code` command in Terminal

Open VS Code once. Then:

1. Press `⇧ ⌘ P` to open the Command Palette
2. Type: **Shell Command: Install 'code' command in PATH**
3. Hit Enter

Now you can open any folder in VS Code from Terminal:

```bash
cd ~/projects/learning-python-with-psychology
code .
```

The `.` means "this folder".

## Install the essential extensions

VS Code is just an editor by itself. Extensions add language support. Run these once:

```bash
code --install-extension ms-python.python
code --install-extension ms-toolsai.jupyter
```

What each does:
- **Python** (Microsoft) — syntax highlighting, debugging, environment selection
- **Jupyter** (Microsoft) — lets you open and run `.ipynb` notebook files inside VS Code itself

## Optional but nice

```bash
code --install-extension charliermarsh.ruff       # Fast Python linter
code --install-extension yzhang.markdown-all-in-one  # Better markdown editing
```

## Verify

```bash
code --version
```

Should print three lines (version, commit hash, architecture).

## A small habit to start

When you start a new lesson, the workflow is:
1. `cd` into the project folder
2. `code .`
3. Open the lesson notebook in the file tree on the left

Memorise that and you'll be fast.

→ Next: [Create a virtualenv and launch Jupyter](04-virtualenv-and-jupyter.md)
