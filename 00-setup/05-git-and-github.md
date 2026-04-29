# Step 5 — Git and GitHub

## The two things, distinguished

- **Git** is a tool that tracks changes to files. It runs on your laptop.
- **GitHub** is a website that hosts git repositories online. It's where you back things up and share them.

You use git locally, then push to GitHub.

## Install (if not already there)

macOS often has git via Xcode CLT. Check:

```bash
git --version
```

If it prints a version, you're good. If not:

```bash
brew install git
```

## Install the GitHub CLI

```bash
brew install gh
```

`gh` is the official GitHub command-line tool. It handles authentication painlessly.

## Tell git who you are

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Use the same email as your GitHub account.

## Authenticate with GitHub

```bash
gh auth login
```

Choose:
- **GitHub.com**
- **HTTPS**
- **Login with a web browser**

It'll open a browser, you'll paste a one-time code, done.

## Verify

```bash
gh auth status
```

Should say "Logged in to github.com as your-username".

## Make your first change & commit

From inside the project folder:

```bash
echo "I started this on $(date)" >> notes.md
git status
```

`git status` shows `notes.md` as untracked. Stage it:

```bash
git add notes.md
git commit -m "Add my first note"
```

You just made a commit — a saved snapshot of the file.

## Fork the course and push your own work

The course repo is read-only for you. To make changes, **fork it** to your own account:

```bash
gh repo fork MarkAC007/learning-python-with-psychology --clone=false
```

Then change your local repo's "remote" to point at your fork:

```bash
git remote set-url origin https://github.com/YOUR-USERNAME/learning-python-with-psychology.git
git push -u origin main
```

Now your work is backed up online and visible only to you (or to the world if you make it public — your call).

## The daily git pattern

After finishing a lesson:

```bash
git status                       # what changed?
git add 01-foundations/          # stage the things you worked on
git commit -m "Finish lesson 1"  # commit with a message
git push                         # send to GitHub
```

Four lines. Same as the Jupyter ritual — you'll do it constantly.

## Why bother?

Two reasons:
1. **Backups.** Your laptop dies, your work survives.
2. **Habit.** Every developer commits constantly. Building the muscle now is worth months later.

→ You're done with setup. Open [`SYLLABUS.md`](../SYLLABUS.md) and start Module 01.
