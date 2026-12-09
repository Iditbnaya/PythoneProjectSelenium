# Python Selenium Project

A legacy Selenium browser-automation exercise for a gift-purchase website, with a Jenkins pipeline example.

## Files

- `Buyme_Project.py`: browser interactions covering registration, gift selection, recipient details, and form submission.
- `Jenkinsfile`: Windows-based pipeline draft for running the script.
- `test1.py`: placeholder content, not a runnable test suite.
- `chromedriver.exe`: a bundled driver; compatibility with current Chrome versions is not guaranteed.

## Before use

The script expects Python, Selenium, Chrome, a compatible ChromeDriver, a URL file at `C:\temp\buyme.txt`, and an image at `C:\temp\pic.png`. Driver locations and other local paths are hard-coded.

It uses legacy Selenium APIs and page-specific selectors. Update the environment, driver configuration, and selectors before attempting to run it. The Jenkins command syntax also requires review.

**Do not run the script unchanged against a live service.** It contains hard-coded account/contact values and submits forms. Replace these with approved test data and use only a test environment you are authorized to automate. Do not commit real credentials.

Use a fresh local virtual environment rather than the checked-in `venv/` directory.
