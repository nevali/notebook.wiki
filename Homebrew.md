[Homebrew](https://brew.sh) is a [Ports-like](https://www.freebsd.org/ports/) packaging system for macOS.

## Things I like about Homebrew

(All of these are critical criteria for third-party package management)

* Self-contained (nothing is installed outside of its installation prefix)
* Use of pre-built binaries when possible (mitigates the classic Ports-family issue of waiting forever to install something)
* Well-maintained recipes

## Things I don't like about Homebrew

* Installation instructions promote a `curl | sh` anti-pattern (what's wrong with a native macOS `.pkg`?)
* The default is to install to `/usr/local`, which should be reserved for user-built binaries ('managed' builds should live in `/opt`)
* It has a preference for granting unprivileged users wide-scale privileges (i.e., whomever runs `brew` needs permission to write to the installation prefix directly)
* Ridiculous terminology

## How I use Homebrew

* I keep Homebrew in `/opt/brew`, which is in my `$PATH`.
* `/opt/brew` is owned by a `_homebrew` user, which is a non-privileged system account (its home directory is `/var/lib/homebrew`, and allows `~_homebrew/Library` can be written to independently of the installation prefix)
* I have a `sudoers` file which allows execution of `/opt/brew/bin/brew` as `_homebrew` by certain users (i.e., `sudo -u _homebrew -H /opt/brew/bin/brew ...`
* I have a wrapper script, `/usr/local/bin/brew`, which appears in my `$PATH` before `/opt/brew/bin`, and which simply executes the `sudo` command above, passing it any supplied command-line arguments

Currently, this is managed via [Puppet](https://puppet.com) on my Macs, but it really should be possible to generate a signed Homebrew `.pkg` which does all of this from the Homebrew [Github repository](https://github.com/Homebrew/brew/) via [Travis](https://travis-ci.org)
