A working folder _(WorkDir)_ is a folder on the user's disk/filesystem, for the contents of which a list of digests (file checksums) is calculated. The newly created [[database | Veretino-Database]] by default (if writing is possible) is also placed in the root of this folder.

The presence of a database file should not limit the use of the folder in any way. On the contrary, a copied or transferred folder containing a ready-made list of checksums (db) will allow to check its integrity in a new location or device.

The _WorkDir_ may contain several Veretino-Db files. Each of them may, for example, contain different filtering rules or differ in the Hash algorithm used.

If the db file could not be written to the _WorkDir_ (the disk/path was full/read-only), then an attempt will be made to save the file in a backup location (user's Desktop). In such a database, an explicit path to the Working Folder will be defined, and it will be possible to work with it regardless of the current location of the db file.
