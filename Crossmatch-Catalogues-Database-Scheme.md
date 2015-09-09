There are 3 types of tables in the `crossmatch_catalogues` database:

| Table Type  | Prefix | Notes | Example |
| :------------ | :----------- | :----------- | :----------- | 
| Catalogue     | `tcs_cat`  | The table is named with the scheme `tcs_cat_` <catalogue name> <version> | `tcs_cat_ned_d_v10_2_0` |
| View     | `tcs_view`  | The view is named with the scheme `tcs_view_` <object type contained> <source table name> | `tcs_view_galaxies_ned_d` |
| Helper     | `tcs_helper`  | Mostly used to store relational information, notes on database tables and book-keeper info | `tcs_helper_catalogue_tables_info` |




