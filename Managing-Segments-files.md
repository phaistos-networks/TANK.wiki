Each partition has a current (read/write) segment, and zero or more immutable segments. Each segment is comprised of a log file and an index file.

If the index file is missing or is empty but shouldn’t be, Tank will retry to rebuild the index from the log file. 

You can also use tank to verify segment log files, using:

```bash
$> tank verify DataFiles/topic/partition/*
```

This will scan all provided segment files(logs and indices), making sure they are valid. 
Note that if you try to verify the current segment files, it may fail because it may be currently updated ; retry or stop tank and verify it.