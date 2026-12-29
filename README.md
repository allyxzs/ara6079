# City Work & Income Guide · ARA 6079

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6079/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6079/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="City Work & Income Guide logo">

**Guide to free qualification courses.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Guide to free qualification courses. The demo is offline and deterministic: same input, same output, every time.

- Compare by certificate, schedule and commute — a free course you cannot reach three nights a week is not free.
- Check who issues the certificate and whether employers in your area recognize it before enrolling.
- Progress is information, not pressure: a slower week is data for the plan, and real life sets the pace before any deadline.
- Everything stays on this device: export a local JSON backup you control; nothing about you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:60790> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Free courses to compare in the guide** = `45.0`
- **Already compared** = `15.0`
- **Courses compared per week** = `3.0`
- **Weeks of comparing** = `7.0`

Outputs:

- **Still to compare**: `30.0`
- **Needed per week**: `4.29`
- **Projected compared**: `36.0`
- **Progress so far (%)**: `33.33`

```console
$ ./bin/ara6079 demo
City Work & Income Guide
{"agent": "ara6079", "name": "City Work & Income Guide", "inputs": [45.0, 15.0, 3.0, 7.0], "result": [30.0, 4.29, 36.0, 33.33]}
$ ./bin/ara6079 calculate 45.0 15.0 3.0 7.0 1
```

![Headline figure by variant](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara6079","port":60790}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers. Unknown routes answer JSON 404, wrong methods on known routes JSON 405, invalid input JSON 400.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your data never leaves this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, and no income or job-search data leaves this device. It does not guarantee a job or income and is not personalized financial advice; figures are your own estimates. Check who issues the certificate and whether employers in your area recognize it before enrolling.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, variant factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (60xx · Neighborhood, City & Urban Life).
