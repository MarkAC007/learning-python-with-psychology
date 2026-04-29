# Step 2 — Install Python via pyenv

## Why not just use the Python that comes with macOS?

macOS ships with a Python (`/usr/bin/python3`), but:
- It's there for the operating system, not for you. Don't touch it.
- It's an old version, locked to whatever shipped with your macOS release.
- Installing libraries into it can break system tools.

The professional approach is **pyenv** — a tool that lets you install any Python version, switch between them per-project, and keep system Python untouched.

## Install pyenv

```bash
brew install pyenv
```

That should finish in under a minute.

## Hook pyenv into your shell

Add these lines to your shell config so `pyenv` activates in every new terminal:

```bash
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.zshrc
echo '[[ -d $PYENV_ROOT/bin ]] && export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.zshrc
echo 'eval "$(pyenv init - zsh)"' >> ~/.zshrc
```

Then close and reopen Terminal (or run `exec zsh`).

## Install Python 3.12

```bash
pyenv install 3.12.7
```

This downloads and *compiles* Python from source. It will take 3–7 minutes. Don't worry about the verbose output. If it fails with a message about `zlib` or `bzip2`, run:

```bash
brew install openssl readline sqlite3 xz zlib tcl-tk
```

…then try the install again.

## Set 3.12.7 as the default

```bash
pyenv global 3.12.7
```

## Verify

```bash
python --version
which python
```

You should see:

```
Python 3.12.7
/Users/your-name/.pyenv/shims/python
```

If `which python` prints `/usr/bin/python` — the shell hook didn't apply. Reopen Terminal and check.

## What just happened

You now have your *own* Python, isolated from the system. `pyenv` will manage as many versions as you want — this course uses 3.12.

→ Next: [Install VS Code](03-install-vscode.md)
