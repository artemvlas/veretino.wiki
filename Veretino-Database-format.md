The Veretino database is a JSON-formatted text file with a _.ver_ or _.ver.json_ extension.\
It is based on an Array of json Objects (dictionaries), of which there must be at least two.

<img align="left" src="https://github.com/artemvlas/veretino/blob/main/screenshots/veretino_db_format_example.png" alt="drawing" width="200">

1. The first Object is the **Header**,\
which contains metadata: timestamps, filtering rules, working folder path, etc.
2. The second Object contains the **Main Data**:\
a list of file paths and the corresponding checksums.
3. The third Object is **optional** and is added when additional data needs to be written.\
For example, a list of Unreadable files.

\
If the formatting is respected, the content can be edited in a text editor, although this is not recommended.



