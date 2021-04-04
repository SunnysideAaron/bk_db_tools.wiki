1. **If** you haven't already created the user settings tables, do so now. `python bk_db_tools.py --importxlsx input/settings/s_other.xlsx`
2. Populate your own units into the .xlsx file.
    - `python bk_db_tools.py --script input/settings/s_other.py`
    - rerun this command any time you build new units. Any unit over 35 is automatically pulled in.
3. Edit bkdt_summoners_war/input/settings/s_other.xlsx
    - On the s_player_unit sheet enter any numeric values for the "use_for_XXXX" columns. Use higher values if you want to add a higher priority. Or just use 1 for everything is fine as well.
    - The user_unit_priority column of the s_content sheet can be ignored. It's a left over from a previous version of unit priority no longer used. The s_content table is still used. 
4. Save your settings to the database.
    - `python bk_db_tools.py --importxlsx input/settings/s_other.xlsx`

s_artifacts.xlsx and s_tier_lists.xlsx work in a similar manner. For further information see [Artifact Management](#Artifact-Management) and [[Tier Lists|SummoneRs-War:-Reports#tier-lists]]  [Tier Lists](#Tier-Lists)
