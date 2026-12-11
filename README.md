# OIC overrides

This branch holds the files `OIC - Deploy` hands the OIC plugin in place of what an artifact carries. People write them; no build writes here.

## Layout

```
OIC/LookupOverrides/GLOBAL/<lookup name>.csv                       every environment
OIC/LookupOverrides/<environment code>/<lookup name>.csv           one environment
OIC/LookupOverrides/<environment code>/<project id>/<lookup name>.csv   one environment, a lookup inside that project's .car
```

The environment folders are FlexDeploy environment codes (`DEV`, `TEST`, `UAT`, `PROD` here). Each folder keeps a `.gitkeep` so it exists while empty.

## Which file applies

For each lookup the package carries, the OIC plugin takes the `GLOBAL` file, then the environment's file over it, then, for a lookup in a project `.car`, the project folder's file over both. An override replaces the artifact's lookup whole: its rows are not merged and no version is compared. A lookup with no file anywhere deploys as the artifact carries it. A file for a lookup the package doesn't carry is ignored.

## File format

A file is the whole lookup as OIC exports it to CSV: the first row is `DVM,<lookup name>,<description>`, the second the domain names, then one row per value. The file's name is `<lookup name>.csv`, the lookup's exact name and case.

Each deploy reads this branch at its head and checks each file of `GLOBAL` and of its environment before it changes anything. An empty file, or one whose first row names another lookup (case counts), fails the deploy. Any other file in those folders is ignored with a warning.
