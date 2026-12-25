# Ranked Choice — Symfony / Vue.js Shop

A historical e-commerce reference project built with Symfony and Vue.js, demonstrating a traditional server-rendered storefront with interactive frontend components and a separate administration area.

> **Project status:** historical portfolio project (2021). The original dependencies and deployment scripts are retained for context or retired where appropriate. This is not a maintained production shop. A current runtime build and test execution have not been verified.

## What the repository demonstrates

| Area | Implementation evidence |
| --- | --- |
| Product catalog | Products, categories, product images, sale collections; storefront controllers and entities |
| Shopping workflow | Cart and cart products, orders and order products, promo codes |
| Administration | Separate admin controller namespace and role-protected routes |
| Customer accounts | Registration, authentication, profile, password-reset workflow and optional OAuth integrations |
| Backend integration | Doctrine ORM, API Platform configuration, Symfony Messenger and mailer |
| Frontend | Twig templates, Vue 2 components, Vuex, Webpack Encore and Bootstrap |
| Quality | Unit, integration, functional and Behat test directories; PHPUnit, Panther, PHPStan and CircleCI configuration |

## Technology stack

- PHP (historical Composer constraint: >= 7.2.5; original CI used PHP 7.4)
- Symfony 5.2, Doctrine ORM, API Platform 2.5, Symfony Messenger
- Vue.js 2, Vuex, Bootstrap 4, Webpack Encore
- PostgreSQL 12 (original Docker configuration); SQLite in test configuration
- PHPUnit 9, Behat, Symfony Panther, PHPStan

These versions describe the historical repository, not a recommendation for new applications.

## Repository map

| Path | Purpose |
| --- | --- |
| `src/Controller/Admin/`, `src/Controller/Main/` | Admin and storefront request handlers |
| `src/Entity/`, `src/Repository/` | Persistence models and data access |
| `src/Messenger/`, `src/EventSubscriber/` | Message processing and event listeners |
| `src/Security/`, `src/Form/` | Authentication and form logic |
| `assets/js/`, `templates/` | Client-side components and rendered pages |
| `migrations/`, `fixtures/`, `src/DataFixtures/` | Database migrations and demonstration data |
| `tests/` | Historical automated tests |
| `.docker/`, `.circleci/` | Original container and CI configuration |

## Local reproduction notes

Use an isolated, disposable development environment only. The original PHP, Symfony, Node dependencies and container images are legacy; installation may require compatible tooling and may fail on a modern host.

1. Clone the repository and review `composer.json`, `package.json` and the lockfiles.
2. Configure local overrides in `.env.local`; generate a fresh application secret. The committed defaults are for local demonstration only. The Docker configuration uses PostgreSQL on loopback port 15432; the PHP container uses the internal service address.
3. Review the historical Docker and Composer setup before building. The existing initialization scripts are not a validated deployment procedure.
4. To populate a disposable database, review the migrations and demonstration fixtures first. **Never load these fixtures into a production database.**
5. Review the frontend build scripts in `package.json` and run the compatible development build only in the isolated environment.

## Tests and verification

The repository includes grouped PHPUnit tests, Behat scenarios and browser-test infrastructure. The historical `make tests` target drops and recreates the configured test database: run it only against a disposable test database after checking all environment variables.

No new runtime test results, dependency-security guarantees or live demo are claimed.

## Configuration and deployment

External mail and OAuth credentials are not required for local browsing; configure these optional integrations only with fresh, separately managed credentials. Remote deployment is intentionally disabled in the current revision. Do not reuse historical deployment settings or previously published credentials.

## About

Alexander Bruk — Senior PHP & Symfony Engineer

[Professional website](https://alexanderbruk.com/) · [Engineering case studies](https://alexanderbruk.com/en/case-studies/) · [GitHub profile](https://github.com/thenostromo)

No open-source license is asserted: the historical Composer manifest identifies the project license as proprietary.
