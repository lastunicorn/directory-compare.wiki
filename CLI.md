# Pot Management

`pot` - Displays a list of all existing pots.

`pot <pot-name>` - Displays details about the specified pot.

`pot -c <pot-name> -p <target-path>` - Creates a new pot.

`pot -d <pot-name>` - Deletes the pot with the specified name.

# Snapshot Management

`snapshot -c <pot-name>` - Create a new snapshot for the specified pot.

`snapshot -c -p <pot-name>` - Create a new snapshot for the specified pot.

`snapshot -d <snapshot-location>` - Delete the specified snapshot.

`snapshot <snapshot-location>` - Displays the details of the snapshot.

`read <pot-name>` - Create a new snapshot for the specified pot. Short for `snapshot -c <pot-name>`

`blacklist ???` - ???

`import <file-path> <pot-name>` - Imports the snapshot from the specified file into the specified pot. If pot does not exist, it is created.

# Snapshot Location
To locate a file or directory inside a snapshot the following pattern must be used: `pot~snapshot>path`. It contains three important parts:
- `pot` - The name of the pot
- `snapshot` - Identifies the snapshot inside the pot. It can be an index or a date.
  - Optional. If it is not provided, most recent snapshot is assumed.
  - `index` - It is the index of the snapshot in the list ordered by date in descending order. Index zero is the most recent snapshot.
  - `date` - The date when the snapshot was created. The time-of-day component is optional. If time-of-day component is not provided and multiple snapshots exists for the same day, snapshot cannot be successfully identified.
- `path` - The path inside the snapshot, that indicates a directory or file.
  - Optional - If it is not provided, the location represents the entire snapshot.

## Examples:
- `mypot` - The most recent snapshot from mypot.
- `mypot~1` - The snapshot before the most recent one in mypot.
- `mypot~7` - The 8th snapshot counted from the most recent one in mypot.
- `mypot~5>directory/subdirectory/file.extension` - The `file.extension` file existing in the 6th snapshot counted from the most recent one in mypot.
- `mypot~2020-05-12Z15:24:18>directory/subdirectory/file.extension` - The `file.extension` file existing in the snapshot taken at 2020-05-12 15:24:18 in mypot.
- `mypot~2020-05-12>directory/subdirectory/file.extension` - The `file.extension` file existing in the assumed single snapshot taken at date 2020-05-12 in mypot.
- `mypot>directory/subdirectory/file.extension` - The `file.extension` file existing in the most recent snapshot from mypot.

# Analyzes

`compare <pot-name-1> <pot-name-2>` - Compares the last snapshots of the two pots and outputs the results in a directory on disk.

`find-duplicates <pot-name-left> <pot-name-right> <check-file-exists>` - Displays duplicates between the two specified snapshots.

`remove-duplicates ???` - ???