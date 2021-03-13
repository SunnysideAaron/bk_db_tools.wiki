## Getting Started
1. [[Install BKsDBTools|Installation]]
2. Load lookup tables into the database.
    - `python bks_db_tools.py --importcsv input/csv/lookup_tables`
3. Load other sql scripts into the database.
    - `python bks_db_tools.py --executesql input/sql`
4. Load [SWARFARM](https://swarfarm.com/) data into the database.
    - `python bks_db_tools.py --script input/import_swarfarm.py`
    - Repeat this step when ever SummoneRs War changes units. etc. After [SWARFARM](https://swarfarm.com/) has been updated.
5. Load your [SWEX](https://github.com/Xzandro/sw-exporter) data into the database
    1. There are several different ways to get this file. Here are guides that you might find helpful:
        - [Reddit post about using BlueStacks to get SWEX](https://www.reddit.com/r/summonerswar/comments/lsiyr5/update_to_using_swex_with_bluestacks_to_get_json/)
            - [Update to BlueStacks post](https://www.reddit.com/r/summonerswar/comments/lsiyr5/update_to_using_swex_with_bluestacks_to_get_json/)
        - [Reddit post about SWEX](https://www.reddit.com/r/summonerswar/comments/cxwkav/summoners_war_exporter_swex_everything_you_need/)
        - [Seiishizo's guide to using NoxPlayer to get SWEX](https://www.youtube.com/watch?v=ATxsIAgQCj4&t=350s)
    2. Place your SWEX file into the `BKsDBTools\summoners_war_0_1_0\input` directory
    3. `python bks_db_tools.py --script input/import_swex.py`
    4. Repeat this step when ever you want updated SWEX data.
6. You should now have a database with all kinds of wonderful data to play with! Different reports / functions are explained below. Perhaps start with [Raw SQL Reports](#Raw-SQL-Reports)

## Raw SQL Reports
kfj saldfjsl

## Manage Settings





4. Load initial default settings into the database
    - `fs`
    - See [Manage Settings](#Manage-Settings) For how to change your settings.