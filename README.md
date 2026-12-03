# Product Catalog Microservice — TDD & BDD

A final coursework project from the **Introduction to Test and Behavior Driven Development** course, part of the **IBM DevOps and Software Engineering Professional Certificate** on Coursera.

## Project Overview

A product catalog microservice for an e-commerce application built using Python and Flask.

Building upon the supplied database model, product creation endpoint and administrative interface, the assignment involved implementing the remaining REST API operations and applying Test Driven Development (TDD) and Behavior Driven Development (BDD) practices.

## Technical Highlights

- REST API supporting product CRUD operations.
- Product filtering by name, category and availability.
- Database model and API endpoint testing.
- Automated test data generation using Factory Boy.
- BDD scenarios using Gherkin, Behave and Selenium.
- Automated background data loading.
- Code coverage measurement and static code analysis.
- PostgreSQL database running in Docker.

## Technologies

- Python & Flask
- SQLAlchemy & PostgreSQL
- Docker
- Nose & Coverage.py
- Factory Boy
- Behave & Selenium
- PyLint & Flake8

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Service health check |
| POST | `/products` | Create a product |
| GET | `/products` | List and filter products |
| GET | `/products/<id>` | Retrieve a product |
| PUT | `/products/<id>` | Update a product |
| DELETE | `/products/<id>` | Delete a product |

## Testing

### Test Driven Development (TDD)

Model and REST API tests cover product CRUD operations, filtering and error handling.

A code coverage milestone of **95%** is documented in the repository's commit history.

### Behavior Driven Development (BDD)

Nine scenarios covering:

- Service availability
- Product creation, retrieval, update and deletion
- Listing all products
- Searching by name, category and availability

## Key Project Files

| File | Purpose |
|---|---|
| [factories.py](./tests/factories.py) | Automated test data generation |
| [test_models.py](./tests/test_models.py) | Database model tests |
| [test_routes.py](./tests/test_routes.py) | REST API tests |
| [routes.py](./service/routes.py) | REST API implementation |
| [products.feature](./features/products.feature) | BDD scenarios |
| [load_steps.py](./features/steps/load_steps.py) | Background data loading |
| [web_steps.py](./features/steps/web_steps.py) | Selenium step definitions |

## Development Environment

The project was developed and tested within the IBM Skills Network lab environment using the supplied development configuration and setup scripts.

| Command | Purpose |
|---|---|
| `bash bin/setup.sh` | Configure the original lab environment |
| `make tests` | Run tests and measure code coverage |
| `make lint` | Perform static code analysis |
| `make run` | Start the application |
| `behave` | Execute BDD scenarios |

The supplied configuration is intended for educational development. Tests should only be executed against a dedicated test database.

## Acknowledgements & Credits

- **[IBM](https://www.ibm.com/) & IBM Skills Network** — Original project concept, curriculum, starter code, database model and administrative interface.
- **John J. Rofrano** — Original project author.
- **[Coursera](https://www.coursera.org/)** — Educational platform and course delivery.

## License

Licensed under the [Apache License 2.0](./LICENSE), as provided by the original repository.

---

Assignment completed by [Joshua Chong](https://github.com/RyugaV3).
