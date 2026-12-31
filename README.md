# Teton Chamber of Commerce | Software Testing Project

An educational chamber of commerce web application and system under test developed for CSE 270 at BYU–Idaho. The project combines a responsive static frontend, configurable test data, a Python/Django demonstration service, automated testing and a GitHub Actions deployment pipeline.

**Live demonstration:** https://luthandongombane.github.io/cse270-teton/index.html

## Features

- Community homepage with local news, events, weather and business spotlights.
- Business directory with grid and list views, populated through the Fetch API.
- Four-step membership application wizard and confirmation page.
- Administrator login interface for authentication testing.
- Responsive forest-green and gold design using existing images, HTML and CSS.
- Configurable data sources for stub, local testing and future production environments.

## Technology stack

| Technology | Purpose |
| --- | --- |
| HTML, CSS, JavaScript | Frontend and responsive design |
| JSON and Fetch API | Fixture data and asynchronous requests |
| Python and Django | Demonstration HTTP services |
| Pytest, pytest-mock, Requests | Automated tests and mocked HTTP responses |
| Flake8 | Python linting |
| GitHub Actions, CodeQL | CI/CD and static code analysis |
| GitHub Pages | Static frontend hosting |

## Repository structure

```text
cse270-teton/
├── teton/1.6/
│   ├── index.html
│   ├── directory.html
│   ├── admin.html
│   ├── join*.html
│   ├── thankyou.html
│   ├── config/
│   ├── data/
│   ├── images/
│   ├── scripts/
│   └── styles/
├── directorydata_service/   # Django demonstration service
├── tests/                   # Pytest test cases
└── .github/workflows/       # CI/CD configuration
```

## Run locally

Prerequisites: Git, Python 3 (the CI workflow uses Python 3.12), and a web browser.

```bash
git clone https://github.com/LuthandoNgombane/cse270-teton.git
cd cse270-teton
python -m http.server 5500 --directory teton/1.6
```

Open http://localhost:5500/index.html. The default weather and business directory use local JSON fixtures; no external API key is needed for these features.

### Optional Django test service

In a separate terminal, from the repository root:

```bash
python -m venv .venv
```

Activate the virtual environment (`.venv\Scripts\Activate.ps1` on Windows PowerShell, or `source .venv/bin/activate` on Linux/macOS), then:

```bash
python -m pip install "Django>=4.2,<5.0"
cd directorydata_service
python manage.py migrate
python manage.py runserver 127.0.0.1:8000
```

For local authentication testing, change `userDataUrl` in `teton/1.6/config/config.js` to `USER_DATA_URL_TEST`. The `/users/` endpoint is a deliberately simplified test service with hardcoded demonstration credentials. See `directorydata_service/users/views.py` for the test cases. Do not deploy this authentication service publicly or enter real passwords.

The default login configuration references a missing stub file, so the hosted demo does not support successful login. The admin interface is a placeholder, not a complete management dashboard. Membership confirmation displays submitted data but does not persist an application by default. Use fictional data only; the wizard passes information in URL query parameters.

## Automated testing

From the repository root, with a Python environment active:

```bash
python -m pip install pytest pytest-mock requests requests-mock selenium coverage flake8
python -m pytest tests
```

The existing directory-data test mocks an HTTP response and asserts its status and structure. It does not verify the running backend. The repository also contains a placeholder passing test. Additional browser and integration tests are future work; installing Selenium does not mean browser tests are implemented.

## CI/CD

The workflow in `.github/workflows/main.yml` runs Python linting, Pytest and JavaScript CodeQL analysis, then deploys `teton/1.6` to GitHub Pages when the required jobs succeed. It is triggered by pushes to `main` and can be started manually.

GitHub Pages serves static assets only; the Django service is not deployed by this workflow.

## Skills demonstrated

Responsive web development, DOM manipulation, asynchronous requests, test fixtures and stubs, HTTP status validation, mocking, Python web services, automated linting, static analysis and CI/CD.

## Future improvements

- Replace demonstration authentication with secure server-side authentication and authorization.
- Implement an administrator dashboard and persistent membership applications.
- Expand automated integration, browser and accessibility testing.
- Configure a production API if needed.
- Improve data validation and remove sensitive information from URL query parameters.

## Author

Luthando Ngombane — CSE 270, BYU–Idaho.

GitHub: https://github.com/LuthandoNgombane

This project is an educational demonstration, not an official chamber of commerce service.
