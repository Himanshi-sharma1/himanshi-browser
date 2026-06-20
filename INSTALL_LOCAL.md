# Soul Browser - Installation Guide

## Install from Source (Recommended)

Since Soul Browser is not yet published to PyPI, install directly from the repository:

### Option 1: Install from GitHub URL
```bash
pip install git+https://github.com/Himanshi-sharma1/himanshi-browser.git
```

### Option 2: Install from cloned repo
```bash
git clone https://github.com/Himanshi-sharma1/himanshi-browser.git
cd himanshi-browser
pip install -e .
```

### With extras (optional features)
```bash
# From GitHub
pip install "git+https://github.com/Himanshi-sharma1/himanshi-browser.git#egg=himanshi-browser[all]"

# From local clone
pip install -e ".[all]"
pip install -e ".[geoip]"
pip install -e ".[web3]"
pip install -e ".[ai]"
```

## Verify Installation
```bash
python -c "from himanshi-browser import launch; print('SoulBrowser installed successfully!')"
```

## Quick Start
```python
from himanshi-browser import launch

browser = launch()
page = browser.new_page()
page.goto("https://example.com")
print(page.title())
browser.close()
```
