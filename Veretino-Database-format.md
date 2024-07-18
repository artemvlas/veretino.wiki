The Veretino database is a JSON-formatted text file with a .ver or .ver.json extension. It is based on an Array of json Objects (dictionaries), of which there must be at least two.
The first object is the Header, which contains metadata: timestamps, filtering rules, working folder path, etc.
The second Object contains the main data: a list of file paths and the corresponding checksums.
