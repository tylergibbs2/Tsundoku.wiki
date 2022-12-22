Depending on your setup, the type of installation you prefer may differ. Below, instructions are provided for installation with Docker, installation from a release, and installation from source.

* **[Docker Installation](#docker-installation-recommended)**
* **[Release Installation](#release-installation)**
* **[Source Installation](#sourcerelease-installation)**

Already finished installing? Check out [[Torrent client setup]].

## Docker Installation (Recommended)

1. Copy the [`docker-compose.yml`](https://github.com/tylergibbs2/Tsundoku/blob/master/docker-compose.yml) file from the repository.
2. Replace the file paths.
3. Run `docker compose up -d`.

Updating is as simple as running `docker compose pull` and `docker compose up -d`.

## Release Installation

Only Python 3.8+ is required.

1. Download the [latest release from the releases page](https://github.com/tylergibbs2/Tsundoku/releases/latest)
2. Extract the zip file
3. Open the extracted folder, then run `python install.py`

To update, you have to perform the same steps and overwrite the existing files. After replacing the files, run `python install.py` to complete the update.

## Source Installation

### Requirements

- Python 3.8+
- Yarn

### Initial Setup

The cross-platform installation script should work on Windows, Linux, and macOS.
It will create a virtual environment, install dependencies, and create a `run.py` file.

```bash
$ git clone https://github.com/tylergibbs2/Tsundoku
$ cd Tsundoku
$ python install.py
```

### Updating

The installation script will also update Tsundoku and its dependencies.

```bash
$ git pull
$ python install.py
```

### Running

```bash
$ python run.py
```

_Note: `run.py` will only exist after running `install.py`._