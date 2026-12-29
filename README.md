# Go DDD & Onion Architecture Example and Techniques

[![Go Version](https://img.shields.io/badge/go-1.24.3-blue.svg)](https://golang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/iktakahiro/oniongo)

English | [日本語](README.ja_JP.md)

A sample Go Todo RPC application demonstrating how to structure a clean, maintainable, and testable backend using Domain-Driven Design (DDD) and Onion Architecture with Connect-Go, Ent, and SQLite.

> **Note:** This repository is a sample designed to demonstrate how to implement DDD and Onion Architecture in a Go application. If you use it as a reference for a production system, please be sure to add authentication, authorization, and appropriate security measures before deployment.

Related implementations in other languages:

* Python: [dddpy](https://github.com/iktakahiro/dddpy)
* Rust: [dddrs](https://github.com/iktakahiro/dddrs)

## Who This Repository Is For

* Go developers looking for a concrete, working reference of Domain-Driven Design (DDD) and Onion Architecture
* Engineers exploring how to decouple core business logic from transport protocols (gRPC / Connect-Go) and persistence (Ent / SQLite)
* Teams interested in practical Go patterns for dependency injection (`samber/do`), transaction boundaries (Unit of Work), unit testing with mocks (`mockery`), and API E2E testing (`runn`)

## Tech Stack

| Category | Technology | Role |
| :--- | :--- | :--- |
| RPC Framework | **gRPC & Connect-Go** | RPC server supporting gRPC, gRPC-Web, and Connect protocols over HTTP/2 (`h2c`) |
| ORM | **Ent** | Type-safe ORM for Go with schema-driven code generation |
| Database | **SQLite** | Lightweight embedded database for local development (`go-sqlite3`) |
| Schema / Codegen | **Buf** | Protocol Buffer management, linting, breaking-change detection, and code generation |
| Dependency Injection | **samber/do** | Lightweight DI container for wiring components across layers |
| Migrations | **Atlas** | Database migration tool generating and applying SQL migrations from Ent schemas |

## Architecture

This repository follows **Onion Architecture**, organizing code into four concentric layers so that business rules stay independent of frameworks, transport protocols, and databases.

### Dependency Direction

All dependencies point **inward** toward the Domain layer. Inner layers define interfaces, and outer layers provide concrete implementations:

```text
┌───────────────────────────┐       ┌────────────────────────────────────────┐
│    Presentation Layer     │       │          Infrastructure Layer          │
│    (internal/api/grpc)    │       │  (internal/infrastructure/ent, sqlite) │
└─────────────┬─────────────┘       └───────────────────┬────────────────────┘
              │ calls Use Cases &                       │ implements Repository &
              │ maps Domain types/errors                │ TransactionRunner
              ▼                                         ▼
        ┌────────────────────────────────────────────────────────┐
        │          Application Layer (internal/application)      │
        │     Use Cases (todoapp) & Unit of Work interface (uow) │
        └───────────────────────────┬────────────────────────────┘
                                    │ uses Entities, Value Objects,
                                    │ Errors, & Repository interfaces
                                    ▼
        ┌────────────────────────────────────────────────────────┐
        │             Domain Layer (internal/domain)             │
        │    Entities, Value Objects, Errors, Repository IFs     │
        └────────────────────────────────────────────────────────┘

  Composition Root: cmd/server/main.go & internal/infrastructure/di
```

* **Domain Layer** (`internal/domain`): Has no dependencies on any other internal layer.
* **Application Layer** (`internal/application`): Depends only on the Domain layer and its own `uow` transaction interface.
* **Presentation Layer** (`internal/api/grpc`): Depends on Application use cases and Domain types/errors, translating between protobuf messages and Go types.
* **Infrastructure Layer** (`internal/infrastructure`): Implements interfaces defined by the Domain (`todo.TodoRepository`) and Application (`uow.TransactionRunner`) layers using Ent ORM and SQLite.
* **Composition Root** (`internal/infrastructure/di`, `cmd/server/main.go`): Wires concrete implementations together via `samber/do` and starts the HTTP/2 server.

### Directory Structure

```text
.
├── cmd/
│   └── server/                      # Application entrypoint (HTTP/2 server, CORS, gRPC reflection)
├── proto/
│   └── oniongo/v1/                  # Protocol Buffer definitions (todo.proto)
├── internal/
│   ├── domain/                      # Domain Layer
│   │   └── todo/                    # Entities, Value Objects, Domain Errors, Repository interface
│   ├── application/                 # Application Layer
│   │   ├── todoapp/                 # Use Cases (Create, Get, GetAll, Update, Start, Complete, Delete)
│   │   └── uow/                     # Unit of Work interface (TransactionRunner)
│   ├── infrastructure/              # Infrastructure Layer
│   │   ├── ent/                     # Ent ORM setup
│   │   │   ├── db/                  # SQLite client singleton & Ent TransactionRunner
│   │   │   ├── entgen/              # Ent generated code
│   │   │   ├── repository/todorepo/ # TodoRepository implementation
│   │   │   └── schema/              # Ent schema definitions
│   │   ├── sqlite/migrations/       # Atlas SQL migration files
│   │   └── di/                      # Dependency injection container setup (samber/do)
│   ├── api/                         # Presentation Layer
│   │   └── grpc/
│   │       ├── gen/                 # Generated protobuf and Connect-Go code
│   │       ├── handler/todohandler/ # Connect-Go RPC handlers, mappers, and error conversion
│   │       └── middleware/          # Unary logging interceptor
│   └── mocks/                       # Mock implementations generated by mockery
├── e2e/                             # End-to-end API test scenarios (runn)
└── db/                              # Local SQLite database file (dev.db)
```

### Domain Layer

The domain layer encapsulates core business logic and invariants, remaining completely independent of external frameworks and databases. In this repository, it consists of:

1. **Entities**: Core business objects with identity and behavior (`todo.go`)
2. **Value Objects**: Type-safe types encapsulating identifiers and states (`todo_id.go`, `todo_status.go`)
3. **Domain Errors**: Typed errors representing business rule violations (`NotFoundError`, `ValidationError`, `StateError` in `errors.go`)
4. **Repository Interfaces**: Contracts for persistence operations (`todo_repository.go`)

#### 1. Entity

The `Todo` entity represents a todo item and enforces its invariants (such as requiring a non-empty title and preventing invalid state transitions):

```go
// Todo is the entity that represents a todo item.
type Todo struct {
	id          TodoID
	title       string
	body        string
	status      TodoStatus
	createdAt   time.Time
	updatedAt   time.Time
	completedAt *time.Time
}

// NewTodo creates a new Todo.
func NewTodo(title string, body string) (*Todo, error) {
	if title == "" {
		return nil, &ValidationError{Field: "title", Message: "title is required"}
	}
	now := time.Now()
	return &Todo{
		id:          NewTodoID(),
		title:       title,
		body:        body,
		status:      TodoStatusNotStarted,
		createdAt:   now,
		updatedAt:   now,
		completedAt: nil,
	}, nil
}
```

Key characteristics of the `Todo` entity:

* Encapsulates business rules and invariants (fields are unexported)
* Provides domain methods for state transitions (`Start()`, `Complete()`) and updates (`SetTitle()`, `SetBody()`)
* Maintains data integrity by returning typed domain errors (`ValidationError`, `StateError`)
* Uses value objects (`TodoID`, `TodoStatus`) for type safety

#### 2. Value Objects

Value objects provide type safety and encapsulate parsing and conversion logic:

```go
// TodoID is the identifier for a Todo.
type TodoID uuid.UUID

// NewTodoID creates a new TodoID.
func NewTodoID() TodoID {
	id, _ := uuid.NewV7()
	return TodoID(id)
}

// TodoStatus represents the status of a Todo.
type TodoStatus int

const (
	// TodoStatusNotStarted represents a todo that has not been started.
	TodoStatusNotStarted TodoStatus = iota
	// TodoStatusInProgress represents a todo that is in progress.
	TodoStatusInProgress
	// TodoStatusCompleted represents a todo that has been completed.
	TodoStatusCompleted
)

// statusStrings maps TodoStatus values to their string representations.
var statusStrings = map[TodoStatus]string{
	TodoStatusNotStarted: "NOT_STARTED",
	TodoStatusInProgress: "IN_PROGRESS",
	TodoStatusCompleted:  "COMPLETED",
}
```

#### 3. Repository Interface

The repository interface defines the persistence contract without depending on any database technology:

```go
// TodoRepository is the interface that wraps the basic CRUD operations for Todo.
type TodoRepository interface {
	Create(ctx context.Context, todo *Todo) error
	Update(ctx context.Context, todo *Todo) error
	FindAll(ctx context.Context) ([]*Todo, error)
	FindByID(ctx context.Context, id TodoID) (*Todo, error)
	Delete(ctx context.Context, id TodoID) error
}
```

### Application Layer

The application layer coordinates domain objects to fulfill application use cases. It consists of:

1. **Use Cases**: Focused application services, one per operation (`internal/application/todoapp`)
2. **Transaction Management**: The `uow.TransactionRunner` interface for managing transaction boundaries (`internal/application/uow`)
3. **Error Handling**: Preserving domain errors so the presentation layer can map them to appropriate RPC status codes

#### 1. Use Case Implementation

Each use case defines a clear interface and struct with a single `Execute` method:

```go
// CreateTodoUseCase is the interface that wraps the basic CreateTodo operation.
type CreateTodoUseCase interface {
	Execute(ctx context.Context, req CreateTodoRequest) error
}

// createTodoUseCase is the implementation of the CreateTodoUseCase interface.
type createTodoUseCase struct {
	todoRepository todo.TodoRepository
	txRunner       uow.TransactionRunner
}

// Execute creates a new Todo.
func (u createTodoUseCase) Execute(ctx context.Context, req CreateTodoRequest) error {
	newTodo, err := todo.NewTodo(req.Title, req.Body)
	if err != nil {
		// Return domain error directly for proper error handling
		return err
	}
	err = u.txRunner.RunInTx(ctx, func(ctx context.Context) error {
		if err := u.todoRepository.Create(ctx, newTodo); err != nil {
			return fmt.Errorf("failed to save todo: %w", err)
		}
		return nil
	})
	if err != nil {
		return fmt.Errorf("failed to execute transaction: %w", err)
	}
	return nil
}
```

Key characteristics of use cases:

* Follow the single responsibility principle (one use case per action)
* Manage transactions cleanly through the Unit of Work pattern
* Depend only on interfaces (`TodoRepository`, `TransactionRunner`), making unit testing straightforward
* Resolve dependencies in constructors using `samber/do`

#### 2. Transaction Management

The application layer defines the `TransactionRunner` interface without knowing the underlying database driver or ORM:

```go
// TransactionRunner is the interface for running operations within a transaction.
type TransactionRunner interface {
	RunInTx(ctx context.Context, fn func(ctx context.Context) error) error
}
```

### Infrastructure Layer

The infrastructure layer implements the interfaces defined by the inner layers and handles concrete technology details. It includes:

1. **Repository Implementations**: Concrete `TodoRepository` built with Ent ORM (`internal/infrastructure/ent/repository/todorepo`)
2. **Database Schema**: Ent schema definitions (`internal/infrastructure/ent/schema`)
3. **Database Client & Transaction Runner**: SQLite connection management and Ent-backed `uow.TransactionRunner` (`internal/infrastructure/ent/db`)
4. **Database Migrations**: SQLite migration scripts managed by Atlas (`internal/infrastructure/sqlite/migrations`)
5. **Dependency Injection**: Service container registration using `samber/do` (`internal/infrastructure/di`)

#### 1. Repository Implementation

`todoRepository` implements `todo.TodoRepository` using the active Ent transaction retrieved from `context.Context`:

```go
// todoRepository is the implementation of the TodoRepository interface.
type todoRepository struct{}

// Create creates the Todo.
func (r todoRepository) Create(ctx context.Context, todo *todo.Todo) error {
	tx, err := db.GetTx(ctx)
	if err != nil {
		return err
	}

	status := todoschema.Status(todo.Status().String())
	_, err = tx.TodoSchema.Create().
		SetTitle(todo.Title()).
		SetBody(todo.Body()).
		SetStatus(status).
		Save(ctx)
	if err != nil {
		return fmt.Errorf("failed to create todo: %w", err)
	}
	return nil
}
```

Unlike the domain interface, code in the infrastructure layer is free to depend on specific persistence technologies (Ent ORM and SQLite in this repository).

#### 2. Data Mapping

The infrastructure layer also converts between Ent models and domain entities using reconstruction helpers:

```go
// convertEntToTodo converts ent.TodoSchema to domain Todo
func convertEntToTodo(v *entgen.TodoSchema) (*todo.Todo, error) {
	status, err := todo.NewTodoStatusFromString(string(v.Status))
	if err != nil {
		return nil, fmt.Errorf("failed to convert status %v: %w", v.Status, err)
	}
	return todo.ReconstructTodoWithStatus(
		v.ID,
		v.Title,
		*v.Body,
		status,
		v.CreatedAt,
		v.UpdatedAt,
		v.CompletedAt,
	), nil
}
```

### Presentation Layer

The presentation layer exposes the application over gRPC / Connect-Go. It includes:

1. **RPC Handlers**: Individual handler structs per RPC composed into `todoServiceHandler` (`internal/api/grpc/handler/todohandler`)
2. **Generated Code**: Protocol Buffer types and Connect-Go service stubs generated by Buf (`internal/api/grpc/gen`)
3. **Input Validation**: Request field constraints declared with `buf.validate` in `todo.proto`, combined with runtime UUID parsing in handlers and domain-level `ValidationError` checks
4. **Error Handling**: Mapping domain errors to Connect status codes via `toConnectError` (`errors.go`)
5. **Middleware**: Cross-cutting concerns such as RPC request/duration logging (`internal/api/grpc/middleware/logging_interceptor.go`)

#### 1. RPC Handler

Each RPC handler lives in its own file under `internal/api/grpc/handler/todohandler/`, converts protobuf inputs into a use case request, invokes the use case, and translates any returned error:

```go
func (h createTodoHandler) CreateTodo(
	ctx context.Context,
	req *connect.Request[v1.CreateTodoRequest],
) (*connect.Response[v1.CreateTodoResponse], error) {
	// Extract body value if present
	body := ""
	if req.Msg.Body != nil {
		body = *req.Msg.Body
	}

	// Create use case request
	useCaseReq := todoapp.CreateTodoRequest{
		Title: req.Msg.Title,
		Body:  body,
	}

	// Execute use case
	if err := h.useCase.Execute(ctx, useCaseReq); err != nil {
		return nil, toConnectError(err)
	}

	// Return response
	return connect.NewResponse(&v1.CreateTodoResponse{}), nil
}
```

#### 2. Protocol Buffer Definition

The API contract is defined in `proto/oniongo/v1/todo.proto` with `buf.validate` annotations:

```protobuf
// TodoService provides all todo-related operations
service TodoService {
  // CreateTodo creates a new todo item
  rpc CreateTodo(CreateTodoRequest) returns (CreateTodoResponse);

  // GetTodo retrieves a todo item by its ID
  rpc GetTodo(GetTodoRequest) returns (GetTodoResponse);

  // GetTodos retrieves all todo items
  rpc GetTodos(GetTodosRequest) returns (GetTodosResponse);

  // UpdateTodo updates an existing todo item
  rpc UpdateTodo(UpdateTodoRequest) returns (UpdateTodoResponse);

  // StartTodo changes the todo status to in progress
  rpc StartTodo(StartTodoRequest) returns (StartTodoResponse);

  // CompleteTodo changes the todo status to completed
  rpc CompleteTodo(CompleteTodoRequest) returns (CompleteTodoResponse);

  // DeleteTodo deletes a todo item
  rpc DeleteTodo(DeleteTodoRequest) returns (DeleteTodoResponse);
}

message CreateTodoRequest {
  string title = 1 [(buf.validate.field).string.min_len = 1];
  optional string body = 2;
}
```

## Getting Started

### Prerequisites

* **Go 1.24.3** with `CGO_ENABLED=1` (required by `github.com/mattn/go-sqlite3`)
* **Atlas** (required for `make migrate-up` and `make migrate-diff`; version `0.33.0` is specified in `.mise.toml`)
* **grpcurl** (optional, for running the sample gRPC requests below)
* **runn** (optional, for running E2E tests)

> **Tip:** If you use `mise`, `.mise.toml` automatically configures Go `1.24.3`, Atlas `0.33.0`, and `CGO_ENABLED=1`.

### Setup & Run

1. Clone this repository and move into the project directory.

2. Install the Go development and code-generation tools (`golangci-lint`, `mockery`, `buf`, `protoc-gen-go`, and `protoc-gen-connect-go`):

```bash
make install
```

3. Generate code (Protocol Buffers, Ent ORM, and test mocks):

```bash
make buf-generate
make ent-generate
make mockgen
```

4. Apply database migrations to `db/dev.db`:

```bash
make migrate-up
```

5. Start the server:

```bash
make server
```

The server listens on port `8080` by default (`localhost:8080`) and also runs Ent schema migration (`db.Migrate()`) at startup. To use a different port, set the `PORT` environment variable:

```bash
PORT=9090 make server
```

## API Examples

Because the server enables gRPC Server Reflection (`v1` and `v1alpha`) over HTTP/2 cleartext (`h2c`), you can call every RPC directly with `grpcurl`. Connect-Go also accepts HTTP/JSON `POST` requests on the same endpoint (as demonstrated in the E2E tests under `e2e/`).

> **Note:** In the examples below that take an `id`, replace `550e8400-e29b-41d4-a716-446655440000` with an actual UUID returned by `GetTodos`.

* Create a new todo:

```bash
grpcurl -plaintext -d '{
  "title": "Implement DDD architecture",
  "body": "Create a sample application using DDD principles"
}' localhost:8080 oniongo.v1.TodoService/CreateTodo
```

* Get all todos:

```bash
grpcurl -plaintext -d '{}' localhost:8080 oniongo.v1.TodoService/GetTodos
```

* Get a specific todo:

```bash
grpcurl -plaintext -d '{
  "id": "550e8400-e29b-41d4-a716-446655440000"
}' localhost:8080 oniongo.v1.TodoService/GetTodo
```

* Update a todo:

```bash
grpcurl -plaintext -d '{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "title": "Refine DDD architecture",
  "body": "Update the sample application details"
}' localhost:8080 oniongo.v1.TodoService/UpdateTodo
```

* Start a todo:

```bash
grpcurl -plaintext -d '{
  "id": "550e8400-e29b-41d4-a716-446655440000"
}' localhost:8080 oniongo.v1.TodoService/StartTodo
```

* Complete a todo:

```bash
grpcurl -plaintext -d '{
  "id": "550e8400-e29b-41d4-a716-446655440000"
}' localhost:8080 oniongo.v1.TodoService/CompleteTodo
```

* Delete a todo:

```bash
grpcurl -plaintext -d '{
  "id": "550e8400-e29b-41d4-a716-446655440000"
}' localhost:8080 oniongo.v1.TodoService/DeleteTodo
```

## Development

### Code Generation

This project uses several code generation commands defined in the `Makefile`:

```bash
# Generate protobuf and Connect-Go code
make buf-generate

# Generate Ent ORM code
make ent-generate

# Create a new Ent schema (e.g., name=Label; the name must not already exist)
make ent-new name=Label

# Generate mocks for testing
make mockgen
```

### Database Migrations

Atlas migration files are stored in `internal/infrastructure/sqlite/migrations/`:

```bash
# Generate a new migration diff from Ent schemas
make migrate-diff name=add_new_field

# Apply pending migrations to db/dev.db
make migrate-up
```

### Running Tests

#### Unit Tests

Run all unit tests across the repository (`go test -v ./...`):

```bash
make test
```

You can also run tests for individual packages:

```bash
go test -v ./internal/domain/todo/...
go test -v ./internal/application/todoapp/...
go test -v ./internal/api/grpc/handler/todohandler/...
```

#### End-to-End Tests

This project uses [runn](https://github.com/k1LoW/runn) for API end-to-end testing. Test scenarios are written in YAML and executed against a running server over Connect's HTTP/JSON endpoint.

First, start the server in another terminal:

```bash
make server
```

Then run the E2E tests:

```bash
# Run all E2E tests
make e2e-test

# Run with verbose output
make e2e-test-verbose
```

The E2E test files are located in the `e2e/` directory:

* `create_todo.yaml`: Tests creating a todo item and cleaning it up
* `get_todos.yaml`: Tests retrieving all todo items
* `todo_lifecycle.yaml`: Tests the full todo lifecycle (create, get, start, update, complete, delete)
* `validation_test.yaml`: Tests error responses for an empty title, an invalid UUID, and a non-existent todo

Example E2E test scenario (excerpt from `e2e/create_todo.yaml`):

```yaml
desc: Create a new todo
runners:
  req: http://localhost:8080
steps:
  create_todo:
    desc: Create a new todo item
    req:
      /oniongo.v1.TodoService/CreateTodo:
        post:
          headers:
            Content-Type: application/json
          body:
            application/json:
              title: "Buy groceries"
              body: "Milk, eggs, bread"
```

### Code Quality

The repository configures the following tools to maintain code quality:

* **golangci-lint** (`.golangci.toml`): Go linting (`errcheck`, `errorlint`, `govet`, `ineffassign`, `staticcheck`, `unused`) and formatting (`gofmt`, `gofumpt`, `gci`, `golines`)
* **buf** (`buf.yaml`): Protocol Buffer linting (`STANDARD`) and breaking-change detection (`FILE`)
* **mockery** (`.mockery.yml`): Generating `testify` mocks for domain and application interfaces

```bash
# Format code
make fmt

# Run linter
make lint
```

## Key Design Patterns

### 1. Dependency Injection

Dependencies are registered in a single composition root (`internal/infrastructure/di/dependency_injection.go`) using `samber/do`, keeping each layer loosely coupled:

```go
func DependencyInjection() *do.Injector {
	injector := do.New()

	do.Provide(injector, db.NewEntTransactionRunner)

	// Repositories
	do.Provide(injector, todorepo.NewTodoRepository)

	// UseCases
	do.Provide(injector, todoapp.NewCreateTodoUseCase)
	do.Provide(injector, todoapp.NewGetTodoUseCase)
	do.Provide(injector, todoapp.NewGetTodosUseCase)
	do.Provide(injector, todoapp.NewUpdateTodoUseCase)
	do.Provide(injector, todoapp.NewStartTodoUseCase)
	do.Provide(injector, todoapp.NewCompleteTodoUseCase)
	do.Provide(injector, todoapp.NewDeleteTodoUseCase)

	// Handlers
	do.Provide(injector, todohandler.NewTodoServiceHandler)

	return injector
}
```

### 2. Unit of Work Pattern

Transaction boundaries are controlled by the application layer via `uow.TransactionRunner`. The Ent implementation (`internal/infrastructure/ent/db/tx.go`) starts a transaction, attaches it to `context.Context`, rolls back automatically on error, and commits on success:

```go
err = u.txRunner.RunInTx(ctx, func(ctx context.Context) error {
	// Multiple repository operations within a single transaction
	return nil
})
```

### 3. Repository Pattern

The repository pattern separates persistence contracts from storage details, keeping the domain layer independent of Ent and SQLite and making use cases straightforward to unit test with mocks:

```go
// Domain layer defines the interface
type TodoRepository interface {
	Create(ctx context.Context, todo *Todo) error
	// ... other methods
}

// Infrastructure layer provides the implementation
type todoRepository struct{}
```

### 4. Domain Error Translation & Composed Handlers

Domain errors (`NotFoundError`, `ValidationError`, `StateError`) are defined in `internal/domain/todo/errors.go` and translated into Connect error codes (`CodeNotFound`, `CodeInvalidArgument`, `CodeFailedPrecondition`) in `internal/api/grpc/handler/todohandler/errors.go` using `errors.As`. In addition, each RPC is implemented in its own small handler struct and combined via struct embedding in `todoServiceHandler`, keeping handler files focused and easy to navigate.

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
