## Getting Started
1. [[Install BKsDBTools|Installation]]
2. Load lookup tables into the database.
    - `python bks_db_tools.py --importcsv input/csv/lookup_tables`
3. Load other sql scripts into the database.
    - `python bks_db_tools.py --executesql input/sql`
4. Load swarfarm data into the database.
    - `python bks_db_tools.py --script input/import_swarfarm.py`
    - Repeat this step when ever SummoneRs War changes units. etc.
5. Get your 