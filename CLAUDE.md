# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Docker image for Sphinx Search engine v2.1.9 with support for stemming, PostgreSQL, MySQL, ODBC, regex filtering, and lemmatization. Fork from FoxyImages/sphinx.

## Tech Stack

- Sphinx Search 2.1.9
- Docker
- PostgreSQL/MySQL/ODBC drivers, RE2, libstemmer

## Commands

- **Build:** `make build` or `docker build -t sunfoxcz/sphinx:2.2.9 .`
- **Run (real-time):** `docker run -i -t -v $PWD:/usr/local/etc -p 9306 -d leodido/sphinxsearch ./searchd.sh`
- **Run (plain indexes):** `docker run -i -t -v $PWD:/usr/local/etc -p 127.0.0.1:9306:9306 -d leodido/sphinxsearch ./indexall.sh`
- **Query:** `mysql -h 127.0.0.1 -P 9306`

## Architecture

- Ports: 9312 (binary protocol), 9306 (SphinxQL)
- Config: `/usr/local/etc/sphinx.conf` (mounted from host)
- `searchd.sh` — run in foreground, `indexall.sh` — index all plain indexes
