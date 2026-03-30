# HRTDC DAQ Software

## Quick Start

### 1. Install `run.py`

Copy `run.py` to `/usr/bin/` so it can be run from anywhere:

```bash
sudo cp run.py /usr/bin/run.py
sudo chmod +x /usr/bin/run.py
```

### 2. Set up the `daqmw` directory

Copy the `daqmw` directory to `/tmp/`:

```bash
cp -r daqmw /tmp/daqmw
```

This directory contains the DAQ-Middleware configuration files and log directories used at runtime:

- `rtc.conf` — RTC (RT-Component) configuration (CORBA nameserver address, log level, etc.)
- `log.*` — log directories for each DAQ component

### 3. Run

```bash
run.py [OPTIONS] [CONFIG_FILE]
```

Common options:

| Option | Description |
|--------|-------------|
| `-c`, `--console` | Console mode (default is HTTP mode) |
| `-l`, `--local` | Local boot mode (default is remote boot) |
| `-v`, `--verbose` | Enable verbose output |

Example:

```bash
run.py -l -c your_config.xml
```

> By default, logs are written to `/tmp/daqmw/`.
