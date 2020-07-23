# Pot Management

`pot` - Displays a list of all existing pots.

`pot <pot-name>` - Displays details about the specified pot.

`pot -c <pot-name> -p <target-path>` - Creates a new pot.

`pot -d <pot-name>` - Deletes the pot with the specified name.

# Snapshot Management

`read <pot-name>` - Create a new snapshot for the specified pot.

`blacklist ???` - ???

`snapshot <pot-name>` - Displays the details of the last snapshot of the specified pot.

`import <file-path> <pot-name>` - Imports the snapshot from the specified file into the specified pot. If pot does not exist, it is created.

# Analyze

`compare <pot-name-1> <pot-name-2>` - Compares the last snapshots of the two pots and outputs the results in a directory on disk.

`find-duplicates <pot-name-left> <pot-name-right> <check-file-exists>` - Displays duplicates between the two specified snapshots.

`remove-duplicates ???` - ???