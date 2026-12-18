# gh-homework

One command to start a RAIK183H homework assignment.

```
gh extension install raik183h-labs/gh-homework
```

Then:

```
gh homework clone homework-3
```

It sets up your repository, downloads the code into `~/RAIK183H/Homework/`, and
opens it in VS Code. It prints the `git clone` command it runs. Safe to run
again any time. (`gh homework accept homework-3` still works too.)

Homework is individual work, so it won't ask you for a partner.

## If something goes wrong

```
gh homework --check
```

This is a thin wrapper around [`gh-lab`](https://github.com/raik183h-labs/gh-lab),
which it installs for you if you don't have it.
