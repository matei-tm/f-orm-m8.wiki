The CI pipeline

# Introduction

The CI pipeline is wired to Travis. The setup was completed using [mono_repo](https://pub.dartlang.org/packages/mono_repo) package

# Prerequisites

On the development machine verify if you followed the steps from [Prerequisites](Prerequisites)

# Project setup 

For each project inside the repo, a mono_pkg.yaml file must be placed inside the project folder.

1. Add mono_pkg.yaml to each package folder
2. Run mono_repo check from root folder

  ```shell
  mono_repo check
  ```
3. Run mono_repo travis from root_folder. 

  ```shell
  mono_repo travis
  ```

  The command will generate two files:
   
   - ./tool/travis.sh
   - .travis.yml 

4. Edit .travis.yml and add sudo

  ```yaml
  sudo: required
  ```

5. Add permission to travis

  ```bash
  git update-index --add --chmod=+x ./tool/travis.sh
  git commit -m "#14. Adding permisssion to travis script"
  ```