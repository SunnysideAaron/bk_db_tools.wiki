## Table of Contents  
* [Getting Started](#Getting-Started)
* [Raw SQL Reports](#Raw-SQL-Reports)
* [Database Dump to Excel](#Database-Dump-to-Excel)
* [Rune Management](#Rune-Management)
* [Manage Settings](#Manage-Settings)
* [Speed Charts](#Speed-Charts)
* [Unit Combat Speeds](#Unit-Combat-Speeds)
* [Tier Lists](#Tier-Lists)
* [Artifact Management](#Artifact-Management) **
* [Credits](#Credits)

## Getting Started
1. [[Install BKsDBTools|Installation]]
2. Load lookup tables into the database.
    - `python bks_db_tools.py --importcsv input/csv/lookup_tables`
3. Load other sql scripts into the database.
    - `python bks_db_tools.py --executesql input/sql`
4. Load [SWARFARM](https://swarfarm.com/) data into the database.
    - `python bks_db_tools.py --script input/import_swarfarm.py`
    - Repeat this step when ever SummoneRs War changes units. etc. After [SWARFARM](https://swarfarm.com/) has been updated.
5. Load user settings tables into the database
    - `python bks_db_tools.py --importxlsx input/settings/s_artifact.xlsx`
        - This one has a lot of data and takes awhile. Be patient.
    - `python bks_db_tools.py --importxlsx input/settings/s_other.xlsx`
    - `python bks_db_tools.py --importxlsx input/settings/s_tier_list.xlsx`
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
    - Run all reports. Wait till you've set your initial [settings](#Manage-Settings) to run this.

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

Three Sheets are included: [inventory](#inventory-sheet), [quality](#quality-sheet), and [gem grind](#gem-grind-sheet)

### inventory sheet
The inventory sheet is self explanatory. A quick little calculator can help you determine how many runes per slot, set, or set and slot to save. The other boxes will show you what kinds of runes you are using and where to either delete extras or focus on rolling more.

### quality sheet
The quality sheet is written around the ideas originally posted on Reddit "[Rune Upgrading](https://old.reddit.com/r/summonerswar/comments/dm4vow/rune_upgrading/)" by ArchonMal. His [flowchart](https://i.imgur.com/QX3o3of.png) will also be helpful.

1. Set your qualifiers at the top of the sheet. 
    - Efficiency has been added as an additional qualifier.
    - The qualifiers are _why_ you are keeping a rune. Any that don't meet at least 1 qualifier is trash.
2. The default sort order is by Efficiency. Improve runes from the top. Delete runes from the bottom.
3. When your inventory is too full, set your qualifiers higher. Then, delete more runes from the bottom of the list.

**Additional Notes**
- The "Legendary Reappraise" column marks any legendary runes that don't meet any qualifiers. Save them for reappraisal stones.
- The efficiency formula probably isn't "ideal". There are a few different ones in use by different applications and websites. I couldn't find any exact formulas and did my best. I realized the _exact_ formula doesn't matter. It's just a way to compare runes to each other. As long as it tells which runes to improve it will do the job. If you care to change it, the formula is stored in the swex_rune_efficiency view. The view is created in the import_swex.py file.

### gem grind sheet
Helps you find which runes to gem and grind. 
1. Set your "Minimum Value To Keep"s at the top of the sheet. These values control which cells get highlighted below. The charts from [summonerswar.fandom.com](https://summonerswar.fandom.com/) can help you pick appropriate values. [Grindstone](https://summonerswar.fandom.com/wiki/Grindstone) and [Gems](https://summonerswar.fandom.com/wiki/Enchanted_Gem).
2. Any grindable sub effects that have no grinds are highlighted in red.
3. Any sub effect's grind that doesn't meet your "Minimum Value To Keep" is highlighted in yellow. Consider regrinding these.
4. Any sub effect's base value that doesn't meet your Gem "Minimum Value To Keep" is highlighted in yellow. This may be the effect to gem over. Or if already gemmed consider re-gemming.
5. The "Gem Count" column let's you know if a rune has been gemmed. filtering on this column can help you find runes that might need gemming
6. Like the quality sheet, runes are sorted by efficiency. Improve from the top and work your way down.

## Manage Settings
1. IF you haven't already created the user settings tables do so now. `python bks_db_tools.py --importxlsx input/settings/s_other.xlsx`
2. Populate your own units into the .xlsx file.
    - `python bks_db_tools.py --script input/settings/s_other.py`
    - rerun this command any time you build new units. Any unit over 35 is automatically pulled in.
3. Edit summoners_war_0_1_0/input/settings/s_other.xlsx
    - On the s_player_unit sheet enter any numeric values for the "use_for_XXXX" columns. Use higher values if you want to add a higher priority. Or just use 1 for everything is fine as well.
    - The user_unit_priority column of the s_content sheet can be ignored. It's a left over from a previous version of unit priority no longer used. The s_content table is still used. 
4. Save your settings to the database.
    - `python bks_db_tools.py --importxlsx input/settings/s_other.xlsx`

s_artifacts.xlsx and s_tier_lists.xlsx work in a similar manner. For further information see [Artifact Management](#Artifact-Management) and [Tier Lists](#Tier-Lists)

## Speed Charts
If you want a deeper understanding of pvp speed tuning then you owe it to yourself to watch [How to Speed Tune + What are Ticks?](https://www.youtube.com/watch?v=4Tier_Tujwc&t=269s) by Xennial Gaming. Then check out the spreadsheet \summoners_war_0_1_0\output\xlsx_reports\speed_charts.xlsx

**Section 1: Combat speed formula**

Lists some common attack bar boosters and a few other example units. Use the white cells to play around with values and see how it affects combat speed. See how the same runes on different units results in different combat speeds. Notice how speed lead and speed totem effect units differently based on their base speed. Then notice the changes in ticks in section 2.

**Section 2: Atk bar % @ tick**

Highlights which tick the unit will reach 100% attack bar and how much overflow it has when it does.

**Section 3: Atk bar % @ tick for a given combat speed**

A handy chart that highlights attack bar % at different speeds for different ticks. Common attack bar booster needs of 100%, 80%, 75%, 70%, and 50% are marked off. Very handy to tell you what speeds to target based on the ticks you want to play in.

**Section 4: Rune speed needed for a combat speed**

A simple calculator for working backwards from combat speed.

## Unit Combat Speeds
Will help speed tune your entire unit box. It is based on the premise that you will usually want to speed tune in the following order: Absolute max speed (Triton, Triana, etc.) > Atk Bar Boosters > Buffers > Strippers > Debuffers > Damage Dealers. Of course every unit, rune build, and team is unique. Use your own strategy and judgement.
1. **Optional** Set your [Settings](#Manage-Settings) for your units. Don't forget to save the data to the database. In summoners_war_0_1_0/input/settings/s_other.xlsx. The s_player_unit sheet.  columns:
    - use_for_gwo
    - use_for_gwd
    - use_for_rta
    - spd_tune_max
    - spd_tune_atk_bar
    - spd_tune_buffer
    - spd_tune_strip
    - spd_tune_debuff
    - spd_tune_dmg
2. Update unit_combat_speeds with your units and settings
    - `python bks_db_tools.py --script output/xlsx_reports/unit_combat_speeds.py`
    - Pulls in all monsters > 35. 
    - Default sort is base_spd + rune_spd. You might notice it's not sorted 100% by combat speed. 
3. Open the spreadsheet
    - \summoners_war_0_1_0\output\xlsx_reports\unit_combat_speeds.xlsx

## Tier Lists
Have you ever wanted to compare a tier list against your own unit box? A couple of tier lists have already been added. 
- [Guild PVP Tier List! by Xennial Gaming](https://www.youtube.com/watch?app=desktop&v=j8pk-kRZ21k)
- [RTA TIERLIST! Season 16 by Seiishizo](https://www.youtube.com/watch?v=HZ2P_oOrXHk)

Run `python bks_db_tools.py --executesql output/sql/tier_list_monster_box.sql` to generate a report.

Adding new tier lists is easy and works similar to other [Settings](#Manage-Settings).
1. In `\summoners_war_0_1_0\input\settings\s_tier_list.xlsx`
    - Set up the the new tier list on sheets: s_tier_list, s_tier_list_content, and s_tier_list_ranks.
    - Set the load_units column to 1 in s_tier_list.
2. Save the spreadsheet and load into the database.
    - `python bks_db_tools.py --importxlsx input/settings/s_tier_list.xlsx`
3. Close the s_tier_list.xlsx workbook.
4. Load units into the workbook for the new tier list.
    - `python bks_db_tools.py --script input/settings/s_tier_list.py`
5. In s_tier_list.xlsx edit the s_tier_list_units sheet as appropriate for the list.
6. Turn off load_units column in s_tier_list.
7. Save your data back to the database.
    - `python bks_db_tools.py --importxlsx input/settings/s_tier_list.xlsx`

## Artifact Management
The artifact management tool is built around an idea. It is easier to find the right monster for a given artifact than it is to find the right artifact for a monster. I first got this idea from [Xennial Gaming](https://www.youtube.com/channel/UCRQroT_bbEmWhFI3_JVI7OQ) (Sorry I don't recall which exact video).

The artifact management tool is a little different than the other tools because it's built as some web pages instead of spreadsheets.

1. Set the priorities of your units. [Manage Settings](#Manage-Settings)
2. Launch the web server
    - `python bks_db_tools.py -s website/server.py`
3. [http://localhost:8080/artifact_filter](http://localhost:8080/artifact_filter)
4. Use the filters to narrow down the list of artifacts or just click the "list" button for all
5. The "artifact management: list" page shows your artifacts sorted by the highest efficiency of it's sub effects. The sub effects of each artifact is also sorted by the sub effects efficiency.
6. Click "find units" for any artifact.
7. The "artifact management: units for an artifact" page:
    - lists all your units > 35 that can equip the artifact. 
    - Sorted by power-up level then unit priority. Priority is a sum of all the use_for_x columns in s_player_unit in s_other.xlsx
    - Skill formulas and descriptions are listed for each unit.
    - The artifact on the left is the one you are trying to find a placement for.
    - The artifact on the right is the currently equipped artifact.
8. Work down the list of units until you find a unit the artifact is an upgrade for.

There are three different artifact tier lists. They are set by managing \summoners_war_0_1_0\input\settings\s_artifacts.xlsx. Similar to [Manage Settings](#Manage-Settings) and [Tier Lists](#Tier-Lists). A first pass has been attempted but they are sometimes incomplete or need work and should be adjusted per the users taste.

- s_artifact_sub
    - Tries to determine generally which sub effects are more useful than others. Of course each unit build is unique. Use your own judgment.
    - This is what is listed on the "artifact management: list" page
    - Originally from a video by [Seiishizo](https://www.youtube.com/channel/UCU1mNoQ2Uy3xH2r8du_-Gvg). The video is from from when artifacts first came out. Perhaps should be updated now that we've had some time to use them. By the way Seiishizo has a great [playlist all about artifacts](https://www.youtube.com/playlist?list=PLxl7iip-h8FGcjAUryw-VV5EFTaqqYf7H). You should check it out.
- s_artifact_pri_unit
    - Tries to determine how useful a primary effect (ATK, HP, DEF) might be for a unit. Again this is very broad. Use your own judgement.
    - This is listed on the "artifact management: units for an artifact" page next to the primary effect.
    - compare this to the skills and formulas to determine usefulness. Again, Every build is different.
- s_artifact_sub_unit
    - Tries to determine how useful a sub effect might be for a particular unit.
    - This is listed on the "artifact management: units for an artifact" page next to the sub effects efficiency

The original s_artifact_pri_unit and s_artifact_sub_unit data came from a spreadsheet I found on reddit. For the life of me I can't find it again. The name of the file was "SW Artifacts v2.0.xlsm" if anyone can find the source please let me know.

## Credits
The SummoneRs War "Module" is a labor of love. It was a lot of work in it's own right, but builds heavily on the work of others. Please support them in any appropriate way.
- [ArchonMal](https://old.reddit.com/user/ArchonMal)
- [Seiishizo](https://www.youtube.com/channel/UCU1mNoQ2Uy3xH2r8du_-Gvg)
- [SWARFARM](https://swarfarm.com/)
- [Summoner's War Optimizer](https://tool.swop.one/)
- [Xennial Gaming](https://www.youtube.com/channel/UCRQroT_bbEmWhFI3_JVI7OQ)