# Changelog

Every release of apogee-package, newest first. Each is a `vX.Y.Z` tag with a GitHub
release carrying its section; the `grav` line in `grav.toml` says which
compiler versions it builds with.

## Unreleased

## 0.2.2 (2026-12-29)

- Needs grav 1.25.0 or later, and the new releases of the packages it depends on.

## 0.2.1 (2026-12-29)

### Security

- Uses apogee-auth 0.3.1: signing in no longer
  tells which accounts exist (an unknown email costs a password check, as a wrong password does).

## 0.2.0 (2026-12-29)

- Needs grav 1.24.0 or later, and the new releases of the packages it depends on.

## 0.1.4 (2026-12-15)

- Dependencies moved to their new releases: apogee-auth 0.2.5.

## 0.1.3 (2026-12-09)

- Needs grav 1.15.0 or later: with 1.14, the standard library's `Pool` and
  `Locale` hid names of the packages' own.
- The library imports what it uses from other packages by name
  (`import { A, B } from "pkg"`), so a name a dependency adds in a later
  release cannot change what this package means (`grav lint`'s
  `explicit-imports`). Some checks read more plainly (`xs.isEmpty()`).
- Dependencies moved to their new releases: apogee-container 0.2.1, apogee-config 0.2.1, apogee-http 0.3.1, apogee-routing 0.3.1, apogee-auth 0.2.4.

## 0.1.2 (2026-11-28)

### Fixes

- A Redis connection shared by several threads (the cache, session and queue-dashboard stores, used by a multi-threaded server or queue worker) no longer mixes up replies or stalls: every command is one locked round trip (grav-redis 0.2.2). Uses the new releases of apogee-auth.

## 0.1.1 (2026-11-27)

### Fixes

- Database connections that the server dropped while idle (MySQL's `wait_timeout`, a restart, a proxy's idle limit) reconnect on their next use instead of failing with "server has gone away" (grav-db 0.2.1). Uses the new releases of grav-db.

## 0.1.0 (2026-11-25)

- `ApogeePackage` (name, defaults, after, register, boot, migrations,
  commands, enabled), `PackageContext`, and `Packages.discover` (by
  reflection, ordered by after()).

### Dependencies

- Uses apogee-http 0.3.0, apogee-routing 0.3.0, apogee-auth 0.2.2 (from their GitHub tags).
