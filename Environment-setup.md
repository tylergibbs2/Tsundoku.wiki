The main app consists of a Python/Quart backend with a TypeScript/React frontend. The backend webserver serves the frontend content with HTML templates, CSS, and bundled (via webpack) JavaScript.

I recommend setting up a Python `venv` for local development. If you installed from source using the steps I've provided, you should already have a virtual environment setup.

## Additional requirements

The following two commands will install and setup the additional dependencies required for code formatting and unit testing. Installing the `requirements-dev.txt` file will also install everything from the original `requirements.txt` file.

The `pre-commit install` command is only necessary if you intend on committing your changes. It installs two git pre-commit hooks:

1. Black for Python
2. Prettier for all other files

```bash
$ python -m pip install -r requirements-dev.txt
$ pre-commit install
```

## App subcommands

Below is a list of several subcommands that exist for testing purposes.

Usage: `python -m tsundoku --<command>`

| Command | Description | Sample usage |
|---------|-------------|--------------|
|`bundle`|Creates a zip bundle with necessary files for running|`tsundoku --bundle`|
|`test`|Runs all unit tests|`tsundoku --test`|
|`dbshell`|Spawns an interactive database shell|`tsundoku --dbshell`|
|`migrate`|Runs database migrations|`tsundoku --migrate`|
|`create-user`|Runs a form to create a user|`tsundoku --create-user`|
|`--l10n-compat <locale1:string> <locale2:string>`|Checks l10n compatibility between two locales|`tsundoku --l10n-compat en ru`|
|`--l10n-duplicates <locale:string>`|Checks a locale for duplicate translation keys|`tsundoku --l10n-duplicates en`|

## Building the frontend

```bash
$ yarn dev
```

The `yarn dev` command will build the frontend and watch for code changes.

If the app is in debug mode, the bundle file that is built will not be cache-busted. You will likely have to refresh without cache (`Ctrl+Shift+R` on Chrome) in order to see JavaScript code changes. 

## Code formatting

If your code is not automatically formatted by the pre-commit hooks, please format your code manually before opening any pull requests.

```bash
$ black .                 # formats Python files
$ yarn run prettier . -w  # formats all other files
```

## Environment variables

Environment variables and their uses are listed below.

| Variable | Type | Description | Sample value |
|----------|------|-------------|--------------|
|`IS_DOCKER`|boolean|The current environment is a Docker container|`1`|
|`IS_DEBUG`|boolean|The app should run in debug/development mode|`0`|

You can load environment variables at app startup via the use of a `.env` file in the root directory.

## Localization

All localization files are stored in the `l10n` directory. Changes made in these files will *not* be reflected in the app until the entire frontend is rebuilt.