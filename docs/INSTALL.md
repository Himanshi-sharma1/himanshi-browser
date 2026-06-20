# Soul Browser Installation Guide

## Quick Install

```bash
pip install himanshi-browser
```

## Platform-Specific Instructions

### Windows

**Using pip:**
```bash
pip install himanshi-browser
```

**Using pipx (recommended for CLI):**
```bash
pipx install himanshi-browser
```

### macOS

```bash
pip install himanshi-browser
# or with Homebrew Python
python3 -m pip install himanshi-browser
```

### Ubuntu/Debian

```bash
sudo apt update
sudo apt install python3-pip
pip3 install himanshi-browser
```

### Fedora

```bash
sudo dnf install python3-pip
pip3 install himanshi-browser
```

### Arch Linux

```bash
pip install himanshi-browser
```

### Kali Linux

```bash
pip3 install himanshi-browser
```

## From Source

```bash
git clone https://github.com/Himanshi-sharma1/himanshi-browser.git
cd himanshi-browser
pip install -e .
```

## Docker

```bash
docker pull himanshi-browser/himanshi-browser
docker run -it himanshi-browser/himanshi-browser
```

## Verify Installation

```bash
python -c "import himanshi-browser; print(himanshi-browser.__version__)"
```

## Dependencies

Soul Browser automatically installs required dependencies:
- playwright
- aiohttp
- cryptography
- And more...

## Troubleshooting

### Browser binary not found

```bash
python -m himanshi-browser install
```

### Permission errors on Linux

```bash
sudo chown -R $USER:$USER ~/.himanshi-browser
```
