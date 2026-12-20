# Duco Minimal Python Miner

## Project Overview

`duco.py` is a small, single-process Python client for the Duino-Coin mining protocol. It attempts to discover a pool through HTTP, opens a TCP connection, requests LOW-difficulty jobs, searches for a matching SHA-1 nonce, reports the estimated hash rate, and submits the result to the pool.

The repository contains one Python script and its license. It has no third-party dependencies or package manifest.

## Features

- Dynamic pool-discovery attempt
- TCP connection to a Duino-Coin pool
- DUCO-S1-style SHA-1 nonce search
- Estimated hash-rate calculation
- Pool handling for `GOOD` and rejected shares
- Automatic reconnect and retry loops
- Standard-library-only implementation

## Repository File

| File | Purpose |
| --- | --- |
| `duco.py` | Pool discovery, mining loop, and result reporting |
| `LICENSE` | Project license |
| `.gitattributes` | Git attributes configuration |

## Requirements

- Python 3.8 or newer
- Internet access
- A valid Duino-Coin username
- A pool-discovery endpoint that returns JSON containing `ip` and `port`

Standard-library modules used:

```text
socket, hashlib, urllib.request, json, time
```

## Installation

```bash
git clone https://github.com/kozmonot20/duco-minnig.git
cd duco-minnig
python3 duco.py
```

For an isolated environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
python duco.py
```

On Windows:

```powershell
.venv\Scripts\Activate.ps1
python duco.py
```

## Configuration

Edit the configuration constants near the top of `duco.py`:

```python
USERNAME = "YOUR_DUINO_COIN_USERNAME"
MINER_NAME = "YOUR_MINER_NAME"
```

The pool-discovery function currently reads JSON from `https://duinocoin.com` and expects `ip` and `port` keys. Verify that this endpoint still provides that response before running the script. Replace it with the currently documented pool-discovery API if necessary.

## Running

```bash
python3 duco.py
```

The script prints the discovered pool address, server version, accepted shares, and rejected shares. Stop it with `Ctrl+C`.

## How It Works

1. `get_mining_pool()` requests pool connection details.
2. `start_mining()` opens a socket and connects to the returned IP and port.
3. The pool provides a previous hash, expected hash, and difficulty.
4. The script increments a nonce and calculates `SHA1(previous_hash + nonce)`.
5. The first matching nonce is submitted in the Duino-Coin result format.
6. `GOOD` indicates an accepted share; other responses are printed as errors.
7. Network errors trigger a retry after five seconds.

## Hardware and Legal Disclaimer

Continuous mining loads the CPU and can cause overheating, accelerated battery wear, fan failure, or high electricity usage. The script does not enforce temperature limits or guarantee uptime. Use a supervised device with adequate cooling and stop immediately if temperatures or battery health deteriorate.

Mining rewards are not guaranteed and may be uneconomical. Use this software only with your own account and where cryptocurrency mining is allowed. The author and contributors are not responsible for hardware damage, network restrictions, account issues, or financial loss.
