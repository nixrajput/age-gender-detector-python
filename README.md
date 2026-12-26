# Age-Gender Detector
A Deep Learning project for detecting Age and Gender developed using Python and ML.

## Run

You need Python 3 and a webcam.

```bash
git clone https://github.com/nixrajput/age-gender-detector-python.git
cd age-gender-detector-python
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python main.py
```

On Windows, the fourth line is `.venv\Scripts\activate`. Start `main.py` in the project folder, because it opens the model files by relative path. Press `q` in the video window to stop.

`requirements.txt` pins OpenCV 4. OpenCV 5 cannot read the models of this project.

In December 2026, the models were loaded with Python 3.12 and 3.14. The detection with a webcam was not tested then.

## Contributing

Contributions are welcome. [CONTRIBUTING.md](CONTRIBUTING.md) lists the checks that a PR has to pass. Bugs and ideas go to [Issues](https://github.com/nixrajput/age-gender-detector-python/issues). Vulnerabilities follow the [security policy](https://github.com/nixrajput/.github/blob/main/SECURITY.md).

## License

Licensed under the BSD 3-Clause license. See [LICENSE.md](LICENSE.md).
