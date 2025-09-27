# 📝 POC: Running `act` (GitHub Actions Locally) on macOS M2

This document captures the proof-of-concept (POC) setup and testing of [`nektos/act`](https://github.com/nektos/act) on a MacBook Pro M2, using VS Code and Docker.

---

## 1. Environment Setup

### Tools Installed

* **Homebrew**: package manager
* **Go** (via `brew install go`) → required to build `act` from source
* **Docker Desktop** (via `brew install --cask docker`) → required for containerized runners
* **VS Code extensions**:

  * `golang.Go`
  * `github.vscode-github-actions`

### Build & Install `act`

```bash
git clone https://github.com/nektos/act.git
cd act

# Run unit tests (see gotcha below)
make test

# Install system-wide (required sudo for /usr/local/bin)
sudo make install
```

### Gotchas

* Running **`make test`** directly failed (`make: go: No such file or directory`) → fixed by installing Go.
* Full test suite hung on **Apple Silicon** (`TestRunDifferentArchitecture`) due to cross-arch container emulation.
  ✅ Workaround: run unit tests only:

  ```bash
  go test ./pkg/... -short
  ```
* `make install` → `Permission denied` when copying to `/usr/local/bin`.
  ✅ Fixed with `sudo make install`.
  (Alternative: use `go install ./...` to `$GOPATH/bin` without sudo.)

---

## 2. Running a Demo Workflow

### Create demo repo

```bash
mkdir ~/act-demo
cd ~/act-demo
git init
```

### Add workflow (`.github/workflows/ci.yml`)

```yaml
name: CI Demo

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Say hello
        run: echo "Hello from act on macOS!"

      - name: Use secret safely
        env:
          MY_SECRET: ${{ secrets.MY_SECRET }}
        run: |
          echo "Secret length: ${#MY_SECRET}"
          echo "$MY_SECRET" | sha256sum | cut -c1-8

      - name: Run Python test
        run: |
          python3 -m venv venv
          source venv/bin/activate
          echo 'print("✅ Python is working!")' > test.py
          python test.py
```

### Add `.secrets` (ignored in Git)

```ini
MY_SECRET=supersecret123
```

### Add `.gitignore`

```gitignore
# Act local secrets
.secrets
venv/
```

---

## 3. Running `act`

### First run: list workflows

```bash
act -l
```

### Run push workflow

```bash
act push --container-architecture linux/amd64 --secret-file .secrets
```

### Logs (sample)

```
Hello from act on macOS!
Secret length: 18
cb9d100f
✅ Python is working!
Job succeeded
```

---

## 4. Issues & Notes

* **Apple Silicon warning**:

  ```
  ⚠ You are using Apple M-series chip and you have not specified container architecture...
  ```

  ✅ Solution: always pass `--container-architecture linux/amd64` or set in `~/.actrc`.

* **Git ref warnings**:

  ```
  unable to get git ref: reference not found
  ```

  Happened because the repo had no commits.
  ✅ Fixed after committing files:

  ```bash
  git add .
  git commit -m "Initial commit"
  ```

* **Secrets best practice**:
  Do not print raw secrets. Instead, verify via length/hash.

* **Images**:

  * **Medium (~500MB)** → good default
  * **Large (~75GB)** → full GitHub runner environment, heavy
  * **Micro (<200MB)** → minimal, only NodeJS, often too limited

* **Version mismatch**:
  Even though we built from source, `act` checks against GitHub release tags (e.g. `0.2.81`), so it may say "newer version available". Safe to ignore.

---

## 5. Verification

* `act --version` works globally (binary in `/usr/local/bin/act`).
* Demo job (`push` event) succeeded locally with secrets and Python test.
* Logs showed ✅ Python working and safe secret processing.

---

## ✅ POC Outcome

We successfully:

* Installed and built `act` on macOS M2
* Ran unit tests (skipping problematic integration tests)
* Created a demo workflow (Python + secrets)
* Verified execution locally with `act push`

This POC confirms local GitHub Actions simulation works on Apple Silicon with `act`.
