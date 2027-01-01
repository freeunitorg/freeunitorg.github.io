# Install FreeUnit

Instructions for an AI agent (and for people in a hurry). FreeUnit is a web
application server, the maintained fork of NGINX Unit. Current release: 1.37.4
(check https://github.com/freeunitorg/freeunit/releases/latest; these
commands are written for 1.37.4, so if a newer one exists, tell the user and
read its notes before you use its number).

## Rules for the agent

- You need a shell on the machine that will run the server. On Windows, use
  Docker from a WSL shell (not tested).
- Before you install, tell the user which option you picked and why. The user
  may choose another one.
- These steps set up a new local installation with a PHP demo on port 8300.
  If Unit or FreeUnit is already installed, stop and tell the user: the demo
  configuration replaces the whole configuration of the server.
- Check for an existing installation first:

      for n in unitd freeunitd; do command -v "$n"; done
      ls /usr/sbin/unitd /usr/sbin/freeunitd /usr/local/sbin/unitd /opt/homebrew/sbin/unitd /opt/homebrew/bin/unitd 2>/dev/null
      ls -d /var/lib/unit /var/lib/freeunit /usr/local/var/lib/unit /usr/local/var/state/unit /opt/homebrew/var/state/unit 2>/dev/null
      if command -v docker >/dev/null; then docker ps -a --format '{{.Image}} {{.Names}}' | grep -iE 'unit'; fi

  If this prints a program, a directory or a container of Unit or FreeUnit,
  stop, tell the user what you found and change nothing: an old state directory
  can hold a configuration that the demo would overwrite. Finding nothing is
  fine, whatever the exit status. If Docker answers with an error, say that you
  could not check its containers.
- Then look at the OS. On macOS use Homebrew (option 2). Elsewhere pick the
  first option below that fits.
- Before you send a configuration with `curl`, read the current one:
  `curl --fail -sS --unix-socket SOCKET http://localhost/config` (with `sudo`
  where the socket needs it). Go on only if the answer is the empty
  configuration, `{"listeners": {}, "routes": [], "applications": {}}` (spacing
  may differ). If it has anything else, or the request fails, stop: your request
  would replace it.
- The demo needs PHP. Add other languages after the check.
- Run the commands in order, in one shell (`cd` and variables must carry over),
  and stop at the first one that fails. Show the user the command and its output; do not try another option without asking.
- If port 8300 is taken, use another one (for Docker, change the first
  number in `-p 127.0.0.1:8300:8300` and the port in the check `curl`).
- Ask the user before you install packages, use `sudo` or open a port.
- Listen on 127.0.0.1 until the user asks for more.
- Do not install the `unit` packages from unit.nginx.org: that project is archived.
- Do not report success until the check at the end returns the expected text.

## Option 1: Docker (nothing to compile)

Pick it if Docker is installed and running on this machine: `docker info`
works, and `DOCKER_HOST` and `docker context` do not point to another one.

Images: `ghcr.io/freeunitorg/freeunit:1.37.4-<variant>`, amd64 and arm64.
Variants include `minimal`, `php-8.5`, `python-3.14`, `node-24`, `go-1.27`,
`ruby-4.0`, `wasm`. Full list: https://docs.freeunit.org/installation/

Run in a new, empty directory. The container reads the configuration from
`/docker-entrypoint.d/` when it starts. Inside the container the server listens
on every interface, and `-p` publishes it on 127.0.0.1 only:

    mkdir freeunit-demo && cd freeunit-demo
    mkdir hello
    echo '<?php echo "Hello from FreeUnit\n";' > hello/index.php
    chmod 755 hello && chmod 644 hello/index.php
    echo '{
      "listeners": {"*:8300": {"pass": "applications/hello"}},
      "applications": {"hello": {"type": "php", "root": "/var/www/hello"}}
    }' > config.json
    docker run -d --name freeunit -p 127.0.0.1:8300:8300 \
      -v "$PWD/config.json:/docker-entrypoint.d/config.json:ro" \
      -v "$PWD/hello:/var/www/hello:ro" ghcr.io/freeunitorg/freeunit:1.37.4-php-8.5
    for i in $(seq 60); do
      docker logs freeunit 2>&1 | grep -q 'ready for start up' && break
      sleep 1
    done
    docker logs freeunit 2>&1 | grep -q 'ready for start up'   # fails after a timeout
    curl --fail --max-time 10 --retry 10 --retry-delay 1 --retry-all-errors http://127.0.0.1:8300/

