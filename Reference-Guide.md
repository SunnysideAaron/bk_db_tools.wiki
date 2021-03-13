## .csv Importer
Imports a directory of files (or file) into the database as tables. Each table's name will be the files name. Each column name is the first row. Data types of columns is determined by the data types of the 2nd row. Deletes any existing table with the same name first.

For example a file named lt_unit_style.csv
`unit_style_id,unit_style,points`
`1,Attack,1.0`
`2,Defense,3.3`



Example calls:
 
`python bks_db_tools.py --importcsv input/csv/lookup_tables`

`python bks_db_tools.py --importcsv input/csv/lookup_tables/lt_star.csv`

## .sql File Execution

## .xlsx Importer

## .xlsx Data Replace

## .xlsx Exporter

## Additional Misc Tools / Examples
### Importing from an API

### Importing a JSON File

### Creating a web page