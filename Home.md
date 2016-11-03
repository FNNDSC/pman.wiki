Welcome to the pman wiki!


### Release process notes

#### Check README.rst syntax
```
rstcheck README.rst
```

#### Publish to Pypi
```
$> python setup.py sdist
$> twine upload dist/pman-0.9.tar.gz
```

#### Tag Github version
```
$> git tag 0.9
$> git push origin --tags
```