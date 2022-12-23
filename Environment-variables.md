## Environment variables

Environment variables and their uses are listed below.

| Variable | Type | Description | Sample value |
|----------|------|-------------|--------------|
|`IS_DOCKER`|boolean|The current environment is a Docker container|`1`|
|`IS_DEBUG`|boolean|The app should run in debug/development mode|`0`|

You can load environment variables at app startup via the use of a `.env` file in the root directory.