# gh-homework

One command to start a RAIK183H homework assignment.

```
gh extension install raik183h-labs/gh-homework
```

Then, from the folder where you keep your course work:

```
gh homework homework-3
```

It sets up your repository, downloads the code, and opens it in Cursor. Safe to
run again any time.

Homework is individual work, so it won't ask you for a partner.

## If something goes wrong

```
gh homework --check
```

This is a thin wrapper around [`gh-lab`](https://github.com/raik183h-labs/gh-lab),
which it installs for you if you don't have it.
