# Go DDD & オニオンアーキテクチャ 実装例とテクニック

[![Go Version](https://img.shields.io/badge/go-1.24.3-blue.svg)](https://golang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/iktakahiro/oniongo)

[English](README.md) | 日本語

Connect-Go、Ent、SQLite を用い、ドメイン駆動設計（DDD）とオニオンアーキテクチャによって保守性・テスト性の高いバックエンドを構築するための Go 製 Todo RPC サンプルアプリケーションです。

> **注意:** このリポジトリは、Go アプリケーションで DDD およびオニオンアーキテクチャを実装する方法を示すためのサンプルです。本番環境向けのシステム構築に参考にされる場合は、デプロイ前に認証・認可や適切なセキュリティ対策を必ず実装してください。

他言語での実装例も公開しています。

* Python 実装版: [dddpy](https://github.com/iktakahiro/dddpy)
* Rust 実装版: [dddrs](https://github.com/iktakahiro/dddrs)

## 対象読者

* Go でドメイン駆動設計（DDD）とオニオンアーキテクチャを実践する際の具体的なリファレンスを探している開発者
* コアとなるビジネスロジックを、通信プロトコル（gRPC / Connect-Go）や永続化技術（Ent / SQLite）から分離する設計パターンを学びたい方
* Go における依存性注入（`samber/do`）、トランザクション境界の管理（Unit of Work パターン）、モックを用いたユニットテスト（`mockery`）、API の E2E テスト（`runn`）の実装例を知りたい方

## 技術スタック

| カテゴリ | 技術 | 役割 |
| :--- | :--- | :--- |
| RPC フレームワーク | **gRPC & Connect-Go** | HTTP/2（`h2c`）上で gRPC・gRPC-Web・Connect プロトコルに対応する RPC サーバー |
| ORM | **Ent** | スキーマ定義から型安全なコードを生成する Go 用 ORM |
| データベース | **SQLite** | ローカル開発向けの軽量な組み込みデータベース（`go-sqlite3`） |
| スキーマ・コード生成 | **Buf** | Protocol Buffers の管理、リンティング、破壊的変更検出、コード生成 |
| 依存性注入 | **samber/do** | レイヤー間の依存関係を組み立てる軽量 DI コンテナ |
| マイグレーション | **Atlas** | Ent スキーマから SQL マイグレーションを生成・適用するマイグレーションツール |

## アーキテクチャ

このリポジトリは **オニオンアーキテクチャ** に基づき、コードを 4 つの層に分けて構成しています。ビジネスルールをフレームワークや通信方式、データベースといった外部の関心事から独立させることが目的です。

### 依存の方向

依存関係はすべて、中心にある **ドメイン層へ向かう一方向（内向き）** に保たれます。内側の層がインターフェースを定義し、外側の層がその具体的な実装を提供します。

```text
┌───────────────────────────┐       ┌────────────────────────────────────────┐
│   プレゼンテーション層    │       │         インフラストラクチャ層         │
│    (internal/api/grpc)    │       │  (internal/infrastructure/ent, sqlite) │
└─────────────┬─────────────┘       └───────────────────┬────────────────────┘
              │ ユースケースを呼び出し                  │ リポジトリおよび
              │ ドメイン型・エラーを変換                │ TransactionRunner を実装
              ▼                                         ▼
        ┌────────────────────────────────────────────────────────┐
        │       アプリケーション層 (internal/application)        │
        │    ユースケース (todoapp) と Unit of Work IF (uow)     │
        └───────────────────────────┬────────────────────────────┘
                                    │ エンティティ・値オブジェクト・
                                    │ ドメインエラー・リポジトリ IF を利用
                                    ▼
        ┌────────────────────────────────────────────────────────┐
        │              ドメイン層 (internal/domain)              │
        │  エンティティ・値オブジェクト・エラー・リポジトリ IF   │
        └────────────────────────────────────────────────────────┘

  コンポジションルート: cmd/server/main.go および internal/infrastructure/di
```

* **ドメイン層**（`internal/domain`）: 他の内部レイヤーには一切依存しません。
* **アプリケーション層**（`internal/application`）: ドメイン層と自身の `uow` インターフェースのみに依存します。
* **プレゼンテーション層**（`internal/api/grpc`）: アプリケーション層のユースケースとドメイン層の型・エラーに依存し、Protocol Buffers メッセージと Go の型との変換を担います。
* **インフラストラクチャ層**（`internal/infrastructure`）: Ent ORM と SQLite を用い、ドメイン層（`todo.TodoRepository`）およびアプリケーション層（`uow.TransactionRunner`）のインターフェースを実装します。
* **コンポジションルート**（`internal/infrastructure/di`、`cmd/server/main.go`）: `samber/do` を通じて各層の具象実装を結び付け、HTTP/2 サーバーを起動します。

### ディレクトリ構成

```text
.
├── cmd/
│   └── server/                      # エントリーポイント（HTTP/2 サーバー、CORS、gRPC リフレクション）
├── proto/
│   └── oniongo/v1/                  # Protocol Buffers 定義（todo.proto）
├── internal/
│   ├── domain/                      # ドメイン層
│   │   └── todo/                    # エンティティ、値オブジェクト、ドメインエラー、リポジトリ IF
│   ├── application/                 # アプリケーション層
│   │   ├── todoapp/                 # ユースケース（Create, Get, GetAll, Update, Start, Complete, Delete）
│   │   └── uow/                     # Unit of Work インターフェース（TransactionRunner）
│   ├── infrastructure/              # インフラストラクチャ層
│   │   ├── ent/                     # Ent ORM 関連
│   │   │   ├── db/                  # SQLite クライアント管理および Ent 版 TransactionRunner
│   │   │   ├── entgen/              # Ent による自動生成コード
│   │   │   ├── repository/todorepo/ # TodoRepository の実装
│   │   │   └── schema/              # Ent スキーマ定義
│   │   ├── sqlite/migrations/       # Atlas の SQL マイグレーションファイル
│   │   └── di/                      # 依存性注入コンテナの設定（samber/do）
│   ├── api/                         # プレゼンテーション層
│   │   └── grpc/
│   │       ├── gen/                 # Buf により生成された protobuf / Connect-Go コード
│   │       ├── handler/todohandler/ # Connect-Go ハンドラー、マッパー、エラー変換
│   │       └── middleware/          # Unary RPC ロギング用インターセプター
│   └── mocks/                       # mockery により生成されたテスト用モック
├── e2e/                             # E2E テストシナリオ（runn）
└── db/                              # ローカル開発用 SQLite データベースファイル（dev.db）
```

### ドメイン層

ドメイン層はコアとなるビジネスロジックと不変条件を担い、外部のフレームワークやデータベースから完全に独立しています。このリポジトリでは次の要素で構成されています。

1. **エンティティ**: アイデンティティと振る舞いを持つコアビジネスオブジェクト（`todo.go`）
2. **値オブジェクト**: 識別子や状態を型安全に表現するオブジェクト（`todo_id.go`、`todo_status.go`）
3. **ドメインエラー**: ビジネスルール違反を型として表現するエラー（`errors.go` の `NotFoundError`、`ValidationError`、`StateError`）
4. **リポジトリインターフェース**: データ永続化の契約（`todo_repository.go`）

#### 1. エンティティ

`Todo` エンティティは Todo 項目を表現し、タイトルの必須チェックや不正な状態遷移の防止といった不変条件を自身で保証します。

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

`Todo` エンティティの主な特徴は次のとおりです。

* フィールドを非公開とし、ビジネスルールと不変条件をカプセル化している
* 状態遷移（`Start()`、`Complete()`）や更新（`SetTitle()`、`SetBody()`）をドメインメソッドとして提供している
* バリデーションや状態チェックにより、`ValidationError` や `StateError` といった型付きエラーで整合性を維持している
* 型安全性を高めるために値オブジェクト（`TodoID`、`TodoStatus`）を利用している

#### 2. 値オブジェクト

値オブジェクトにより型安全性を高め、パース処理や文字列表現との相互変換ロジックをカプセル化しています。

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

#### 3. リポジトリインターフェース

リポジトリインターフェースは、特定のデータベース技術に依存せずに永続化の契約のみを定義します。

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

### アプリケーション層

アプリケーション層は、ドメインオブジェクトを組み合わせてアプリケーション固有のユースケースを実現します。次の要素で構成されています。

1. **ユースケース実装**: 操作ごとに分割されたアプリケーションサービス（`internal/application/todoapp`）
2. **トランザクション管理**: トランザクション境界を抽象化する `uow.TransactionRunner` インターフェース（`internal/application/uow`）
3. **エラーハンドリング**: プレゼンテーション層で適切な RPC ステータスコードへ変換できるよう、ドメインエラーを保持したまま返却

#### 1. ユースケース実装

各ユースケースは、単一の `Execute` メソッドを持つインターフェースと構造体として実装しています。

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

ユースケースの主な特徴は次のとおりです。

* 1 ユースケース 1 責務の単一責任原則に沿った構成
* Unit of Work パターンによる簡潔なトランザクション管理
* インターフェース（`TodoRepository`、`TransactionRunner`）のみに依存するため、モックを用いたユニットテストが容易
* コンストラクタ内で `samber/do` を介して依存関係を解決

#### 2. トランザクション管理

アプリケーション層は、データベースドライバーや ORM の詳細を知ることなくトランザクションを扱うための `TransactionRunner` インターフェースを定義しています。

```go
// TransactionRunner is the interface for running operations within a transaction.
type TransactionRunner interface {
	RunInTx(ctx context.Context, fn func(ctx context.Context) error) error
}
```

### インフラストラクチャ層

インフラストラクチャ層は、内側の層で定義されたインターフェースの具体的な実装と、技術スタック固有の処理を担います。次の要素で構成されています。

1. **リポジトリ実装**: Ent ORM を用いた `TodoRepository` の実装（`internal/infrastructure/ent/repository/todorepo`）
2. **データベーススキーマ**: Ent のスキーマ定義（`internal/infrastructure/ent/schema`）
3. **DB クライアントとトランザクション管理**: SQLite 接続管理および Ent による `uow.TransactionRunner` の実装（`internal/infrastructure/ent/db`）
4. **データベースマイグレーション**: Atlas で管理する SQLite 用マイグレーションファイル（`internal/infrastructure/sqlite/migrations`）
5. **依存性注入**: `samber/do` による DI コンテナの組み立て（`internal/infrastructure/di`）

#### 1. リポジトリ実装

`todoRepository` は、`context.Context` から取得した Ent トランザクションを使って `todo.TodoRepository` を実装します。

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

ドメイン層のリポジトリインターフェースとは異なり、インフラストラクチャ層の実装では特定の技術（このサンプルでは Ent ORM と SQLite）に固有の詳細を扱うことができます。

#### 2. データマッピング

インフラストラクチャ層では、再構築用関数を用いて Ent のモデルとドメインエンティティ間の変換を行います。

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

### プレゼンテーション層

プレゼンテーション層は、gRPC / Connect-Go 経由のリクエストとレスポンスを処理します。次の要素で構成されています。

1. **RPC ハンドラー**: 各 RPC ごとに分割したハンドラー構造体を `todoServiceHandler` に合成（`internal/api/grpc/handler/todohandler`）
2. **生成コード**: Buf によって生成された Protocol Buffers 型および Connect-Go スタブ（`internal/api/grpc/gen`）
3. **入力バリデーション**: `todo.proto` 上の `buf.validate` による制約定義に加え、実行時はハンドラーでの UUID パースおよびドメイン層の `ValidationError` によって入力を検証
4. **エラーハンドリング**: `toConnectError`（`errors.go`）でドメインエラーを Connect のエラーコードへ変換
5. **ミドルウェア**: RPC の実行ログ・処理時間を記録するロギングインターセプターなどの横断的関心事（`internal/api/grpc/middleware/logging_interceptor.go`）

#### 1. RPC ハンドラー

各 RPC のハンドラーは `internal/api/grpc/handler/todohandler/` 配下にファイル単位で整理されており、リクエストの変換、ユースケースの実行、エラーの変換を担当します。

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

#### 2. Protocol Buffers 定義

API のインターフェースは、`buf.validate` のアノテーションを添えて `proto/oniongo/v1/todo.proto` に定義しています。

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

## セットアップと起動

### 前提条件

* **Go 1.24.3** および `CGO_ENABLED=1`（`github.com/mattn/go-sqlite3` のビルドに必要です）
* **Atlas**（`make migrate-up` / `make migrate-diff` の実行に必要です。`.mise.toml` では `0.33.0` を指定しています）
* **grpcurl**（任意。後述のサンプル gRPC リクエストを試す場合に使用します）
* **runn**（任意。E2E テストを実行する場合に使用します）

> **補足:** `mise` をご利用の場合、`.mise.toml` によって Go `1.24.3`、Atlas `0.33.0`、`CGO_ENABLED=1` が自動的に設定されます。

### セットアップ手順

1. リポジトリをクローンし、プロジェクトディレクトリへ移動します。

2. Go の開発・コード生成ツール（`golangci-lint`、`mockery`、`buf`、`protoc-gen-go`、`protoc-gen-connect-go`）をインストールします。

```bash
make install
```

3. 各種コード（Protocol Buffers、Ent ORM、テスト用モック）を生成します。

```bash
make buf-generate
make ent-generate
make mockgen
```

4. `db/dev.db` にデータベースマイグレーションを適用します。

```bash
make migrate-up
```

5. サーバーを起動します。

```bash
make server
```

サーバーはデフォルトでポート `8080`（`localhost:8080`）で待ち受けます。なお、起動時には Ent によるスキーママイグレーション（`db.Migrate()`）も実行されます。ポートを変更したい場合は、`PORT` 環境変数を指定してください。

```bash
PORT=9090 make server
```

## API リクエスト例

サーバーは HTTP/2（`h2c`）上で gRPC Server Reflection（`v1` および `v1alpha`）を有効にしているため、`.proto` ファイルを指定せずに `grpcurl` からそのまま呼び出せます。また、Connect-Go の仕様により、同じエンドポイントに対して HTTP/JSON の `POST` リクエストを送ることもできます（`e2e/` 配下の E2E テストで使用しています）。

> **補足:** `id` を指定するリクエスト例では、`550e8400-e29b-41d4-a716-446655440000` を `GetTodos` のレスポンスで取得した実際の UUID に置き換えて実行してください。

* 新しい Todo を作成する:

```bash
grpcurl -plaintext -d '{
  "title": "DDD アーキテクチャの実装",
  "body": "DDD原則を使用したサンプルアプリケーションの作成"
}' localhost:8080 oniongo.v1.TodoService/CreateTodo
```

* すべての Todo を取得する:

```bash
grpcurl -plaintext -d '{}' localhost:8080 oniongo.v1.TodoService/GetTodos
```

* 指定した ID の Todo を取得する:

```bash
grpcurl -plaintext -d '{
  "id": "550e8400-e29b-41d4-a716-446655440000"
}' localhost:8080 oniongo.v1.TodoService/GetTodo
```

* Todo を更新する:

```bash
grpcurl -plaintext -d '{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "title": "DDD アーキテクチャの改善",
  "body": "サンプルアプリケーションの内容を更新"
}' localhost:8080 oniongo.v1.TodoService/UpdateTodo
```

* Todo を開始する（ステータスを進行中に変更）:

```bash
grpcurl -plaintext -d '{
  "id": "550e8400-e29b-41d4-a716-446655440000"
}' localhost:8080 oniongo.v1.TodoService/StartTodo
```

* Todo を完了する:

```bash
grpcurl -plaintext -d '{
  "id": "550e8400-e29b-41d4-a716-446655440000"
}' localhost:8080 oniongo.v1.TodoService/CompleteTodo
```

* Todo を削除する:

```bash
grpcurl -plaintext -d '{
  "id": "550e8400-e29b-41d4-a716-446655440000"
}' localhost:8080 oniongo.v1.TodoService/DeleteTodo
```

## 開発ガイド

### コード生成

`Makefile` に用意されている各種コード生成コマンドを利用できます。

```bash
# Protocol Buffers および Connect-Go のコードを生成
make buf-generate

# Ent ORM のコードを生成
make ent-generate

# 新しい Ent スキーマを作成（例: name=Label。既存のスキーマ名は指定できません）
make ent-new name=Label

# テスト用のモックを生成
make mockgen
```

### データベースマイグレーション

Atlas のマイグレーションファイルは `internal/infrastructure/sqlite/migrations/` で管理しています。

```bash
# Ent スキーマとの差分から新しいマイグレーションを生成
make migrate-diff name=add_new_field

# 未適用のマイグレーションを db/dev.db に適用
make migrate-up
```

### テストの実行

#### ユニットテスト

リポジトリ全体のユニットテストを実行します（`go test -v ./...`）。

```bash
make test
```

特定のパッケージのみを対象にテストを実行することもできます。

```bash
go test -v ./internal/domain/todo/...
go test -v ./internal/application/todoapp/...
go test -v ./internal/api/grpc/handler/todohandler/...
```

#### E2E テスト

API の E2E テストには [runn](https://github.com/k1LoW/runn) を使用しています。テストシナリオは YAML 形式で記述されており、起動中のサーバーに対して Connect の HTTP/JSON エンドポイント経由で実行されます。

はじめに、別ターミナルでサーバーを起動しておきます。

```bash
make server
```

次に、E2E テストを実行します。

```bash
# すべての E2E テストを実行
make e2e-test

# 詳細なログ付きで実行
make e2e-test-verbose
```

E2E テストのシナリオファイルは `e2e/` ディレクトリに配置されています。

* `create_todo.yaml`: Todo の作成と後処理（削除）のテスト
* `get_todos.yaml`: 全 Todo 一覧取得のテスト
* `todo_lifecycle.yaml`: Todo の一連のライフサイクル（作成・取得・開始・更新・完了・削除）のテスト
* `validation_test.yaml`: 空タイトル、不正な UUID、存在しない Todo に対するエラーレスポンスのテスト

E2E テストシナリオの例（`e2e/create_todo.yaml` より抜粋）:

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

### コード品質

このプロジェクトでは、コード品質を保つために次のツールを設定しています。

* **golangci-lint**（`.golangci.toml`）: Go の静的解析（`errcheck`、`errorlint`、`govet`、`ineffassign`、`staticcheck`、`unused`）およびフォーマット（`gofmt`、`gofumpt`、`gci`、`golines`）
* **buf**（`buf.yaml`）: Protocol Buffers のリンティング（`STANDARD`）および破壊的変更の検出（`FILE`）
* **mockery**（`.mockery.yml`）: ドメイン層・アプリケーション層のインターフェースに対する `testify` モックの自動生成

```bash
# コードフォーマットを実行
make fmt

# リンターを実行
make lint
```

## 主要な設計パターン

### 1. 依存性注入（DI）

`samber/do` を使用し、すべての依存関係を単一のコンポジションルート（`internal/infrastructure/di/dependency_injection.go`）に集約することで、レイヤー間の疎結合を維持しています。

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

### 2. Unit of Work パターン

トランザクション境界は、アプリケーション層が定義する `uow.TransactionRunner` を通じて制御します。Ent による実装（`internal/infrastructure/ent/db/tx.go`）では、トランザクションを開始して `context.Context` に格納し、エラー発生時のロールバックと正常終了時のコミットを一括して管理しています。

```go
err = u.txRunner.RunInTx(ctx, func(ctx context.Context) error {
	// 単一トランザクション内での複数のリポジトリ操作
	return nil
})
```

### 3. リポジトリパターン

リポジトリパターンによって永続化の契約とデータストアの実装を分離しています。これにより、ドメイン層を Ent や SQLite から独立させるとともに、モックを使ったユースケースのユニットテストを容易にしています。

```go
// ドメイン層がインターフェースを定義
type TodoRepository interface {
	Create(ctx context.Context, todo *Todo) error
	// ... その他のメソッド
}

// インフラストラクチャ層が実装を提供
type todoRepository struct{}
```

### 4. ドメインエラーの変換とハンドラーの合成

ドメイン固有のエラー（`NotFoundError`、`ValidationError`、`StateError`）を `internal/domain/todo/errors.go` に定義し、`internal/api/grpc/handler/todohandler/errors.go` で `errors.As` を使って Connect のエラーコード（`CodeNotFound`、`CodeInvalidArgument`、`CodeFailedPrecondition`）へ変換しています。また、RPC ごとに小さなハンドラー構造体へ分割し、`todoServiceHandler` で埋め込み（コンポジション）によって合成することで、各ファイルの責務を見通しよく保っています。

## ライセンス

このプロジェクトは MIT ライセンスの下で公開されています。詳細は [LICENSE](LICENSE) ファイルをご覧ください。
