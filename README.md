# simplebank

An HTTP API for a simple bank, written in Go. Users sign up, log in, open accounts in different currencies and transfer money between accounts. A transfer runs in a single PostgreSQL transaction that creates the transfer record and two entries and updates the balances of both accounts.

## Stack

- Go 1.23, [Gin](https://github.com/gin-gonic/gin)
- PostgreSQL 17 with the [pgx/v5](https://github.com/jackc/pgx) driver
- [sqlc](https://sqlc.dev) to generate Go code from SQL queries
- [golang-migrate](https://github.com/golang-migrate/migrate) for migrations
- PASETO v2 access tokens (a JWT implementation also lives in `token/`)
- bcrypt for password hashing
- [viper](https://github.com/spf13/viper) for configuration
- gomock and testify for tests
- GitHub Actions runs migrations and tests on every push and pull request to `main`

## Layout

```
api/            HTTP handlers, routes, auth middleware
db/migration/   SQL migrations
db/query/       SQL queries for sqlc
db/sqlc/        generated code and the Store with the transfer transaction
db/mock/        Store mock for API tests
token/          token creation and verification (PASETO, JWT)
util/           config, password hashing, random data generators
proto/          protobuf definitions for users
```

## Running with Docker Compose

```sh
docker compose up --build
```

This starts PostgreSQL on `5432` and the API on `8080`. `starter.sh` applies migrations before the app starts.

## Running locally

You need Go 1.23+, Docker and [golang-migrate](https://github.com/golang-migrate/migrate).

```sh
docker network create bank-network   # once; make postgres uses it
make postgres     # mydb container with PostgreSQL
make createdbs    # simple_bank database
make migrate-up
make server       # API on :8080
```

## Configuration

Settings are read from `app.env`. Environment variables with the same names override them.

| Variable | Purpose |
|---|---|
| `DB_SOURCE` | PostgreSQL connection string |
| `SERVER_ADDRESS` | address the server listens on |
| `TOKEN_KEY` | symmetric token key, 32 characters |
| `ACCESS_TOKEN_DURATION` | access token lifetime, e.g. `15m` |

The values in `app.env` are for development. Replace the token key and database password before running it anywhere else.

## API

Every endpoint except sign-up and login requires an `Authorization: Bearer <token>` header.

| Method | Path | Description |
|---|---|---|
| `POST` | `/users` | sign up: `username`, `password` (6+ characters), `full_name`, `email` |
| `POST` | `/users/login` | log in, returns `access_token` |
| `POST` | `/accounts` | open an account: `currency` |
| `GET` | `/accounts/:id` | get an account by id |
| `GET` | `/accounts?page_id=1&page_size=5` | list the current user's accounts, `page_size` from 5 to 10 |
| `POST` | `/transfers` | transfer: `from_account_id`, `to_account_id`, `amount`, `currency` |

Supported currencies are `TNG`, `RUB` and `SOM`. A user can have one account per currency. You can only transfer from your own account, and both accounts must be in the currency given in the request.

Example:

```sh
curl -X POST localhost:8080/users \
  -H 'Content-Type: application/json' \
  -d '{"username":"alice","password":"secret1","full_name":"Alice","email":"alice@example.com"}'

TOKEN=$(curl -s -X POST localhost:8080/users/login \
  -H 'Content-Type: application/json' \
  -d '{"username":"alice","password":"secret1"}' | jq -r .access_token)

curl -X POST localhost:8080/accounts \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"currency":"TNG"}'
```

## Tests

The tests in `db/sqlc` hit a real database, so start PostgreSQL and apply migrations first.

```sh
make test
```

## Make targets

| Target | Description |
|---|---|
| `make postgres` | start the PostgreSQL container |
| `make createdbs` / `make dropdb` | create / drop the `simple_bank` database |
| `make migrate-up` / `make migrate-down` | apply / roll back all migrations |
| `make migrate-up1` / `make migrate-down1` | apply / roll back one migration |
| `make sqlc` | regenerate code from `db/query` |
| `make mock` | regenerate `db/mock/store.go` |
| `make test` | run tests |
| `make server` | start the server |
