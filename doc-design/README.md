This document can be compiled using

```
make html
```
or
```
make latex
```

The compilation requires [uv](https://docs.astral.sh/uv/) for managing Python
dependencies (`pyproject.toml` and `uv.lock`). Install `uv` following
https://docs.astral.sh/uv/getting-started/installation/:

```
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Then run `make html` or `make latex`.

UML graphics are drawn using https://pypi.org/project/sphinxcontrib-plantuml/

plantuml requires graphviz, which can be installed on macOS using

```
brew install graphviz
```
and on Linux using
```
sudo apt-get install graphviz
```
