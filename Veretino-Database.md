## Format
The Veretino database is a JSON-formatted text file with **_.ver_** or **_.ver.json_** extension.\
(_Since version 0.6.0 the **.ver** file is compressed: internally it is a zip archive containing a JSON file.)_\
This file is placed in the root of the [[working folder | Working-Folder]] (_by default_) and contains a list of paths, checksums and various metadata.\
It is based on an Array of json Objects (Dictionaries), of which there must be at least two.

[<img align="left" src="https://github.com/artemvlas/veretino/blob/main/screenshots/veretino_db_format_example.png" alt="drawing" width="200">](https://github.com/artemvlas/veretino/blob/main/screenshots/veretino_db_format_example.png)

1. The first Object is the **Header**,\
which contains metadata: used algorithm, timestamps, filtering rules, working folder path, etc.
2. The second Object contains the **Main Data**:\
a list of file paths and the corresponding checksums.
3. The third Object is **optional** and is added when additional data needs to be written.\
For example, a list of Unreadable files.

\
If the formatting is respected, the content can be edited in a text editor, although this is not recommended.\
_If you decide to edit this file manually, be sure to make a backup copy first._

### Header (Metadata)
**DateTime**: the value contains timestamps, separated by commas and spaces, when the database was created, updated, and verified. Format: _"Definition: Year/Month/Day Hours:Minutes"_

For example, _"Created: 2021/03/27 08:53, Updated: 2023/11/09 22:29"_

**Hash Algorithm**: the algorithm that was used to calculate the list of checksums. It is the same for the entire list of files. If this key is missing, the program will try to determine it automatically based on the length of the first checksum string.

**Flags**: the value stores additional Attributes. In the current version (0.5.1) there is only one flag available: **const**. It is added if the "Deny Changes" option was enabled when creating the DB. If this flag is present, Veretino will define this db as read-only and disable the modification functionality.
If you need to be able to change the database, you can remove this flag in any text editor.

**Ignored/Included**: the value contains a string listing file extensions (separated by spaces or commas) that were respectively ignored or included in the database. New files can only be added to this database based on this filter. If there is no such key in the Header, then the filtering rules for this database are not applied.

**WorkDir**: if this key is missing or has the value "Current" (or any other string that does not contain '/' symbol), then the parent folder of the database file will be considered the working folder. If this key is present and contains a valid folder path, then it will be considered.

**Total Size**: the total size of the files for which checksums were calculated. If any files from the list are not on disk during a database update, their size will not be taken into account. The program does not use this value to display the Database Status, but calculates a new one based on the current size of the available files.

It is acceptable to add new keys if necessary. The condition is that it must be unique in order to avoid name conflicts: existing keys are searched by approximate matches (starting letters of words).

### Body (Main Data)
This Object (Dictionary) contains the main calculated data.\
The key is the path to the file (relative to the working folder). The corresponding value is its checksum.\
The list can contain checksums of only one type: calculated by the same hash algorithm.\
Based on this data, [[File Items | File-Item]] are created.


### Additional Object (optional)
If unreadable files appear (for example, due to lack of access permissions), the “Unreadable files” key is added to the third Object.
It is assigned a json array with a list of paths to these files.

It is also possible to place other additional data here by adding new keys to a third object.\
If there is no need to store such information, this object also does not need to be created.
