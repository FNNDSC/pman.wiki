Welcome to the pman wiki!


### Release process notes

#### Update package version

* README.rst
* setup.py

```
# push to github
$> git commit -am "v0.9"
$> git push origin master
```

#### Check README.rst syntax
(rstcheck can be installed through pip)
```
$> rstcheck README.rst
```

#### Publish to Pypi
(twine can be installed through pip)
```
$> python setup.py sdist
$> twine upload dist/pman-0.9.tar.gz
```

#### Tag Github version
```
$> git tag 0.9
$> git push origin --tags
```