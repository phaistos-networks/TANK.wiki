Each partition has a current (read/write) segment, and zero or more immutable segments. Each segment is comprised of a log file and an index file.

If the index file is missing or is empty but shouldn’t be, Tank will retry to rebuild the index from the log file. 

You can also use tank to verify segment log files, using:

```bash
$> tank verify topic/partition/*log
```

This will scan all provided log files, making sure they are valid. 
Note that if you verify the current segment’s log (*.log file) it may fail because it may be currently updated ; retry or stop tank and verify it.