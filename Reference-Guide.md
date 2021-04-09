## Table of Contents  
* [CsvImporter class](#CsvImporter-class)
* [SqlFileExecuter class](#SqlFileExecuter-class)
* [XlsxDataReplace class](#XlsxDataReplace-class)
* [XlsxExporter class](#XlsxExporter-class)
* [XlsxImporter class](#XlsxImporter-class)
* [Warning about openpyxl limitations](#Warning-about-openpyxl-limitations)

**Note:** The [bk_sw_tools](https://github.com/SunnysideAaron/bk_sw_tools/wiki) project can provide examples on how to to use bk_db_tools. Provides examples for some common problems:
  * Importing from an API
  * Importing a JSON File
  * Creating a web page  

## CsvImporter class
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

## SqlFileExecuter class
loads a .sql file and runs the statements on the database. End statements with ";" to include multiple statements in the same file. SELECT statements export results to a xlsx (default) or csv file.

## XlsxDataReplace class
A special script that replaces data in specific cells of a .xlsx file of the same name. Useful to create workbooks with formulas formating etc and overwrite the data from the database as needed. **[Warning about openpyxl limitations](#Warning-about-openpyxl-limitations)**
* lastRow is optional. If excluded, any remaining cells in row with data is deleted before being overwritten.
* lastColumn is optional. If excluded, columns deleted is determined by select statement.
* multiple sheets can be updated from the same file.

Example: [bk_sw_tools](https://github.com/SunnysideAaron/bk_sw_tools/wiki) \output\xlsx_reports\unit_combat_speeds.py

## XlsxExporter class
exports tables and views to .xlsx as separate sheets.

## XlsxImporter class
Works very similar to the [CsvImporter class](#CsvImporter-class) except:
* works on .xlsx files
* table names come from sheet names
* sheets that end in "_ignore" are ignored and do not create a table.
* columns that end in "_ignore" are ignored and do not create a table column.

## Warning about openpyxl limitations
Unfortunately openpyxl does not support all the features of a typical Excel file. Unsupported features get removed from the file when openpyxl writes the file. Known things that will be removed include buttons and data validation (drop down lists). There are probably other things so be careful when making complex sheets. Save and test often.

This can be circumnavigated by writing to one file and referencing the write file in another file. See summoners_war_0_1_0\input settings_example_open_other_first.xlsx for an example.