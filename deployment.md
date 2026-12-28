# Deployment

- [Introduction](#introduction)
- [Server Requirements](#server-requirements)
- [Preparing the Server](#preparing-the-server)
    - [Installing the Application](#installing-the-application)
    - [The Production Environment](#the-production-environment)
    - [Debug Mode](#debug-mode)
- [Choosing an Entry Point](#choosing-an-entry-point)
- [Serving With Uvicorn](#serving-with-uvicorn)
    - [Nginx](#nginx)
    - [Keeping the Server Running](#keeping-the-server-running)
- [Serving With WSGI](#serving-with-wsgi)
    - [Passenger and cPanel](#passenger-and-cpanel)
    - [Apache mod_wsgi](#apache-mod-wsgi)
    - [Gunicorn](#gunicorn)
- [Plain Apache With CGI](#plain-apache-with-cgi)
    - [The install:apache Command](#the-install-apache-command)
    - [When the Domain Cannot Point at public](#when-the-domain-cannot-point-at-public)
    - [Apache Requirements](#apache-requirements)
- [Optimization](#optimization)
    - [Caching Configuration](#optimizing-configuration-loading)
    - [Caching Events](#caching-events)
    - [Caching Routes](#optimizing-route-loading)
    - [Caching Views](#caching-views)
    - [Checking What Is Cached](#checking-what-is-cached)
    - [Static Files](#static-files)
    - [The Storage Link](#the-storage-link)
- [The Health Route](#the-health-route)
- [Maintenance Mode](#maintenance-mode)
- [Running Migrations](#running-migrations)
- [Queue Workers](#queue-workers)
- [The Scheduler](#the-scheduler)
- [Deployment Checklist](#deployment-checklist)

<a name="introduction"></a>
## Introduction

This page takes a Venom application from your computer to a server: the settings production needs,
the servers Venom runs on (from a VPS with nginx to the cheapest shared hosting that only offers
Apache and CGI), and the commands to run on every deployment.

Every Venom application is two things at once:

- an **ASGI** application, `app` in `public/index.py`, for modern Python servers such as uvicorn;
- a **WSGI** application, `application` in `public/index.py`, for Apache, Passenger and the hosting
  panels built on them.

Both are the same application. `Application.wsgi()` wraps the ASGI app for WSGI servers, so routes,
middleware and responses behave identically on every server.

<a name="server-requirements"></a>
## Server Requirements

The server needs:

- Python 3.11 or newer
- the packages in your project's `pyproject.toml`, which bring the framework, its ORM and the
  database driver
- a writable `storage` folder (sessions, cache, compiled views and logs are written there)
- for MySQL, MariaDB or PostgreSQL, a database server the application can reach

<a name="preparing-the-server"></a>
## Preparing the Server

<a name="installing-the-application"></a>
### Installing the Application

Copy or clone the project onto the server, create a virtual environment inside it and install the
dependencies:

```shell
git clone https://github.com/you/example-app.git /var/www/example-app
cd /var/www/example-app
python3 -m venv .venv
source .venv/bin/activate
pip install "venom-framework>=1.0,<2" "venom-orm[mysql]>=1.0,<2"
```

Install the same requirements your `pyproject.toml` lists, with the same database extra.

<a name="the-production-environment"></a>
### The Production Environment

Create the server's own `.env` from the example and generate a key for it:

```shell
cp .env.example .env
venom key:generate --force
```

Then set the values for production:

```ini
APP_NAME=Example
APP_ENV=production
APP_DEBUG=false
APP_URL=https://example.com

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=example
DB_USERNAME=example
DB_PASSWORD="a long random password"
```

Variables already set in the process's environment win over `.env`, so you may instead set them in
your hosting panel, your systemd unit or your container and leave `.env` out. See
[configuration](/docs/{{version}}/configuration#real-environment-variables-win).

<a name="debug-mode"></a>
### Debug Mode

The `debug` option in `config/app.py` follows `APP_DEBUG`. With it on, an error page shows your source
code, file paths and error messages. **In production this value must always be `false`.** With debug
off, visitors see a plain `500 Server Error` page and every unhandled exception is written to your log
in `storage/logs`.

> [!WARNING]
> A new project's `.env` has `APP_DEBUG=true` and `APP_ENV=local`. Change both on the server.

<a name="choosing-an-entry-point"></a>
## Choosing an Entry Point

A new project already contains the entry points for the first three rows. The fourth is written by a
command on the server:

| Where | Entry point | How |
|---|---|---|
| A VPS or container | `public/index.py`, `app` (ASGI) | `uvicorn public.index:app --workers 4` behind nginx or Apache |
| cPanel "Setup Python App", Plesk, Apache with Passenger | `passenger_wsgi.py` | Point the Python app at the project folder; Passenger finds the file itself |
| Apache with mod_wsgi | `public/index.py`, `application` (WSGI) | `WSGIScriptAlias / /path/to/project/public/index.py` |
| Plain Apache, CGI only (the cheapest shared hosting) | `public/index.cgi` and `public/.htaccess` | Run `venom install:apache` on the server, then point the domain at `public/` |

When you have a choice, pick the first one that your host offers, top to bottom.

<a name="serving-with-uvicorn"></a>
## Serving With Uvicorn

On a VPS or in a container, run the ASGI app with uvicorn, which Venom already installs. Run it from
the project root:

```shell
cd /var/www/example-app
.venv/bin/uvicorn public.index:app --host 127.0.0.1 --port 8000 --workers 4
```

Each worker is a separate process with its own copy of the application. A common starting point is one
worker per CPU core. Actions are synchronous and run on a thread pool inside each worker, so a slow
action does not block the other requests the worker is serving.

> [!NOTE]
> `venom serve` also runs on uvicorn, but it is the development server: it watches your files and
> restarts on every change. In production, run uvicorn directly as shown above.

<a name="nginx"></a>
### Nginx

Put nginx in front of uvicorn to handle TLS and serve files straight from `public`. Point the server's
root at the project's `public` folder, so `.env`, `app` and `storage` are never reachable:

```nginx
server {
    listen 80;
    server_name example.com;
    root /var/www/example-app/public;

    client_max_body_size 20m;

    location / {
        try_files $uri @venom;
    }

    location @venom {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
    }
}
```

Files that exist in `public` are sent by nginx; every other request reaches the application. nginx connects from `127.0.0.1`, which Venom [trusts by default](/docs/{{version}}/requests#configuring-trusted-proxies), so `request.ip()` and `request.secure()` see the visitor's address and scheme.

<a name="keeping-the-server-running"></a>
### Keeping the Server Running

Run uvicorn under a process manager so it starts with the machine and restarts if it stops. A systemd
unit, `/etc/systemd/system/example-app.service`:

```ini
[Unit]
Description=example-app
After=network.target

[Service]
User=www-data
WorkingDirectory=/var/www/example-app
ExecStart=/var/www/example-app/.venv/bin/uvicorn public.index:app --host 127.0.0.1 --port 8000 --workers 4
Restart=always

[Install]
WantedBy=multi-user.target
```

```shell
sudo systemctl enable --now example-app
```

Restart it after every deployment, so the workers load the new code:

```shell
sudo systemctl restart example-app
```

<a name="serving-with-wsgi"></a>
## Serving With WSGI

Many hosts only run WSGI applications. Venom's `application` object is a WSGI callable, built by
`Application.wsgi()`, which runs the ASGI app underneath through
[a2wsgi](https://github.com/abersheeran/a2wsgi).

<a name="passenger-and-cpanel"></a>
### Passenger and cPanel

cPanel's "Setup Python App", Plesk and any Apache with Passenger look for a file called
`passenger_wsgi.py` in the application folder. A new project already has it:

```python
"""Entry point for Passenger: cPanel's "Setup Python App", Plesk and Apache with Passenger."""

import sys
from pathlib import Path

sys.path.insert(0, str(Path(__file__).resolve().parent))

from public.index import application  # noqa: E402
```

In the hosting panel:

1. Create a Python application with Python 3.11 or newer.
2. Set the application root to your project folder (the one that contains `passenger_wsgi.py`).
3. Install your dependencies into the environment the panel created, with the panel's pip.
4. Restart the application from the panel after every deployment.

Passenger imports `application` from the file itself; there is nothing else to configure.

<a name="apache-mod-wsgi"></a>
### Apache mod_wsgi

With mod_wsgi, point a `WSGIScriptAlias` at `public/index.py`. mod_wsgi looks for the name
`application` in that file:

```apache
<VirtualHost *:80>
    ServerName example.com
    DocumentRoot /var/www/example-app/public

    WSGIDaemonProcess example-app python-home=/var/www/example-app/.venv python-path=/var/www/example-app
    WSGIProcessGroup example-app
    WSGIScriptAlias / /var/www/example-app/public/index.py

    <Directory /var/www/example-app/public>
        Require all granted
    </Directory>
</VirtualHost>
```

`python-path` puts the project root on the import path, so `public/index.py` can import
`bootstrap.app`.

<a name="gunicorn"></a>
### Gunicorn

The same `application` object runs on gunicorn's sync workers:

```shell
pip install gunicorn
gunicorn public.index:application --workers 4 --bind 127.0.0.1:8000
```

<a name="plain-apache-with-cgi"></a>
## Plain Apache With CGI

The cheapest shared hosting offers Apache with CGI and nothing else: no Passenger, no mod_wsgi, no
long-running processes. Venom runs there too.

<a name="the-install-apache-command"></a>
### The install:apache Command

Upload the project, install its dependencies, then run this on the server itself, from the project
folder:

```shell
venom install:apache
```

It writes two files:

- `public/index.cgi`, the script Apache runs for every request. Its first line is the path of the
  Python that ran the command, so run the command with your project's Python. On Linux and macOS the
  script is made executable.
- `public/.htaccess`, which tells Apache to run `index.cgi` for every URL that is not a real file,
  passes the `Authorization` header through to the application (for bearer tokens and basic auth),
  and turns off directory listings.

Then point the domain's document root at the project's `public` folder and open the site.

The command accepts these options:

| Option | What it does |
|---|---|
| `--root` | Also write a `.htaccess` in the project root that forwards every request into `public/`. |
| `--python=` | The Python for the script's first line. Defaults to the one running the command. |
| `--force` | Overwrite files that already exist. Without it, existing files are kept. |

```shell
venom install:apache --python=/home/ada/example-app/.venv/bin/python --force
```

Run the command again whenever the project moves or its virtual environment changes, so the first
line of `index.cgi` points at the right Python.

The CGI script rebuilds the request's path from the URL Apache received, so the router sees
`/posts/1`, not `/index.cgi`. Applications in a subfolder work too: for a script at
`/blog/public/index.cgi`, the application sees paths below `/blog`. If the application cannot start,
the script answers `500` with a short message and writes the reason to Apache's error log.

<a name="when-the-domain-cannot-point-at-public"></a>
### When the Domain Cannot Point at public

Some hosts serve a fixed folder, such as `public_html`, and do not let you change the document root.
Upload the whole project into that folder and add `--root`:

```shell
venom install:apache --root
```

The extra `.htaccess` in the project root forwards every request into `public/`, so `.env`, `app` and
`storage` are never reachable, and it denies every file whose name starts with a dot.

<a name="apache-requirements"></a>
### Apache Requirements

Apache needs `mod_cgi` and `mod_rewrite`, and `AllowOverride` must let `.htaccess` files set `Options`.

> [!WARNING]
> CGI starts the application once per request, which makes every request slower than on the other
> servers. Use Passenger or mod_wsgi whenever the host offers them.

<a name="optimization"></a>
## Optimization

When deploying your application to production, there are a variety of files that should be cached,
including your configuration, events, routes, and views. Venom provides a single, convenient `optimize`
command that will cache all of these files. This command should typically be invoked as part of your
application's deployment process:

```shell
venom optimize
```

It runs `config:cache`, `event:cache`, `route:cache` and `view:cache`, in that order, and stops at the
first one that fails. The caches are written to `bootstrap/cache` (and the compiled views to
`storage/framework/views`). While a cache exists, the application reads it instead of the files it
was built from, so a change to those files has no effect until you cache again.

The `optimize:clear` method may be used to remove all of the cache files generated by the `optimize`
command as well as all keys in the default cache driver:

```shell
venom optimize:clear
```

<a name="optimizing-configuration-loading"></a>
### Caching Configuration

When deploying your application to production, you should make sure that you run the `config:cache`
command during your deployment process:

```shell
venom config:cache
```

This command will combine all of Venom's configuration files into a single cached file, which greatly
reduces the work the framework does when loading your configuration values. Every configuration value
must be plain data for this to work; see [configuration caching](/docs/{{version}}/configuration#configuration-caching).
`venom config:clear` removes the cache.

<a name="caching-events"></a>
### Caching Events

You should cache your application's auto-discovered event to listener mappings during your deployment
process. This can be accomplished by invoking the `event:cache` command during deployment:

```shell
venom event:cache
```

The command finds the listeners in `app/Listeners` once and writes them to
`bootstrap/cache/events.json`, so they are not discovered again at every boot. `venom event:clear`
removes the cache.

<a name="optimizing-route-loading"></a>
### Caching Routes

If you are building a large application with many routes, you should make sure that you are running
the `route:cache` command during your deployment process:

```shell
venom route:cache
```

This command reduces all of your route registrations into a single cached file, so the routes files
are not run at boot. Routes whose action is a lambda or a decorated function cannot be cached; see
[route caching](/docs/{{version}}/routing#route-caching). `venom route:clear` removes the cache.

<a name="caching-views"></a>
### Caching Views

Fang templates are compiled to Python the first time they render, and the compiled files are kept in
`storage/framework/views`. Compile every template ahead of time when you deploy, so no visitor waits for
it:

```shell
venom view:cache
```

The command compiles every `*.fang.html` file in `resources/views` and reports how many it compiled.
To remove the compiled files, use `view:clear`:

```shell
venom view:clear
```

<a name="checking-what-is-cached"></a>
### Checking What Is Cached

The `about` command shows an overview of your application: its environment, which caches exist, and
the drivers it uses. Use the `--only` option to show one section: `environment`, `cache` or `drivers`:

```shell
venom about

venom about --only=cache
```

The `cache` section reports each of config, events, routes and views as `CACHED` or `NOT CACHED`, and
the `environment` section shows whether the application is in maintenance mode.

<a name="static-files"></a>
### Static Files

The application serves every file in `public` itself, as a web server would, so a deployment works
before you configure anything. For speed, let the web server send those files directly, as the
[nginx](#nginx) configuration above does with `try_files`.

<a name="the-storage-link"></a>
### The Storage Link

Files on the `public` disk live in `storage/app/public`. The application serves them itself at
`/storage`. When a web server serves `public` directly, create the link it needs:

```shell
venom storage:link
```

The links come from `links` in `config/filesystems.py`, which by default links `public/storage` to
`storage/app/public`. `--relative` creates relative links and `--force` recreates links that exist.
`venom storage:unlink` removes them.

<a name="the-health-route"></a>
## The Health Route

Venom includes a built-in health check route that can be used to monitor the status of your
application. In production, this route may be used to report the status of your application to an
uptime monitor, load balancer, or orchestration system such as Kubernetes.

By default, the health check route is served at `/up` and will return a 200 HTTP response while the
application is answering requests, or a 500 HTTP response when one of your health checks fails. You may
configure the URI for this route in your application's `bootstrap/app.py` file:

```python
from pathlib import Path

from venom import Application

app = Application.configure(Path(__file__).resolve().parent.parent).withRouting(
    health='/status',
).create()
```

Pass `health=None` to turn the route off.

When HTTP requests are made to this route, Venom will also dispatch a `DiagnosingHealth` event,
allowing you to perform additional health checks relevant to your application. Within a
[listener](/docs/{{version}}/events) for this event, you may check your application's database or
cache status. If you detect a problem with your application, simply raise an exception from the
listener: the route answers 500 and the exception is [reported](/docs/{{version}}/errors#reporting-exceptions):

```python
from venom import DB, DiagnosingHealth, Event


def checkDatabase(event):
    DB.select('select 1')


Event.listen(DiagnosingHealth, checkDatabase)
```

The health route is registered by the framework after your routes files, and keeps working with the
route cache.

<a name="maintenance-mode"></a>
## Maintenance Mode

Put the application behind a `503` page while you deploy with `venom down`, and bring it back with
`venom up`:

```shell
venom down --retry=60 --secret="1630542a-246b-4b66-afa1-dd72a4c43515"

# ... deploy ...

venom up
```

Queue workers and the scheduler pause while the application is down. The
[configuration documentation](/docs/{{version}}/configuration#maintenance-mode) covers every option.

<a name="running-migrations"></a>
## Running Migrations

Run your migrations on every deployment that changes the database:

```shell
venom migrate
```

`--pretend` shows the SQL that would run without running it, which is a good habit before a
deployment that alters a large table:

```shell
venom migrate --pretend
```

<a name="queue-workers"></a>
## Queue Workers

If your application dispatches jobs to the `database` or `redis` queue connection, start a worker
that processes them, under a process manager so it keeps running:

```shell
venom queue:work --tries=3 --timeout=60
```

A worker keeps the code it started with. After a deployment, tell every worker to stop once its current
job is done, and let the process manager start it again with the new code:

```shell
venom queue:restart
```

See [queues](/docs/{{version}}/queues) for every option.

<a name="the-scheduler"></a>
## The Scheduler

Scheduled tasks are defined in `routes/console.py` and run by `schedule:run`, which runs the tasks that
are due. Add one cron entry on the server that calls it every minute:

```shell
* * * * * cd /var/www/example-app && .venv/bin/venom schedule:run >> /dev/null 2>&1
```

Use the `venom` inside the project's `.venv` in cron, since cron does not activate virtual
environments. `venom schedule:list` shows every task and when it runs next.

<a name="deployment-checklist"></a>
## Deployment Checklist

- `APP_ENV=production` and `APP_DEBUG=false`.
- A key of the server's own in `APP_KEY` (`venom key:generate`).
- The web server's document root is `public`, or `install:apache --root` forwards into it.
- `storage` is writable by the user the application runs as.
- `venom migrate` has run.
- `venom optimize` has run (or `venom view:cache`, if some routes are closures and cannot be cached).
- `venom storage:link` has run, if the web server serves `public` directly.
- Queue workers run under a process manager and were restarted with `venom queue:restart`.
- Cron calls `venom schedule:run` every minute, if you schedule tasks.
- The application server was restarted, so it runs the new code.
