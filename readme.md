### Build and run the pybind11 module

Use `pyenv` to select the correct Python version. Create and activate a virtual environment before building, because the compiled `.so` module must match the Python interpreter used at import time.

```sh
pyenv shell 3.14.3
python -m venv venv
source venv/bin/activate
```

> Important: activate before building `.so` files.
> Only the correct Python version can import the compiled extension.
```sh
cmake --preset example
cmake --build build
```

Run Python and import the built extension module from the build directory.
```python
>>> from build.example import add
>>> add(1,2)
```
