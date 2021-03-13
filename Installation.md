1. Install Python
    - As of 2021-02-23 BKsDBTools was written using Python 3.9.2. Other versions of 3.x probably work fine but haven't yet been tested.
2. Unzip BKsDBTools to your directory of choice.
    - Windows example: C:\Program Files\BKsDBTools
    - Mac example: ?
    - Linux example: ?
3. Install dependencies
    1. Open your command prompt
    2. Run command: ````pip install openpyxl````
        - used for reading and writing .xlsx files from python.
    3. Run command: ````pip install bottle````
        - optional, may be used as a website framework.
4. In your command prompt navigate to the directory you installed BKsDBTools
5. Verify installation.
    - Run command: ````C:\path\to\BKsDBTools>python bks_db_tools.py --help````

## Additional Tools
1. A spreadsheet tool is required. Some options:
    - Microsoft Excel
    - [OpenOffice](https://www.openoffice.org/)
    - Google Sheets is not recommended. Google Sheets is awesome but gives up the ghost on large data sets.
2. If you are a developer then you'll want a SQL editor. Personally I like [DB Browser for SQLite](https://sqlitebrowser.org/)
    - As of 2021-03 BKsDBTools is setup to work with SQLite but could be easily setup to work with any db. 
