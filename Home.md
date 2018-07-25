- currrent GFF3 toolkit python package upload process
  - `python setup.py sdist`
  - `twine upload --repository-url https://test.pypi.org/legacy/ dist/*`
  - `pip install --index-url https://test.pypi.org/simple/ gff3tool`

- PyPI markdown support (seems to only work in Linux)
```
setuptools >= 38.6.0
wheel >= 0.31.0
twine >= 1.11.0
```