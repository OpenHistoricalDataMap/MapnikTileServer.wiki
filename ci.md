# C/I

## About

MapntikTileServer use Github.com Marketplace Apps to maintain the project. Every App is for
free for Open Source projects!

## Code Style

### Black

![https://github.com/ambv/black](https://img.shields.io/badge/code%20style-black-000000.svg)

[Black](https://github.com/ambv/black) is not integrated as a C/I, it's just a python code auto
formatter for the project. So if you like to contribute your code use black by `python black ./`!

To format any file in this file in black, use:

```bash
$ docker-compose -f local.yml run --rm django black ./
```

## Tests

### Travis

[![Build Status](https://travis-ci.com/OpenHistoricalDataMap/MapnikTileServer.svg?branch=master)](https://travis-ci.com/OpenHistoricalDataMap/MapnikTileServer)

For testing this project use [unit test](https://docs.pytest.org/en/latest/),
[django commands](https://docs.djangoproject.com/en/3.0/howto/custom-management-commands/) & Docker-Compose builds
[Travis](https://travis-ci.com/).

Travis config is `.travis.yml`.

## Code Review

### Codacy.com

[![Codacy Badge](https://app.codacy.com/project/badge/Grade/114be1957e31480fac1ce40b9f4943f4)](https://www.codacy.com/gh/OpenHistoricalDataMap/MapnikTileServer?utm_source=github.com&utm_medium=referral&utm_content=OpenHistoricalDataMap/MapnikTileServer&utm_campaign=Badge_Grade)
[![Codacy Badge](https://app.codacy.com/project/badge/Coverage/114be1957e31480fac1ce40b9f4943f4)](https://www.codacy.com/gh/OpenHistoricalDataMap/MapnikTileServer?utm_source=github.com&utm_medium=referral&utm_content=OpenHistoricalDataMap/MapnikTileServer&utm_campaign=Badge_Coverage)

[Codacy.com](https://www.codacy.com) is an automated code analysis/quality tool. Codacy analyze
only python in this project. The coverage of the test are uploaded to
[Codacy.com](https://www.codacy.com) via [Travis](https://travis-ci.com/).

### DeepSource.io

[![DeepSource](https://static.deepsource.io/deepsource-badge-light-mini.svg)](https://deepsource.io/gh/OpenHistoricalDataMap/MapnikTileServer/?ref=repository-badge)

[DeepSource.io](https://www.deepsource.io) is like [Codacy.com](https://www.codacy.com)
but it also analyzes Dockerfiles.

DeepSource config is `.deepsource.toml`

## Dependencies

### Dependabot.com

[![Dependabot](https://badgen.net/dependabot/thepracticaldev/dev.to?icon=dependabot)](https://app.dependabot.com/accounts/OpenHistoricalDataMap/repos/188823068)

[Dependabot.com](https://dependabot.com/) creates pull requests to keep the Python dependencies and Dockerfiles up-to-date once a month.
To ensure that the new packages will not broke the MapnikTileServer, every new push request will be tested on the Travis
test pipeline. Also create Dependabot a new branch with a pull-request, when a package
has a known security issue.

On [Dependency graph](https://github.com/OpenHistoricalDataMap/MapnikTileServer/network/updates) is a list of all dependency files.

Dependabot config is `.github/dependabot.yml`
