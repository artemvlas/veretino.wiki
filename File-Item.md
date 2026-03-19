The [[Veretino database | Veretino-Database]] stores the relative paths where files are located in the [[working | Working-Folder]] folder. These paths are the main elements of the database: File Items. Each [[File Item | File-Item]] is assigned its corresponding values: Size, Status, Checksum, ReChecksum.

## Size
The size of the file associated with the Item. The database does not store this value. The program receives the current value from the file system while opening (parsing) a list of files. In database view mode, the program does not monitor file changes in real time. Therefore, the assigned size remains unchanged until the next time the list is opened.

## Status
Each file item has a certain status, which is displayed in the Status column. Based on this status, user can perform certain actions with a file item, as well as receive relevant information.

<img src="https://github.com/artemvlas/veretino/blob/main/res/icons/generic/notchecked.svg" width="16"> **unchecked**\
The file is available for verification, which has not yet been done.

<img src="https://github.com/artemvlas/veretino/blob/main/res/icons/generic/outdated.svg" width="16"> **modified**\
The same, but the file modification date (according to the file system) has been changed.

Such files are more likely to have been changed and therefore, during verification, will have checksums that are different from those stored.
For convenience, they can be checked separately, without doing a full verification.

Checking the date modified is performed during db parsing if the "Consider Date Modified" option is enabled in the settings.
An additional condition for assigning this Status is either the DB has never been updated, or the presence of a stored Verification date (activated by enabling the corresponding setting and performing a full verification).

<img src="https://github.com/artemvlas/veretino/blob/main/res/icons/generic/matched.svg" width="16"> **match**\
The file was successfully verified (the calculated checksum matched the one stored in the database).

<img src="https://github.com/artemvlas/veretino/blob/main/res/icons/generic/mismatched.svg" width="16"> **not match**\
The calculated checksum did not match the one in the database (the current file data is different).

<img src="https://github.com/artemvlas/veretino/blob/main/res/icons/generic/new.svg" width="16"> **new**\
A file that is not in the database but is present in the working folder.\
If the database has filtering configured, then all new files must meet the conditions of this filter. Other files are ignored.

<img src="https://github.com/artemvlas/veretino/blob/main/res/icons/generic/missing.svg" width="16"> **missing**\
The database contains the unavailable file path: the file has been moved or is not currently on disk.

<img src="https://github.com/artemvlas/veretino/blob/main/res/icons/generic/added.svg" width="16"> **added**\
The newly added file item with checksum.\
It is assumed that such a file does not require additional verification.

<img src="https://github.com/artemvlas/veretino/blob/main/res/icons/generic/removed.svg" width="16"> **removed**\
The File Item removed from the list. This could be a user-deleted "Missing" item, or the queued one that became unavailable during the adding process.

<img src="https://github.com/artemvlas/veretino/blob/main/res/icons/generic/update.svg" width="16"> **updated**\
Mismatched checksums can be updated by the user. Such file items have the "updated" status.

<img src="https://github.com/artemvlas/veretino/blob/main/res/icons/generic/locked.svg" width="16"> **no permissions**\
The file does not have read permissions for the current user. Data integrity verification for this Item is not available.

<img src="https://github.com/artemvlas/veretino/blob/main/res/icons/generic/imported.svg" width="16"> **imported**\
The checksum was imported from an existing [[Branch | Branch]] or digest file.\
Data integrity has not yet been checked in the current session. The Item is ready for verification, just like one with the **'unchecked'** status.

<img src="https://github.com/artemvlas/veretino/blob/main/res/icons/generic/moved.svg" width="16"> **moved**\
If both new and missing paths were discovered during parsing, it becomes possible to analyze the probable movement of items.\
If the newly calculated checksum is already among the missing items, the item will be considered _'moved'_, and the previously missing item will receive the **'moved out'** status.

<img src="https://github.com/artemvlas/veretino/blob/main/res/icons/generic/unreadable.svg" width="16"> **read error**\
Failed to read this file due to disk or file system error.

<img src="https://github.com/artemvlas/veretino/blob/main/res/icons/generic/queued.svg" width="16"> **queued**\
The file has been added to the queue for checksum calculation.

<img src="https://github.com/artemvlas/veretino/blob/main/res/icons/generic/processing.svg" width="16"> **calculating...**\
A new checksum is currently being calculated.

<img src="https://github.com/artemvlas/veretino/blob/main/res/icons/generic/processing.svg" width="16"> **verifying...**\
A checksum is currently being calculated to check against the one in the database.

## Checksum
The checksum that was calculated for this file and added to the database.

## ReChecksum
If during verification the newly calculated checksum does not match the stored one, it is displayed in the ReChecksum column. The ReChecksum can be used to update the stored one. If this is not done, the ReChecksum will not be saved.

## Elapsed (v0.7.0+)
Displays the time spent on hashing. If less than one millisecond was spent, a value of **0 msec** is displayed.

## Speed (v0.7.0+)
Average speed of the hashing process calculated based on file **Size** and **Elapsed** time.