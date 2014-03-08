Backing up an Event Store database is straightforward, however relies on having the steps carried out in the correct order as detailed below.

##Backing up a database

1. Copy `*.chk` to the backup location.
1. Copy all remaining files and directories to the backup location.

##Restoring a database

1. Copy `writer.chk`, and rename the copy `truncate.chk`
1. Copy all files to the desired location.

##Differential backup

Most data is stored in "chunk" files, named `chunkX.Y`, where X is the chunk number, and Y is the version of that chunk file. As the Event Store scavenges, it creates new versions of scavenged chunks which are interchangeable with older versions (but for the removed data). 

*Consequently, it is only necessary to keep the file whose name has the highest `Y` for each `X`, as well as the checkpoint files and the index directory (to avoid expensive index rebuilding).*