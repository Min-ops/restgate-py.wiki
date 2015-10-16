This is how you distribute this Python package on PyPI.

More info: http://peterdowns.com/posts/first-time-with-pypi.html

`.pypirc`

```
[distutils] # this tells distutils what package indexes you can push to
index-servers =
  pypi
  testpypi

[pypi]
repository: https://pypi.python.org/pypi
username: pas256
password: {{your_password}}

[testpypi]
repository: https://testpypi.python.org/pypi
username: pas256
password: {{your_password}}
```

## Testing

    python setup.py register -r testpypi
    python setup.py sdist upload -r testpypi

## Live

    python setup.py register -r pypi
    python setup.py sdist upload -r pypi

