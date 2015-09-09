# Sherlock Wiki

## Importing Catalogues and Data-Streams

Using the `sherlock-import` command it's possible to **import and update various catalogues and data-streams** including Milliquas, Veron AGN and the NED-D catalogues. [See here for details](Catalogue Importers). 

```bash
sherlock-importers cat <cat_name> <pathToDataFile> <cat_version> [-s <pathToSettingsFile>]
sherlock-importers stream <stream_name> [-s <pathToSettingsFile>]
```

There are a few cron-scripts that handle the [automation of imports and database updates](Automation).

## Extra Notes

[Notes on Connecting to the Databases](Notes on Connecting to the Databases)
[State of Code Before Refactoring](State of Code Before Refactoring)  
[The Refactored the Code](Refactoring the Code)  