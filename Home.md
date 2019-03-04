Welcome to the flutter-orm-m8 wiki!

# Development environment

## Windows 10

### Configure PATH

```DOS
SET flutter_folder="D:\flutter"
SET PATH=%PATH%;%flutter_folder%\bin;%flutter_folder%\.pub-cache\bin;%flutter_folder%\bin\cache\dart-sdk\bin
```

# mono_repo package

1. Add mono_pkg.yaml to each package folder
2. Run mono_repo check from root folder

  ```shell
  mono_repo check
  ```
3. Run mono_repo travis from root_folder

  ```shell
  mono_repo travis
  ```
4. Edit .travis.yml and add sudo

  ```yaml
  sudo: required
  ```

5. Add permission to travis

  ```bash
  git update-index --add --chmod=+x ./tool/travis.sh
  git commit -m "#14. Adding permisssion to travis script"
  ```
## Checks before committing

```shell
dartfmt -w --fix src
```