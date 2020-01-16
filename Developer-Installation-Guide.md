When working with snudda we want to have an identical experience as our users, to encounter as many of the bugs they might encounter. But if we were to install the package ourselves, we'd have to inspect every code change and reinstall it.

To solve this you can use pip to install a git repository as an "editable" package. From the root of the git repo:

```
pip install -e .[dev]
```

This will install our package with all of the extra dependencies that a package developer might need such as the tools to generate our documentation or to test or format the code.