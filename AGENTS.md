# AI agent guidelines

## Project

**age-gender-detector-python**: a script that estimates the age and gender of the faces in front of a webcam, with OpenCV and pre-trained models.

This is an old project. Keep it working and safe. Do not modernize or restructure it unless the owner asks.

## Checks

Run these commands before you call a change done. CI runs the same ones, a secret scan of the whole history and a vulnerability scan of `requirements.txt`. The repo has no tests.

```bash
pip install -r requirements.txt
python -m py_compile main.py
sed '/^video = /,$d' main.py | python -
```

The last command runs `main.py` up to the line that opens the camera. So it loads the three models, but it does not detect a face.

## Good to know

- Stay on OpenCV 4. OpenCV 5 removed the importers for Caffe and TensorFlow models, so it cannot load the files here. Close a Dependabot PR that moves `opencv-python` to 5.
- `main.py` opens the model files by relative path, so start it in the project folder.
- The two `.caffemodel` files have 45 MB each. Do not commit another version of them without a reason, because each one stays in the history.

## CI

- Pin each action to a full commit SHA, with the version in a comment.
- Give each workflow `permissions` and a `concurrency` group. Give each job `timeout-minutes`.
- Set `persist-credentials: false` on each checkout, unless a later step pushes.
- Never use `pull_request_target`.
- When you add a package manager, add an entry to `.github/dependabot.yml`.

## Conventions

- Write Conventional Commits. Use the imperative, at most 50 characters and no trailing period. `.gitmessage` has the format.
- `master` changes only through a squash-merged PR. The PR title becomes the commit message.
- Write one line per paragraph and per list item in Markdown. Never wrap a paragraph at a fixed column.
- Never use an em dash. Use a hyphen or two sentences.
- Write comments that explain why, not what.
