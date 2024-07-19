The [[Veretino database | Veretino-Database]] stores the relative paths where files are located in the "working" folder. These paths are the main elements of the database: File Items. Each File Item is assigned its corresponding values: Size, Status, Checksum, ReChecksum.

## Status
Each file item has a certain status, which is displayed in the Status column. Based on this status, user can perform certain actions with a file item, as well as receive relevant information.

#### ready...
The file is available for verification, which has not yet been done.

#### match
The file was successfully verified (the calculated checksum matched the one stored in the database).

#### not match
The calculated checksum did not match the one in the database (the current file data is different).

#### new file
A file was found in the working folder that was not there before.

#### missing
The database contains the path to a file that is not currently on disk.