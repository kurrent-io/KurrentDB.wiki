> For Event Store cluster, we only need to back up **one instance** of the Event Store cluster.

##Backing up a Event Store cluster

1. Copy `*.chk` to the backup location.
1. Copy all remaining files and directories to the backup location.

##Restoring a database

1. Copy `chaser.chk`, 
1. Rename the _copy_ to `truncate.chk`
1. Copy all files (except `truncate.chk`) to the desired location.