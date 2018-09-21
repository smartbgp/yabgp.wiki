# Release Steps

## 1. Change Version Number

change version number in yabgp/__init__.py, git add/commit/push

```python
version_info = (0, 8, 0)
version = '.'.join(map(str, version_info))
```

## 2. Create release on GitHub Page

https://github.com/smartbgp/yabgp/releases

## 3. Upload new release to pypi

1. go to the latest master branch
2. run python setup.py sdist
3. pip install twine
4. twine upload dist/yabgp-x.x.x.tar.gz 