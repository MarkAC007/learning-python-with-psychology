# Step 1 — Install Homebrew

## What it is

Homebrew is a *package manager*. Think of it as the App Store, but for command-line tools, and run from the Terminal. macOS doesn't ship with one. Once you have it, installing things like Python, git, or any developer tool becomes a single line.

## Pre-check: Open Terminal

Press `⌘ + Space`, type `Terminal`, hit Enter. A black-or-white window appears with a prompt. This is where most of the course happens.

## Pre-check: Install Apple's Command Line Tools

Many things you'll install later need a C compiler. Apple ships one but it's not installed by default. Run:

```bash
xcode-select --install
```

A dialog will appear. Click **Install**, accept the licence, wait. This can take 15 minutes. It's harmless to run if already installed — it'll just say so.

## Install Homebrew

Paste this into Terminal and press Enter (the official one-liner from [brew.sh](https://brew.sh)):

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

It will:
1. Ask for your Mac password (typing won't show — that's normal)
2. Print a wall of text
3. Take 5–10 minutes
4. End with two suggested commands at the very bottom — **read them and run them**. They add Homebrew to your shell's path.

On Apple Silicon Macs (M1/M2/M3/M4), the suggestion will look like:

```bash
echo >> ~/.zprofile
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```

Run those exactly as printed.

## Verify

Close Terminal. Open a new one. Run:

```bash
brew --version
```

You should see something like `Homebrew 4.x.x`. If you see `command not found`, the path step above didn't run — repeat it.

## Why this matters

Every later step uses Homebrew. If `brew` doesn't work, **stop and fix it** before moving on. The course assumes it's working.

→ Next: [Install Python via pyenv](02-install-python.md)
