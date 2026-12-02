[![tests](https://github.com/cosmoblonde/ddev-remote-pull/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/cosmoblonde/ddev-remote-pull/actions/workflows/tests.yml?query=branch%3Amain)
[![last commit](https://img.shields.io/github/last-commit/cosmoblonde/ddev-remote-pull)](https://github.com/cosmoblonde/ddev-remote-pull/commits)
[![release](https://img.shields.io/github/v/release/cosmoblonde/ddev-remote-pull)](https://github.com/cosmoblonde/ddev-remote-pull/releases/latest)

# DDEV Remote Pull

* [Overview](#overview)
* [Installation](#installation)
* [Configuration](#configuration)
* [Pulling](#pulling)
* [Tables without rows](#tables-without-rows)
* [Files](#files)
* [After the import](#after-the-import)
* [Credentials](#credentials)
* [How it works](#how-it-works)
* [Tests](#tests)
* [Credits](#credits)

## Overview

Pulls the database and files of a project from its own server (live, stage, ...) into DDEV over SSH:

```bash
ddev pull live
```

- **Database:** `mysqldump` on the server, compressed transfer, checked before anything changes locally. Large or
  personal tables (logs, caches, sessions, version history) come as structure only, without rows.
- **Backup:** the local database is saved before the import.
- **Files:** `rsync` of the configured folders, incremental.
- **No credentials in the project:** the database credentials stay on the server, SSH uses your own keys.

It is a set of [DDEV providers](https://docs.ddev.com/en/stable/users/providers/), so the usual `ddev pull` options
work, and the `pre-import-db` / `post-import-db` hooks run as with `ddev import-db`. Every step runs on the host:
ssh sees your `~/.ssh/config`, your keys and your ssh-agent. Works for any project type (TYPO3, MODX, WordPress,
plain PHP); the configuration template has examples for TYPO3 and MODX.

## Installation

```bash
ddev add-on get cosmoblonde/ddev-remote-pull
```

The first install creates `.ddev/remote-pull/config` from `config.dist`. Fill in the sources, check them and commit
the `.ddev` directory:

```bash
ddev remote-pull check
```

Remove with `ddev add-on remove remote-pull`. The config stays in place.

## Configuration

`.ddev/remote-pull/config`, an INI file committed with the project. One `[section]` per source; settings before the
first section are the defaults of every source:

```ini
# defaults
empty_tables = cache_* cf_* sys_log sys_history be_sessions fe_sessions
files = public/fileadmin
files_exclude = _processed_ _temp_

[live]
ssh = deploy@live.example.com
port = 222
db = project_live
root = /var/www/project/current

[stage]
ssh = deploy@stage.example.com
db = project_stage
root = /var/www/project-stage/current
```

A setting in a section beats the default, an empty value (`files =`) switches a default off for that source. Lists
are separated by spaces, values may be quoted with `"..."` or `'...'`, comments start a line with `#` or `;`. The
file is only read, never executed, and unknown settings stop the command with file and line, so typos do not go
unnoticed.

| Setting | Meaning |
|---------|---------|
| `ssh` | `user@host` or a `Host` of `~/.ssh/config` |
| `port` | ssh port, empty for the default or `~/.ssh/config` |
| `ssh_key` | private key; empty: ssh-agent and `~/.ssh/config` decide |
| `db` | database on the server |
| `local_db` | local database to import into, default `db`; created on the first pull |
| `mysql_defaults` | option file with the credentials on the server, default `~/.my.cnf` there |
| `root` | project root on the server, base of `files` |
| `empty_tables` | tables pulled as structure only, `*` matches any characters |
| `with_data` | tables pulled with rows, although `empty_tables` lists them |
| `dump_options` | additional `mysqldump` options, e.g. `--routines` |
| `backup` | `1` (default) backs up the local database before the import |
| `files` | folders relative to the project root, the same on the server and locally |
| `files_exclude` | rsync exclude patterns |
| `files_delete` | `1` removes local files that are gone on the server, default `0` |
| `schema_update` | TYPO3: schema update types after the import, e.g. `safe`; empty (default) is off, see [After the import](#after-the-import) |
| `dump_dir` | defaults only: dumps and backups, default `~/ddev-remote-pull/<project>`; nothing is deleted automatically |

Personal settings go to `.ddev/remote-pull/config.local`: same format, ignored by git, read after `config` and so
beating it, for example

```ini
[live]
ssh_key = ~/.ssh/id_ed25519_project
```

Your own key can also go to `REMOTE_PULL_SSH_KEY` in your shell profile, which beats both files.

More sources: add a section, e.g. `[prod]`, copy `.ddev/providers/live.yaml` to `prod.yaml`, replace `live` by
`prod` and remove the `#ddev-generated` line. Every section needs a provider of the same name.

A project with a second database pulls it as a source of its own, with `local_db` as the local target and without
files, plus a provider `live_crm.yaml` made as above:

```ini
[live_crm]
ssh = deploy@live.example.com
db = crm_live
local_db = crm
files =
```

`ddev pull live` then fills `db`, `ddev pull live_crm` fills `crm`.

## Pulling

```bash
ddev pull live                    # database and files (asks first)
ddev pull live --skip-files       # database only
ddev pull live --skip-db          # files only
ddev pull live --skip-import      # only download the dump, change nothing
ddev pull live -y                 # do not ask
```

For one run, `--environment="NAME=value,NAME=value"` overrides some settings. Values must not contain commas, list
entries are separated by spaces:

| Name | Effect |
|------|--------|
| `EMPTY_TABLES=<pattern> ...` | replaces `empty_tables` of the config |
| `WITH_DATA=<pattern> ...` | these tables with rows, although `empty_tables` lists them |
| `ALL_DATA=1` | all tables with rows |
| `BACKUP=0` | no backup of the local database |
| `DRY_RUN=1` | files: show what rsync would change, change nothing |
| `FILES_DELETE=1` | files: remove local files that are gone on the server |
| `SCHEMA_UPDATE=0` | TYPO3: no schema update after the import |
| `SCHEMA_UPDATE=<types>` | TYPO3: schema update with these types, e.g. `safe` or `*.add` |

```bash
ddev pull live --skip-files --environment="WITH_DATA=sys_history"
```

`ddev remote-pull` helps with the setup:

```bash
ddev remote-pull check            # ssh login, database and folders of every source
ddev remote-pull sizes live       # tables on live by size, structure-only ones marked
```

## Tables without rows

Logs, caches and version histories often make up most of a database, and nobody needs them locally. Tables matching
`empty_tables` are dumped without rows in a second `mysqldump` pass, so the application still finds every table.
Patterns without a match are only noted, so one list serves several projects. `ddev remote-pull sizes <source>` shows
what is pulled with rows and what not, before anything is fetched.

Examples:

```ini
# TYPO3
empty_tables = cache_* cf_* sys_log sys_history be_sessions fe_sessions
# MODX
empty_tables = modx_session modx_manager_log modx_versionx_* modx_seosuite_url
```

Keep sessions out on purpose: they hold personal data.

## Files

`rsync` copies every folder of `files` from `<root>/<folder>/` into the same folder of the project. Only changed
files are transferred. Local files that are gone on the server stay unless `files_delete = 1`. A symlinked
folder on the server (shared folders of a release setup) is followed. rsync is needed on both sides; with GNU rsync
locally the overall progress is shown, the openrsync of macOS shows a summary.

## After the import

A dump from another environment brings its environment-specific settings along, for example base URLs or SMTP
settings that some systems keep in the database. Reset them in a `post-import-db` hook of the project, it runs after
`ddev pull` as after `ddev import-db`:

```yaml
# .ddev/config.yaml
hooks:
  post-import-db:
    - exec: mysql < /var/www/html/scripts/localize-db.sql   # e.g. MODX: site_url, mail settings, paths
    - exec: typo3 cache:flush                               # e.g. TYPO3
```

Do not search and replace the dump: that changes content as well.

### TYPO3: schema update

The code is often newer than the server: a local branch brings new fields or tables. With `schema_update` the
import runs `typo3 database:updateschema` in the web container right after the dump is in:

```ini
# defaults or a section
schema_update = safe
```

- `safe` (or `1`) adds and changes fields and tables, nothing is dropped. A changed column type can still cut values,
  e.g. a shorter `varchar`. `*.add` only adds. Any list of update types of the command works.
- Needs [helhum/typo3-console](https://packagist.org/packages/helhum/typo3-console), the command is not part of the
  TYPO3 core. `ddev remote-pull check` tests for it.
- The question of `ddev pull` says that it will run. Not this time: `--environment="SCHEMA_UPDATE=0"`.
- The statements are shown in the output. If the update fails, there is only a warning: the database is imported,
  the files are pulled, and the warning says how to run it yourself.
- Only for `local_db = db`, the database of TYPO3; a source with another `local_db` skips it.
- It runs before the `post-import-db` hooks of the project.

## Credentials

- **Database:** `mysql` and `mysqldump` run on the server and read the credentials there, from `~/.my.cnf` of the
  server account (mode `600`) or from `mysql_defaults`. Keep `database=` out of the `[client]` section of
  that file: `mysqldump` reads it as a prefix of `--databases` and warns.
- **SSH:** the providers run without a terminal, so ssh cannot ask for a password or passphrase. Password and
  keyboard-interactive logins are switched off; a key with passphrase has to be in the ssh-agent (`ssh-add`, on
  macOS `ssh-add --apple-use-keychain`). With `ssh_key` only that key is offered.
- Nothing is written to the server.

Dumps contain whatever the database holds, personal data included. They stay in `dump_dir`, outside the project, so
they end up neither in git nor in a Mutagen sync.

## How it works

`.ddev/providers/<source>.yaml` runs `.ddev/remote-pull/remote-pull <action> <source>` on the host:

1. `info`: the text inside the question of `ddev pull` ("You're about to delete the current database and files
   ..."): source, database and what happens to local files. Without `files_delete` no local file is deleted.
2. `auth`: ssh login without prompt.
3. `db`: read the tables from `information_schema`, `mysqldump` with rows (except `empty_tables`), `mysqldump
   --no-data` for the rest, `gzip` on the server. The dump goes to `dump_dir` as `.part` and is renamed only when it
   is a valid gzip file and every `mysqldump` pass finished (`-- Dump completed`). `.ddev/.downloads/db.sql.gz`
   becomes a symlink to it.
4. `import`: back up the local database (`local_db`, default `db`) with `ddev export-db`, then `ddev import-db` into
   it. `ddev pull` runs the `pre-import-db` and `post-import-db` hooks around this step, the nested import skips its
   own. With `schema_update`: `typo3 database:updateschema` afterwards.
5. `files`: `rsync` of every folder in `files`.

Runs with bash 3.2 (macOS) and newer.

## Tests

```bash
bats ./tests/test.bats --filter-tags '!release'
```

The tests need no server: `tests/testdata/bin/ssh` stands in for ssh and runs the commands locally, database commands
in the web container, so the project database plays the remote one.

## Credits

**Contributed and maintained by [cosmoblonde](https://github.com/cosmoblonde)**
