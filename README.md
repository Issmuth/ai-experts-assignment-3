# Instructions

## Run Tests Locally (venv)

1. Create a virtual environment:
	- `python -m venv .venv`
2. Activate it:
	- PowerShell: `.\.venv\Scripts\Activate.ps1`
	- CMD: `.\.venv\Scripts\activate.bat`
    - BASH: `source ./.venv/bin/activate`
3. Install dependencies:
	- `pip install -r requirements.txt`
4. Run tests:
	- `python -m pytest -v`

## Build And Run Tests With Docker

1. Build the image:
	- `docker build -t test-token .`
2. Run tests in the container:
	- `docker run --rm test-token`
