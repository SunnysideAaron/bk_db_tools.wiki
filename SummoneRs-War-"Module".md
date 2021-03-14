## Table of Contents  
* [Getting Started](#Getting-Started)
* [Raw SQL Reports](#Raw-SQL-Reports)
* [Database Dump to Excel](#Database-Dump-to-Excel)
* [Rune Management](#Rune-Management) **
* [Manage Settings](#Manage-Settings) **
* [Speed Charts](#Speed-Charts) **
* [Unit Combat Speeds](#Unit-Combat-Speeds) **
* [Tier Lists](#Tier-Lists) ***
* [Artifact Management](#Artifact-Management) **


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
The fastest way to get custom data pulls out of the database. Write a sql query, run a command, then get a spreadsheet file. 

* `python bks_db_tools.py --executesql output/sql/broken_sets.sql`
    - Run 1 report.
* `python bks_db_tools.py --executesql output/sql/`
    - Run all reports. Wait till you've loaded your initial [default settings](#Manage-Settings) to run this.

Don't worry if you don't know how to write sql. Several have already been written:
* broken_sets.sql
* built_nat_3s_needing_skillups.sql
* missing_runes_and_artifacts.sql
* rune_inventory_by_set.sql
* rune_inventory_by_set_and_slot.sql
* rune_inventory_by_slot.sql
* rune_usage_trends_by_set.sql
* rune_usage_trends_by_slot_246.sql
* and others!

## Database Dump to Excel
If you aren't comfortable working with python / sql you can dump tables and views out to a .xlsx (spreadsheet) file. `\summoners_war_0_1_0\output\data_dump.xlsx` A data dump is not necessary for other tools to work.

[[Reference Guide: xlsx-Dump|Reference-Guide#xlsx-Dump]]

## Rune Management
Use this workbook to help manage your rune collection.

1. After updating your SWEX data
2. Run `python bks_db_tools.py --script output/xlsx_reports/rune_management.py` to populate with your runes
3. Open `\summoners_war_0_1_0\output\xlsx_reports\rune_management.xlsx`

3 Sheets are included. [inventory](#inventory-sheet), [quality](#quality-sheet), and [gem grind](#gem-grind-sheet)

### inventory sheet
The inventory sheet is self explanatory. A quick little calculator can help you determine how many runes per slot, set, or set and slot to save. The other boxes will show you what kinds of runes you are using and where to either delete extras or focus on rolling more.

### quality sheet
The quality sheet is written around the ideas originally posted by ArchonMal in his Reddit post [Rune Upgrading](https://old.reddit.com/r/summonerswar/comments/dm4vow/rune_upgrading/) His [flowchart](https://i.imgur.com/QX3o3of.png) will also be helpful.

### gem grind sheet


## Manage Settings
4. Load initial default settings into the database
    - `fs`
    - See [Manage Settings](#Manage-Settings) For how to change your settings.

## Speed Charts

## Unit Combat Speeds

## Tier Lists

## Artifact Management

