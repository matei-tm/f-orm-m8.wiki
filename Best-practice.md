# Best practice

## Checks before committing

```shell
dartfmt -w --fix src
```

## Committing 

All the commits must be prefixed with an issue number. For example for issue #14 do:

```shell
git commit -am "#14 Fix"
```

## Publishing

```shell
pub publish
```