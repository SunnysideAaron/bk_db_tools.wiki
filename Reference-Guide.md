## Table of Contents  
* [csv Importer](#csv-Importer)
* [Export sql to xlsx](#Export-sql-to-xlsx)
* [Script Execution](#Script-Execution)
* [sql File Execution](#sql-File-Execution)
* [xlsx Importer](#xlsx-Importer)  
* [xlsx Data Replace](#xlsx-Data-Replace) 
* [xlsx Dump](#xlsx-Dump)
* Additional Tools / Examples  
  * [Importing from an API](#Importing-from-an-API) 
  * [Importing a JSON File](#Importing-a-JSON-File)
  * [Creating a web page](#Creating-a-web-page)  
* [Warning about openpyxl limitations](#Warning-about-openpyxl-limitations)

**Note:** The [bk_sw_tools](https://github.com/SunnysideAaron/bk_sw_tools/wiki) project can provide examples on how to to use bk_db_tools.

## csv_importer.py
Imports a directory of .csv files (or file) into the database as tables. 
* Each table's name will be the files name.
* Each column name is the first row. 
* Data types of columns is determined by the data types of the 2nd row.
* Deletes any existing table with the same name first. 
* Developers probably want to avoid spaces in the file name or first row.

For example a file named lt_unit_style.csv

    unit_style_id,unit_style,points
    1,Attack,1.0
    2,Defense,3.3


Would execute the equivalent sql:

    DROP TABLE IF EXISTS lt_unit_style;
    
    CREATE TABLE lt_unit_style (
      unit_style_id int
    , unit_style text
    , points real);

    INSERT INTO lt_unit_style (
      unit_style_id 
    , unit_style 
    , points
    ) VALUES (
      1
    , Attack
    , 1.0
    );

    INSERT INTO lt_unit_style (
      unit_style_id 
    , unit_style 
    , points
    ) VALUES (
      2
    , Defense
    , 3.3
    );

Example calls:
 
`python bk_db_tools.py --importcsv input/csv/lookup_tables`

`python bk_db_tools.py --importcsv input/csv/lookup_tables/lt_star.csv`

## Export sql to xlsx
This is old and waiting to be removed. Use [sql File Execution](#sql-File-Execution) instead

## Script Execution
Loads a python file/class and calls the run_script() method. Useful to reuse code / connections already included with bk_db_tools.

Example call:
 
`python bk_db_tools.py --script input/swex/import_swex.py`

## sql File Execution
loads a .sql file and runs the statements on the database. End statements with ";" to include multiple statements in the same file. SELECT statements export results to a xlsx (default) or csv file.

Example calls:
 
`python bk_db_tools.py --executesql input/sql/bdt_unit_priority.sql`

`python bk_db_tools.py --executesql output/sql/broken_sets.sql`

`python bk_db_tools.py --executesql output/sql/broken_sets.sql csv`

## xlsx Importer
Works very similar to the [csv Importer](#csv-Importer) except:
* works on .xlsx files
* table names come from sheet names
* sheets that end in "_ignore" are ignored and do not create a table.
* columns that end in "_ignore" are ignored and do not create a table column.

Example call:
 
`python bk_db_tools.py --importxlsx input/settings_other.xlsx`

## xlsx Data Replace
A special script that replaces data in specific cells of a .xlsx file of the same name. Useful to create workbooks with formulas formating etc and overwrite the data from the database as needed. **[Warning about openpyxl limitations](#Warning-about-openpyxl-limitations)**
* lastRow is optional. If excluded, any remaining cells in row with data is deleted before being overwritten.
* lastColumn is optional. If excluded, columns deleted is determined by select statement.
* multiple sheets can be updated from the same file.

example file:

    from src.xlsx_data_replace import XlsxDataReplace
    
    class RuneManagement(XlsxDataReplace):
        dataSets = [
            {
                'sheetName':'inventory',
                'firstColumn':1,
                'firstRow':10,
                'lastRow':15,
                'sql':"""
                select sxr.slot_no
                , count(sxr.rune_id) as 'count'
                from swex_runes sxr 
                where sxr.occupied_id = 0
                and sxr.upgrade_curr >= 3
                group by sxr.slot_no
                order by sxr.slot_no;
                """
            },
        ]

Example call:
 
`python bk_db_tools.py -s output/xlsx_reports/rune_management.py`

## xlsx Dump
Dumps tables and views data out to a data dump xlsx file as separate sheets. Useful if users just want all the data in spreadsheet form. It's not recommended that users edit the dump file directly. They can reference it from their own sheets. Or copy the data manually. **[Warning about openpyxl limitations](#Warning-about-openpyxl-limitations)**

Example calls:
 
`python bk_db_tools.py --xlsxdump lt_unit_style`
* Dumps the lt_unit_style table.

`python bk_db_tools.py --xlsxdump lt_%`
* Dumps all tables and views that start with "lt_".

`python bk_db_tools.py --xlsxdump %`
* Dumps all tables and views.

## Additional Tools / Examples
### Importing from an API
Example file: summoners_war_0_1_0/input/swex/import_swarfarm.py

### Importing a JSON File
Example file: summoners_war_0_1_0/input/swex/import_swex.py

### Creating a web page
Creating websites are at the moment outside the scope of bk_db_tools. Occasionally spreadsheets just might not be the right tool for the job. See (FILL IN LINK WHEN CREATED) as an example of creating a very basic site using [Bottle](https://bottlepy.org/docs/dev/).

## Warning about openpyxl limitations
Unfortunately openpyxl does not support all the features of a typical Excel file. Unsupported features get removed from the file when openpyxl writes the file. Known things that will be removed include buttons and data validation (drop down lists). There are probably other things so be careful when making complex sheets. Save and test often.

This can be circumnavigated by writing to one file and referencing the write file in another file. See summoners_war_0_1_0\input settings_example_open_other_first.xlsx for an example.