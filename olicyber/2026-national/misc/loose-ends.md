# loose-ends

| | |
|---|---|
| **Section** | OliCyber 2026 Competizione Nazionale |
| **Category** | misc |
| **Solves** | 20 |

## Overview

The attachment is `repo.zip`, a small Git repository with three files (`app.py`, `config.txt`, `README.md`). The description says that a developer accidentally committed sensitive data and then tried to remove every trace: the repository looks clean, with no branch, tag, or commit that mentions the secret. The last sentence is the hint: Git never forgets.

At first glance the repository really is clean. It has three commits and a single tag:

```text
* ccd494d (HEAD -> master, tag: v1.0) Add application
* fe29403 Add configuration
* b9d98c8 Initial commit
```

`git log --all`, `git branch -a`, `git tag -l`, `git show-ref`, and `git reflog --all` show nothing else. Searching the history for suspicious content also finds nothing, because the file that contained the secret is not reachable from any commit:

```bash
git log --all -p | grep -i flag
git grep -n -i 'flag\|secret' $(git rev-list --all)
```

The point is that Git's object database is independent from its references. Deleting a branch, tag, or commit only removes a pointer to an object; the object itself stays in `.git/objects` until garbage collection actually removes it. The secret therefore survives as an **unreachable object**.

## Solve

After extracting the archive, the first checks are the obvious ones:

```bash
unzip repo.zip
cd repo

git log --all --oneline --decorate
git branch -a
git tag -l
git reflog --all
```

All of them agree with the description: only the three public commits exist, and the reflog does not contain a rewritten or deleted commit either. The secret is not in the current tree and not in any reachable blob.

The command that matters here is `git fsck`, which walks the whole object database and reports objects that are not reachable from any ref:

```bash
git fsck --full --unreachable --dangling
```

The output is a single line:

```text
unreachable blob f1b9a6a73b6b6b5ef1a9f4d7ecad48b322f80427
```

A blob is just file content, so it can be printed directly without checking out any commit or tree:

```bash
git cat-file -t f1b9a6a73b6b6b5ef1a9f4d7ecad48b322f80427
git cat-file -p f1b9a6a73b6b6b5ef1a9f4d7ecad48b322f80427
```

The first command confirms it is a blob, and the second prints its content (the flag).