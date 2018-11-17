```
bazel clean --expunge
git clean -df
```

```
./configure
```

```
bazel build --config=opt //tensorflow/tools/pip_package:build_pip_package \
--verbose_failures
```