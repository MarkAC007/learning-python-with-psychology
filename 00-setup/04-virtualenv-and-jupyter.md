# Step 4 — Virtual environment & Jupyter

## What's a virtual environment, and why?

A **virtual environment** (venv) is an isolated Python install for one project. Why?

- Project A might need pandas 2.2; project B might need pandas 1.5. You can't have both in one Python.
- Without a venv, you install everything globally and it becomes a mess in 6 months.
- **Rule:** every project gets its own venv. No exceptions.

## Get the course code

(You'll learn `git clone` properly in step 5. For now, just follow along.)

```bash
mkdir -p ~/projects
cd ~/projects
git clone https://github.com/MarkAC007/learning-python-with-psychology.git
cd learning-python-with-psychology
```

## Create the venv

From inside the project folder:

```bash
python -m venv .venv
```

That creates a `.venv/` folder. It contains a private copy of Python and a place for libraries to live. It is *not* committed to git (look at `.gitignore` — `.venv/` is excluded).

## Activate it

```bash
source .venv/bin/activate
```

Your prompt changes to show `(.venv)` at the start. That means anything you `pip install` from now on goes into this venv only.

To leave the venv: `deactivate`. To re-enter: `source .venv/bin/activate` again.

## Install the course's libraries

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

This takes 1–3 minutes. It installs pandas, numpy, jupyter, matplotlib, seaborn, scipy.

## Launch Jupyter Lab

```bash
jupyter lab
```

A browser tab opens at `http://localhost:8888`. The left pane is your file tree. Double-click any `.ipynb` file to open it.

To shut Jupyter down: go back to the Terminal and press `Ctrl + C` twice.

## Tell VS Code about your venv

Open the project in VS Code (`code .`). Open any `.ipynb` file. In the **top right** of the notebook, click the **Select Kernel** button. Pick the Python that lives in `.venv/bin/python`. From now on, VS Code runs your notebooks against this venv.

## Verify

With venv active, run:

```bash
python -c "import pandas; print(pandas.__version__)"
```

Should print a 2.x version number.

## The pattern, every time you sit down to work

```bash
cd ~/projects/learning-python-with-psychology
source .venv/bin/activate
jupyter lab     # OR: code .
```

Three lines. That's your starting ritual. You'll do it hundreds of times.

→ Next: [Set up Git and GitHub](05-git-and-github.md)