On a host with SELinux (Fedora, RHEL) write `:ro,Z` instead of `:ro`.

## Option 2: packages

The Debian and Alpine packages have no configuration and check of their own:
use the ones from option 3, with the control socket named below.

### macOS: Homebrew

Homebrew compiles FreeUnit and PHP on the machine (there are no ready binaries
in the tap yet), so the install takes a while. It needs the Xcode command line
tools. Do not use `sudo`:

    brew tap freeunitorg/unit https://github.com/freeunitorg/homebrew-unit
    brew install freeunitorg/unit/unit freeunitorg/unit/unit-php
    brew services start freeunitorg/unit/unit

The service also starts again at the next login.

Configure and check. The first command must show the empty configuration:

    mkdir "$HOME/freeunit-hello"
    echo '<?php echo "Hello from FreeUnit\n";' > "$HOME/freeunit-hello/index.php"
    SOCKET="$(brew --prefix)/var/run/unit/control.sock"
    curl --fail -sS --retry 10 --retry-delay 1 --retry-all-errors --unix-socket "$SOCKET" http://localhost/config
    curl --fail-with-body -sS --max-time 10 -X PUT --data-binary '{
      "listeners": {"127.0.0.1:8300": {"pass": "applications/hello"}},
      "applications": {"hello": {"type": "php", "root": "'"$HOME"'/freeunit-hello"}}
    }' --unix-socket "$SOCKET" http://localhost/config
    curl --fail --max-time 10 http://127.0.0.1:8300/

Log: `$(brew --prefix)/var/log/unit/unit.log`. Other languages: `unit-python3`,
`unit-ruby`, `unit-perl`, `unit-java`, `unit-wasm`; restart the service after
you add one.

### Debian 13 (trixie), amd64

The `.deb` packages are files of the GitHub release (there is no apt repository
yet). The PHP 8.4 module uses the PHP of Debian itself:

    sudo apt-get update
    sudo apt-get install -y --no-install-recommends ca-certificates curl
    BASE=https://github.com/freeunitorg/freeunit/releases/download/1.37.4
    curl -fLO "$BASE/SHA256SUMS"
    curl -fL -o 'freeunit_1.37.4-1~trixie_amd64.deb' "$BASE/freeunit_1.37.4-1.trixie_amd64.deb"
    curl -fL -o 'freeunit-php8.4_1.37.4-1~trixie_amd64.deb' "$BASE/freeunit-php8.4_1.37.4-1.trixie_amd64.deb"
    sha256sum -c --ignore-missing SHA256SUMS

The last command must print `OK` for both `.deb` files. If it does not, stop.

    sudo apt-get install -y ./freeunit_1.37.4-1~trixie_amd64.deb ./freeunit-php8.4_1.37.4-1~trixie_amd64.deb
    sudo systemctl enable --now freeunit

The service also starts again after a reboot. Control socket:
`/var/run/control.freeunit.sock`, log: `/var/log/freeunit.log`.

### Alpine 3.24 or newer, and edge

    apk add freeunit freeunit-php85 curl
    unitd

Alpine commands run as root, without `sudo`.

The version there can be older than the latest release (1.37.2 in 3.24 at the
time of writing; `apk policy freeunit` shows yours, and for production prefer
a current release). For a service, add `freeunit-openrc` and use
`service freeunit start` instead of `unitd`. Control socket:
`/run/control.unit.sock`.

There are no apt or dnf repositories yet: on other systems
use Docker or build from source.

