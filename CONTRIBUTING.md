# Contributing to Age-Gender Detector

Thanks for your interest in Age-Gender Detector. Please follow the [Code of Conduct](https://github.com/nixrajput/.github/blob/main/CODE_OF_CONDUCT.md).

## Set up

```bash
git clone https://github.com/nixrajput/age-gender-detector-python.git
cd age-gender-detector-python
git config commit.template .gitmessage
```

The [README](README.md#run) describes how to install the packages.

## The checks

```bash
python -m py_compile main.py
sed '/^video = /,$d' main.py | python -
```

The second command runs `main.py` up to the line that opens the camera, so it loads the three models. CI runs both. It also scans the history for secrets and the packages for known vulnerabilities. The repo has no tests, so try your change with a webcam.

## Workflow

1. Create a branch from `master` with a descriptive name, such as `fix/empty-input`.
2. Change only what the PR is about.
3. If users see the change, update the README in the same PR.
4. Open the PR. Its title becomes the commit message, so write it as a Conventional Commit: `fix: handle empty input`.

## Report a problem

Bugs and ideas go to [Issues](https://github.com/nixrajput/age-gender-detector-python/issues). Never report a vulnerability in a public issue. Follow the [security policy](https://github.com/nixrajput/.github/blob/main/SECURITY.md) instead.
