# go-api

A small JSON HTTP API built with the Go standard library.

## Setup

```bash
git clone git@github.com:namansahu2606/go-api.git
cd go-api
go run .
```

The server listens on port 8080.

## Endpoints

| Method | Path | Response |
|---|---|---|
| GET | `/ping` | `{"message":"pong"}` |
| POST | `/echo` | the JSON body it receives |

```bash
curl localhost:8080/ping
curl -X POST -d '{"message":"hello"}' localhost:8080/echo
```

Invalid JSON returns `400` with an error message, bodies over 1 MB return `413`, and a wrong method returns `405`.

Every request is logged with its method, path and duration.

## Check

```bash
go vet ./...
```
