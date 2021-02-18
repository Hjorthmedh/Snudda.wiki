Once the packaging branch is merged in, you will be able to easily distribute snudda through packages.

## Building a wheel

```
git clone git@github.com:Hjorthmedh/Snudda
cd Snudda
python3 setup.py bdist_wheel
```

This should provide you with a `.whl` file in the `dist` folder. You can install that on your own computer using

```
pip3 install dist/<distribution-file.whl>
```

To upload it to PyPI, use `twine`

```
twine upload dist/<distribution-file.whl>
```


Bonus tip:

To upgrade all packages in python:

```
pip3 list --outdated --format=freeze | grep -v '^\-e' | cut -d = -f 1  | xargs -n1 pip3 install -U
```