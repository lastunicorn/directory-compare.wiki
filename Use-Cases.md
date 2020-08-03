# Pot

## Create Pot
* **actor**: user
* **action**: create a pot
* **data provided**:
  * pot's name
  * target location (optional)
* **main scenario**:
  * verify that a pot with the same name does not exist already.
  * create the pot
  * return success
* **alternate scenario**:
  * if pot already exists -> return error

## View all Pots
* **actor**: user
* **action**: request the list of pots
* **main scenario**:
  * retrieve info about all the pots
  * display them to user

## Get Pot
* **actor**: user
* **action**: request a specific pot
* **main scenario**:
  * retrieve the pot with the specified name
  * display it to the user

# Snapshot

## Create Snapshot
* **actor**: user
* **action**: create a snapshot
* **data provided**:
  * pot's name
* **main scenario**:
  * open the pot
  * start a disk analysis
  * return a promise for progress monitoring
* **alternate scenario**:
  * If pot does not exist -> display error.

## Get Snapshot
* **actor**: user
* **action**: request the list of snapshots for a pot
* **data provided**:
  * pot's name
* **main scenario**:
  * retrieve all the snapshots for the specified pot
  * display them to user

## Import Snapshot
* **actor**: user
* **action**: import a snapshot into a pot
* **data provided**:
  * source snapshot file name
  * destination pot's name
* **main scenario**:
  * load the snapshot from file
  * retrieve the pot specified by the snapshot
  * if pot does not exist, create the pot with the name and target path specified by snapshot
  * add snapshot to the pot
* **alternate scenario**:
  * if pot specified by the snapshot does not exist -> create the pot with the name and target path specified by snapshot
  * add the snapshot to the pot
* **alternate scenario**:
  * if existing pot has different target than the one specified by the snapshot -> display error

# Black List
## Add Black List
## Get Black List
## Remove Black List

# Other
## Compare Snapshots
## Find Duplicates
## Remove Duplicates