## Option 3: build from source (compiles on the machine)

Debian or Ubuntu, with PHP:

    sudo apt-get update
    sudo apt-get install -y git curl build-essential libssl-dev libpcre2-dev php-dev libphp-embed
    git clone --depth 1 --branch 1.37.4 https://github.com/freeunitorg/freeunit
    cd freeunit
    ./configure --openssl
    ./configure php
    make
    sudo make install
    sudo /usr/local/sbin/unitd

Keep `--branch`: without it you get the development branch. For other
languages, run `./configure python`, `./configure ruby` and so on before
`make`, with their development packages installed:
https://docs.freeunit.org/howto/source/
On other systems the package names differ: follow the same page.

`unitd` is installed under `/usr/local`, with no service file: it does not
start again after a reboot. Stop it with
`sudo kill "$(cat /usr/local/var/run/unit/unit.pid)"`.

### Configure and check

As root (Alpine) leave out `sudo`. `SOCKET` here is the one of the source
build; for a package use the socket named in its section. The first `curl` must
show the empty configuration.

    SOCKET=/usr/local/var/run/unit/control.unit.sock
    sudo mkdir -p /var/www
    sudo mkdir /var/www/hello    # if it exists already, pick another name
    echo '<?php echo "Hello from FreeUnit\n";' | sudo tee /var/www/hello/index.php
    sudo chmod 755 /var/www/hello && sudo chmod 644 /var/www/hello/index.php
    sudo curl --fail -sS --retry 10 --retry-delay 1 --retry-all-errors --unix-socket "$SOCKET" http://localhost/config
    sudo curl --fail-with-body -sS --max-time 10 -X PUT --data-binary '{
      "listeners": {"127.0.0.1:8300": {"pass": "applications/hello"}},
      "applications": {"hello": {"type": "php", "root": "/var/www/hello"}}
    }' --unix-socket "$SOCKET" http://localhost/config
    curl --fail --max-time 10 http://127.0.0.1:8300/

## The check

Where you send the configuration with `curl`, the answer must contain
`"success": "Reconfiguration done."`. The last `curl` must print
`Hello from FreeUnit`. Then give the user the address to open in a browser on
the same machine: http://127.0.0.1:8300/ (or the port you chose).

If it fails, read the log:

- Docker: `docker logs freeunit`
- Homebrew: `$(brew --prefix)/var/log/unit/unit.log`
- Debian package: `/var/log/freeunit.log`
- Alpine package: `/var/log/unit.log`
- Source build: `/usr/local/var/log/unit/unit.log`

The control socket gives full control of the server: never publish it on the
network.

## Stop, update, remove

Tell the user how to stop what you started. Remove things only when asked.

| Installed with | Stop | Remove |
|---|---|---|
| Docker | `docker stop freeunit` | `docker rm -f freeunit` |
| Homebrew | `brew services stop freeunitorg/unit/unit` | stop, then `brew uninstall unit-php unit` |
| Debian package | `sudo systemctl stop freeunit` | `sudo systemctl disable --now freeunit`, then `sudo apt-get remove freeunit freeunit-php8.4` |
| Alpine package | `service freeunit stop` if you started the service, else `kill "$(cat /run/unit.pid)"` | stop, then `apk del freeunit freeunit-php85` (and `freeunit-openrc` if you added it) |
| Source build | `sudo kill "$(cat /usr/local/var/run/unit/unit.pid)"` | stop, then `sudo make uninstall` in the source tree (removes `unitd` and the modules you built; settings and logs stay) |

To update, read https://github.com/freeunitorg/freeunit/releases first, then
remove the old container and run the new image tag, `brew upgrade freeunitorg/unit/unit
freeunitorg/unit/unit-php`, `apk upgrade freeunit freeunit-php85`, the new
`.deb` files or a new build of the new tag. Then restart the service or `unitd`.
When you upgrade to 1.37.4, rebuild Go, Node.js and C applications that use
libunit.

Documentation: https://docs.freeunit.org/
