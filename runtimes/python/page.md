# Python runtime

Use `python` for a Flask, FastAPI, Django or plain Python server. It installs `requirements.txt` and runs a start file.

A complete runnable project is in the [demo repository](https://github.com/atagon-GmbH/dorca-python-hello).

## Before you begin

- A Python project with `requirements.txt` and a start file.
- A Dorca Cloud account with the CLI logged in.
- A server that binds to `0.0.0.0`.

<KeyIdea>
    Python deployments do not use `rootDir`. Set `source` to the directory that contains `requirements.txt` and the start file.
</KeyIdea>

## Type values

```yaml
type: python
```

- **`python`**, 3.15
- **`python:app`**, 3.15
- **`python:3`**, 3.8

`python:3` is the legacy Python 3.8 image. Use it only when your dependencies require that version.

## Project requirements

The project root contains:

```text
requirements.txt
app.py
```

`requirements.txt` is mandatory. Dorca Cloud installs it before starting the app.

The start file is declared with `startFile` or detected automatically.

```yaml
Resources:
  analytics:
    type: python:3
    source: ./services/analytics
    startFile: app.py
    httpPort: 5000
    size: sm
```

## Start file detection

When `startFile` is omitted, the builder searches the project root and `src/` in this order:

```text
main.py, app.py, index.py, server.py
run.py, __main__.py, wsgi.py, asgi.py
manage.py
src/main.py, src/app.py, src/index.py, src/server.py
src/run.py, src/__main__.py
```

Set `startFile` explicitly when the entry point has a different name. The file must end in `.py` or `.pyw`.

Dorca Cloud starts the file with Python.

## HTTP port detection

When `httpPort` is omitted, the builder reads the start file and looks for common patterns:

```python
port = int(os.environ.get("PORT", 5000))
app.run(port=5000)
uvicorn.run(app, port=8000)
```

If no port is found, the deployment fails with:

```text
No HTTP port could be detected in the start file. Please specify the httpPort.
```

Set the value explicitly:

```yaml
httpPort: 5000
```

Make sure the process binds to `0.0.0.0`:

```python
app.run(host="0.0.0.0", port=port)
```

## Project layout

Python deployments do not use `rootDir`. Set `source` to the directory that contains both files:

```yaml
source: ./services/analytics
```

If your repository has several Python packages, deploy each one as its own resource with its own `source`.

## Runtime variables

```yaml
variables:
  DATABASE_URL: postgres://app:secret@db:5432/app
  LOG_LEVEL: info
```

Read them with `os.environ`:

```python
import os

database_url = os.environ["DATABASE_URL"]
```

See [Environment variables](/docs/environment-variables/) for secret handling.

## Volumes

```yaml
volumes:
  - volumeName: uploads
    volumePath: /usr/src/app/uploads
    volumeSize: 20
```

The application runs from `/usr/src/app`.

## Health check

```yaml
healthCheck:
  path: /health
  initialWait: 10000
  interval: 5000
  timeout: 120000
```

See [Health checks](/docs/health-checks/).

## Full example

```yaml
Version: '2.3'
Cluster: dorca.dev
description: Python analytics API
Resources:
  analytics:
    type: python:3
    source: ./services/analytics
    startFile: app.py
    httpPort: 5000
    region: HEL
    size: sm
    variables:
      LOG_LEVEL: info
      DATABASE_URL: ${DATABASE_URL}
    volumes:
      - volumeName: uploads
        volumePath: /usr/src/app/uploads
        volumeSize: 20
    healthCheck:
      path: /health
      initialWait: 10000
```

## Common failures

- **Missing `requirements.txt`**, Commit the file in the project root.
- **`No start file could be found`**, Set `startFile`.
- **`No HTTP port could be detected`**, Set `httpPort`.
- **Dependency build fails**, Add system build dependencies using a Dockerfile or a compatible package set.
- **Wrong Python version**, Use `python` for the current image or `python:3` for 3.8.

<QuickCheck
    question="Where should requirements.txt and the start file live for a Python deployment?"
    options={["In the directory used as source", "In a folder called requirements-but-make-it-fashionable", "In /usr/src/app after the build"]}
    answer={0}
>
In the directory used as `source`. Python does not use `rootDir`.
</QuickCheck>

<NextStep
    prevHref="/docs/runtimes/"
    prevTitle="Runtimes overview"
    href="/docs/guides/production/"
    title="Going to production"
    description="Prepare the Python app for real traffic."
/>
