# Contemporary Circus Organizer · ARA 4781

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4781/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4781/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Contemporary Circus Organizer logo">

**contemporary circus organizer with cards, collections, records and shared responsibilities.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

contemporary circus organizer with cards, collections, records and shared responsibilities. The demo is offline and deterministic: same input, same output, every time.

- Everything on its hook: label props, costumes and cue sheets once, and setup stops eating the first half hour of rehearsal.
- Circus is risk made readable: train progressions, check rigging with qualified people, and never let applause talk you into a trick you have not landed tired.
- Progress is information, not pressure: a slower rehearsal week is data for the plan, and rest and warm-up come before speed to the premiere.
- Everything stays on this device: export a local JSON backup you control; nothing about your productions or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:47810> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Items to organize (circus acts)** = `48.0`
- **Already organized** = `12.0`
- **Organized per week** = `2.0`
- **Weeks available** = `7.0`

Outputs:

- **Still to organize**: `36.0`
- **Needed per week**: `5.14`
- **Projected organized**: `26.0`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara4781 demo
Contemporary Circus Organizer
{"agent": "ara4781", "name": "Contemporary Circus Organizer", "inputs": [48.0, 12.0, 2.0, 7.0], "result": [36.0, 5.14, 26.0, 25.0]}
$ ./bin/ara4781 calculate 48.0 12.0 2.0 7.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara4781","port":47810}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your stage data never leaves this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device. Protected plays and texts appear only as short excerpts with credit; check performance rights before staging any work that is not yours. Circus is risk made readable: train progressions, check rigging with qualified people, and never let applause talk you into a trick you have not landed tired.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (47xx · Theatre, Stage & Performance).
