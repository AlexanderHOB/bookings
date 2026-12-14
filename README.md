# Bookings and Reservations

![Go](https://img.shields.io/badge/Go-1.16-00ADD8?logo=go&logoColor=white)
![chi](https://img.shields.io/badge/router-chi%20v5-blue)
![Status](https://img.shields.io/badge/status-early%20stage-lightgrey)

A server-rendered web application in Go, built as the foundation for a hotel bookings and reservations site.

The project is at an early stage: it sets up the HTTP server, routing, middleware, sessions, CSRF protection and a template rendering layer. Booking and reservation features are not implemented yet.

## Features

- Server-side rendered pages with Go `html/template`, using a shared base layout (`*.layout.html`) and page templates (`*.page.html`)
- Template cache built at startup, with a config flag (`UseCache`) to re-parse templates on every request during development
- Session management with SCS: 24-hour cookie sessions, `SameSite=Lax`, `Secure` tied to the production flag
- CSRF protection on all requests through nosurf middleware
- Panic recovery and request logging middleware
- Static file serving under `/static/` (hotel images in JPG and WebP)
- Routes: `GET /` (home) and `GET /about` (reads a value stored in the session by the home page)

## Project structure

```
cmd/web/            Entry point: server setup, routes, middleware
pkg/config/         Application-wide config (template cache, session, production flag)
pkg/handlers/       HTTP handlers, using the repository pattern to receive the app config
pkg/models/         TemplateData passed from handlers to templates
pkg/render/         Template cache creation and rendering
templates/          Base layout and page templates
static/images/      Static assets
```

Dependencies flow one way: `main` builds an `AppConfig` and injects it into the `handlers` repository and the `render` package, so handlers stay free of global setup code.

## Tech stack

| Concern | Library |
|---|---|
| Language | Go 1.16 (module `github.com/AlexanderHOB/bookings`) |
| Router and middleware | [go-chi/chi v5](https://github.com/go-chi/chi) |
| Sessions | [alexedwards/scs v2](https://github.com/alexedwards/scs) |
| CSRF protection | [justinas/nosurf](https://github.com/justinas/nosurf) |
| Templates | Go standard library `html/template` |

## Getting started

### Prerequisites

- Go 1.16 or newer

### Run

Template and static file paths are relative to `cmd/web`, so start the server from that directory:

```bash
git clone https://github.com/AlexanderHOB/bookings.git
cd bookings/cmd/web
go run .
```

The server listens on `http://localhost:8080`.

### Build

```bash
go build ./...
```

### Configuration

There are no environment variables or command-line flags. The port (`:8080`) and the `InProduction` flag (which controls secure cookies) are set in `cmd/web/main.go`.

### Tests

The repository has no automated tests yet.
