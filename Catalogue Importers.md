The command to import new versions of catalogues into the `crossmatch_catalogues` database is:

```python    
Usage:
    sherlock-importers <cat_name> <pathToDataFile> <cat_version> [-s <pathToSettingsFile>]
```

For example:

```bash
	> sherlock-importers milliquas ~/Desktop/milliquas.txt 4.5
	1153111 / 1153111 milliquas data added to memory
	1153111 / 1153111 rows inserted into tcs_cat_milliquas_v4_5
	5694 / 5694 htmIds added to tcs_cat_milliquas_v4_5
```

The command currently supports imports for the following catalogues:

* Milliquas
* Veron AGN
* NED-D