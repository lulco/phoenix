## Cleanup command
`php vendor/bin/phoenix cleanup [-e|--environment ENVIRONMENT] [-c|--config CONFIG] [-t|--config_type CONFIG_TYPE] [-f|--output-format OUTPUT-FORMAT]`

This command rollbacks all executed migrations and delete log table. After executing this command, the application is in state as before executing `init` command.

The command uses the database advisory lock, so cleanup cannot run concurrently with another migration command targeting the same database.

All options are common and they are described [here](index.md).
