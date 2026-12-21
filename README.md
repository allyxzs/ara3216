# Weaving Batch Estimator · ARA 3216

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Estimates yield, losses and material per finished piece in a weaving batch.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Estimates yield, losses and material per finished piece in a weaving batch. The demo is offline and deterministic: same input, same output, every time.

- A batch hides its losses until the end; price them in from the start.
- Track the real loss rate for three batches, then trust your number.
- Material per piece is the figure that decides whether a price works.
- Seconds and samples are not waste if you plan a use for them.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:32160> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Material in batch (skeins)** = `10.0`
- **Finished pieces per unit** = `120.0`
- **Loss rate (%)** = `10.0`
- **Price per unit of wool yarn** = `18.0`

Outputs:

- **Finished pieces**: `1080.0`
- **Material per piece**: `0.01`
- **Material cost per piece**: `0.17`
- **Pieces lost to waste**: `120.0`

```console
$ ./bin/ara3216 demo
Weaving Batch Estimator
{"agent": "ara3216", "name": "Weaving Batch Estimator", "inputs": [10.0, 120.0, 10.0, 18.0], "result": [1080.0, 0.01, 0.17, 120.0]}
$ ./bin/ara3216 calculate 10.0 120.0 10.0 18.0 3
```

![Headline figure by variant](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3216","port":32160}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your numbers never leave this machine.

## Honest limits

This is a planning aid, not a substitute for bench experience: yields, waste and prices are your inputs, and real material varies. Check critical figures against a test piece before committing expensive stock. Currency is unitless — use your own.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math, variant factor, validation, trilingual page, linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (32xx · Crafts, Tools & Manual Making).
