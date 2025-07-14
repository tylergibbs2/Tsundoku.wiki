Depending on your setup, the type of installation you prefer may differ. Below, instructions are provided for installation with Docker, installation from a release, and installation from source.

* **[Docker Installation](#docker-installation-recommended)**
* **[Source Installation](#sourcerelease-installation)**

Already finished installing? Check out [[Torrent client setup]].

## Docker Installation (Recommended)

1. Copy the [`docker-compose.yml`](https://github.com/tylergibbs2/Tsundoku/blob/master/docker-compose.yml) file from the repository.
2. Replace the file paths.
3. Run `docker compose up -d`.

Updating is as simple as running `docker compose pull` and `docker compose up -d`.

## Source Installation

### Requirements

- (uv)[https://docs.astral.sh/uv/]
- (Bun)[https://bun.sh/]

### Initial Setup

```bash
$ git clone https://github.com/tylergibbs2/Tsundoku
$ uv sync --locked --all-extras
$ bun install
$ bun run build
```

```bash
$ git pull
$ uv sync --locked --all-extras
$ bun install
$ bun run build
```

### Running

```bash
$ uv run python -m tsundoku
```