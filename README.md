# Market AI Company

## Architecture

This project follows **Hexagonal Architecture** (Ports and Adapters pattern), which separates business logic from external concerns.

### Structure

```
src/
├── domain/          # Business entities, value objects, domain rules (core logic)
├── application/     # Use cases, application services (orchestration)
├── infrastructure/  # External adapters (database, APIs, file system)
└── interfaces/      # Input adapters (REST API, CLI, GraphQL)

tests/
├── unit/           # Domain and application layer tests
└── integration/    # Infrastructure and interface tests

docs/               # Documentation
config/             # Configuration files
```

### Layers

- **Domain**: Pure business logic, no dependencies on external frameworks
- **Application**: Coordinates domain objects to fulfill use cases
- **Infrastructure**: Implements technical capabilities (persistence, messaging, etc)
- **Interfaces**: Exposes application functionality to external actors

## Commit Convention

Follow **Conventional Commits** format:

```
<type>: <description>

[optional body]
```

### Types

- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, no logic change)
- `refactor`: Code refactoring (no feature or fix)
- `test`: Adding or updating tests
- `chore`: Maintenance tasks (dependencies, config)

### Examples

```bash
git commit -m "feat: add user registration use case"
git commit -m "fix: resolve null pointer in payment service"
git commit -m "docs: update API endpoints documentation"
git commit -m "refactor: extract validation logic to domain layer"
```

## Installation

```bash
# Instructions pending
```

## Usage

```bash
# Instructions pending
```
