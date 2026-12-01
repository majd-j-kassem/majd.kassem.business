# majd.kassem.business — Learning Platform (System Under Test)

A Django web application for students, teachers and courses. I built it as the
**system under test (SUT)** for my QA practice projects.

## What is in this repository
| Path | Content |
|---|---|
| `my_learning_platform/` | Django application (accounts, courses, admin) |
| `my_learning_platform/accounts/tests/` | pytest unit and integration tests |
| `API_POSTMAN/` | Postman collection and environment, run with Newman |
| `Jenkinsfile`, `jenkinsfile.sut_build_staging`, `Jenkinsfile.sut_deploy_live` | Jenkins pipelines: build, run tests, deploy |

The UI test automation (Selenium, pytest, Page Object Model) lives in a separate
repository: [majd.kassem.business_qa](https://github.com/majd-j-kassem/majd.kassem.business_qa).

## Run locally
```bash
cd my_learning_platform
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp _.env_example .env        # then edit the values
python manage.py migrate
python manage.py runserver
```

## Run the tests
```bash
cd my_learning_platform
pytest accounts/tests
```

API tests:
```bash
cd API_POSTMAN
newman run 5_jun_api.json -e 5_jun_env.json
```
