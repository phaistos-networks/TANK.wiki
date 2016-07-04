TANK will operate in either standalone mode, or in cluster/distributed-data mode.
Currently, standalone mode is implemented and works; support for clusters will be provided later.

#### Standalone Mode
In this mode, you need to specify the _base topics directory_ command line option
```bash
$> ./tank -p /data/TankTopics/
```

In that base directory, you can create a directory for every topic - the directory should be named after the topic.
```bash
$> ls /data/TankTopics/
ads_clicks  alerts  notifications  orders
```

Within each directory(topic), you can create directories for however many partitions you want that topic to have. You need to make sure that they are ordered, starting from 0 and incrementing by 1, otherwise Tank will report a startup error.

```bash
$> ls /data/TankTopics/orders/
0  1  2  4  5
```

You can optionally create a file in any of partition directory named `config`, and in there you can specify key-value configuration options that override the topic options, which can also be specified in a file named config in the the topic directory.

The config file contains key=value declarations, each in its own line.
```bash
$> cat /data/TankTopics/orders/0/config
limits.segments.count=0
limits.segments.size=0
index.interval=4096
limits.segment.size=16777216
limits.index.size=67108864
```

Available configuration options include:
- `limits.segments.count`: Maximun number of immutable segments per partition. If this not 0, and the number of such segments is greater than that number, however many oldest segments will be removed to comply with this limit.
- `limits.segments.size`: Maximum aggregate file size of all immutable segments per partition. If this not 0, the that sum is greater than that number, however many oldest segments will be removed to comply with that limit.
- `limits.segment.size`: If the current mutable segment file size reaches this value, it will become immutable and will be added to the list of tracked immutable segments, and a new append-only segment will be created.
- `index.interval`: Every more than that many bytes have been added to the current append-only segment, a new index entry will be added that maps an absolute sequence number to an absolute physical file offset. The lower the number, the more accurate the resolution of sequence numbers of file offsets, and potentially the excess data for partial bundles that would be need to be transferred to clients and other replicas, but the larger the index file will get.
- `limits.index.size`: if the current's segment index size exceeds that many bytes, Tank will roll to a new segment

