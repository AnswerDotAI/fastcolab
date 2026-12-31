# Release notes

<!-- do not remove -->

## 0.0.7

### Bug Fixes

- Reconnect to the same Colab kernel after a dropped connection ([#8](https://github.com/AnswerDotAI/fastcolab/pull/8)), thanks to [@jph00](https://github.com/jph00)


## 0.0.6

### Breaking Changes

- Run scripts with file transfers on existing Colab runtimes ([#7](https://github.com/AnswerDotAI/fastcolab/pull/7)), thanks to [@jph00](https://github.com/jph00)


## 0.0.5

### Bug Fixes

- Stop failed script runtimes even when keep=True ([#6](https://github.com/AnswerDotAI/fastcolab/pull/6)), thanks to [@jph00](https://github.com/jph00)


## 0.0.4

### New Features

- Run shell commands with stdin and choose the Python interpreter for Colab installs ([#5](https://github.com/AnswerDotAI/fastcolab/pull/5)), thanks to [@jph00](https://github.com/jph00)


## 0.0.3

### Bug Fixes

- Fix script output and paginated file transfers ([#4](https://github.com/AnswerDotAI/fastcolab/pull/4)), thanks to [@jph00](https://github.com/jph00)


## 0.0.2

### New Features

- Switch `colab_ssh` from google-colab-cli to jupyasyncclient.ssh and drop google-colab-cli dependency ([#3](https://github.com/AnswerDotAI/fastcolab/issues/3))


## 0.0.1

### New Features

- Add `colab_ssh` and ColabRuntime.ssh via google-colab-cli, and re-export core from fastcolab ([#2](https://github.com/AnswerDotAI/fastcolab/issues/2))
- Add envs and extras modules for uv/venv management, kernel restarts, usage, browser URLs, shell, dir sync, script/nb runs, and `stop_all` ([#1](https://github.com/AnswerDotAI/fastcolab/issues/1))
- init commit
