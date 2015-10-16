This is how you distribute this Python package on PyPI.

More info: http://peterdowns.com/posts/first-time-with-pypi.html

Also: https://hynek.me/articles/sharing-your-labor-of-love-pypi-quick-and-dirty/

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

    python setup.py sdist
    twine upload -r testpypi dist/restgate-0.0.4.tar.gz

## Live

    python setup.py register -r pypi
    python setup.py sdist upload -r pypi

