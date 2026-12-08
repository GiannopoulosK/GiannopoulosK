<h1 align="center">Hi, I'm Konstantinos 👋</h1>

<p align="center">
  <b>Python backend developer, owning products end to end, from architecture and APIs to infrastructure.</b>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/kongiannopoulos/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white&style=flat-square" alt="LinkedIn"></a>
  <a href="mailto:giannopoulosk.data@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white&style=flat-square" alt="Email"></a>
  <img src="https://img.shields.io/badge/Patras%2C_Greece-lightgrey?style=flat-square" alt="Location">
  <img src="https://img.shields.io/badge/Python_%C2%B7_Django-306998?logo=python&logoColor=white&style=flat-square" alt="Focus">
</p>

---

### 🧑‍💻 About me

- 🏢 **Now:** Leading the development team at MDN Labs, with full ownership of our products and all technical decisions:
  - a **specialty insurance platform** for surety and trade credit;
  - an **SME scoring system** that combines company financials with scraped news, sentiment analysis, and LLM-based processing.
- ⚙️ **Infrastructure:** I also run the platform side: CI/CD, server administration, Docker, Celery workers, and logging and monitoring with Graylog and Grafana.
- 🎓 **Background:** Degree in Mathematics.

### 🛠️ Tech I work with

**Backend:** 
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white&style=flat-square)
![Django](https://img.shields.io/badge/Django-092E20?logo=django&logoColor=white&style=flat-square)
![DRF](https://img.shields.io/badge/Django_REST_Framework-A30000?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white&style=flat-square)
![Celery](https://img.shields.io/badge/Celery-37814A?logo=celery&logoColor=white&style=flat-square)

**Infrastructure:** 
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white&style=flat-square)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white&style=flat-square)
![Linux](https://img.shields.io/badge/Linux-333333?logo=linux&logoColor=white&style=flat-square)
![Grafana](https://img.shields.io/badge/Grafana-F46800?logo=grafana&logoColor=white&style=flat-square)
![Graylog](https://img.shields.io/badge/Graylog-FF3633?style=flat-square)
![CI/CD](https://img.shields.io/badge/CI%2FCD-555555?logo=githubactions&logoColor=white&style=flat-square)

**Also:** 
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white&style=flat-square)
![Angular](https://img.shields.io/badge/Angular-DD0031?logo=angular&logoColor=white&style=flat-square)

### 🤝 Open source

**⭐ Django core**
- **Merged:** [deterministic rename detection (#37554)](https://github.com/django/django/commit/bd4799b422c5c0afd4f084d83040604c9da0c37b): `makemigrations` asked its "did you rename this model?" questions in an order that depended on `PYTHONHASHSEED`; it now sorts removed models, so every run gives the same result.
- **In review:** [`AlterUniqueTogether` ordering (#21812)](https://github.com/django/django/pull/21812): found, reported, and fixed a bug where the autodetector put `AlterUniqueTogether` before the `AddField` it depends on, generating migrations that fail to apply.
- **Reported:** [#37574](https://code.djangoproject.com/ticket/37574), a release-blocker regression where management commands with `requires_settings = False` crash when the settings module's package is missing ([fix](https://github.com/django/django/compare/main...GiannopoulosK:django:ticket_37574)).
- **Fixes in progress:**
  - [#37551](https://code.djangoproject.com/ticket/37551) ([fix](https://github.com/django/django/compare/main...GiannopoulosK:django:ticket_37551)): a Django 6.0 regression where renaming a `db_column` field on one model generates operations for constraints on other models
  - [#37552](https://code.djangoproject.com/ticket/37552) ([fix](https://github.com/django/django/compare/main...GiannopoulosK:django:ticket_37552)): `makemigrations` crash on constraints that have no fields
  - [#37553](https://code.djangoproject.com/ticket/37553) ([fix](https://github.com/django/django/compare/main...GiannopoulosK:django:ticket_37553)): adding a `GeneratedField` made its migration depend on fields added to other models
  - [#36775](https://code.djangoproject.com/ticket/36775) ([fix](https://github.com/django/django/compare/main...GiannopoulosK:django:ticket_36775)): a clear `ImproperlyConfigured` error instead of an `AttributeError` when a syndication `Feed` has no `link`; picked up from a stalled PR
- **Reviews:** [#22350](https://github.com/django/django/pull/22350) (merged), [#22404](https://github.com/django/django/pull/22404), [#20724](https://github.com/django/django/pull/20724).

**Fixes & improvements**
- [django-components #1785](https://github.com/django-components/django-components/pull/1785): add an opt-in `Cross-Origin-Resource-Policy` setting for the component cache route
- [django-auditlog #868](https://github.com/django-commons/django-auditlog/pull/868): fix `NodeNotFoundError` when `contenttypes` migrations are disabled
- [django-celery-results #525](https://github.com/celery/django-celery-results/pull/525): add Python 3.14 support (approved)
- [django-celery-results #526](https://github.com/celery/django-celery-results/pull/526): show seconds for datetime fields in the admin
- [drf-excel #172](https://github.com/django-commons/drf-excel/pull/172): regression test for UUID values (merged)

**More:** [Pull requests I've opened](https://github.com/search?q=is%3Apr+author%3AGiannopoulosK&type=pullrequests&s=created&o=desc) · [Pull requests I've reviewed](https://github.com/search?q=is%3Apr+reviewed-by%3AGiannopoulosK+-author%3AGiannopoulosK&type=pullrequests&s=updated&o=desc)

### 📂 Projects

| Repo | What it is |
| ---- | ---------- |
| [keylex](https://github.com/GiannopoulosK/keylex) | A modular Python library for keyword matching and extraction: exact, regex, and fuzzy matching, NER integration, and pluggable custom matchers. Under active development. |
| [celery-adaptive](https://github.com/GiannopoulosK/celery-adaptive) | A health-aware wrapper for Celery that watches broker health (Redis, RabbitMQ) and adapts task routing, with batching, idempotency, and Prometheus metrics. Experimental. |

Most of my work, including the products above and side projects like a DRF + React Native app for couples, lives in private repos. Happy to talk about it.
