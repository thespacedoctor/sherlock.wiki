__Log Note on 20150528__:

All of the databases are currently on `psdb2`.

The `panstarrs1` database hosts the static catalogues queried by the classifier, and the user `dry` can query these tables (no password - read only).

The `ps13pi` database then hosts the transients and their search matches. Again `dry` user has read only access and `tpuser` (`tppass`) has read-write access.

![][20150528124236]

[20150528124236]: https://www.dropbox.com/s/cnxuwqtmfwq13or/Screenshot%202015-05-28%2012.42.35.PNG?raw=1 "dropbox screengrab" width=200px

To get onto `psdb2`:

    ssh dry@psweb.mp.qub.ac.uk
    ssh dry@psdb2

This setup lets me get into the database with MySQLWorkbench on my mac:

![][20150528124542]

[20150528124542]: https://www.dropbox.com/s/ofbs0gj9eh3fe6v/Screenshot%202015-05-28%2012.45.41.PNG?raw=1 "dropbox screengrab" width=800px

## Small Transient Database

    scp -p "dry@psweb.mp.qub.ac.uk:/home/pstc/ps13pi*.sql.gz" .
