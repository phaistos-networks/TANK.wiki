When you [build Tank](Building-Tank), you will also get `tank-cli`. This is a handy command-line interface to Tank brokers. You can use it to consume messages from Tank, produce messages to it, create new topics, run benchmarks, discover partitions, mirror messages across brokers, and in the future the functionality will be extended to support more commands.

You can use
```bash
$> ./tank-cli -h
```
to get started. 

This is an example of using tank-cli to first produce some messages to a partition, and then consume those messages from Tank.

```bash
$> ./tank-cli  -t msgs -b :11011 set first second "third message"
```

```bash
$> ./tank-cli -t msgs -b :11011 get beginning
```

You can keep producing messages to Tank and if the second consume CLI command is running in another session, you will see those messages in your console output (tailing).


You `tank-cli -t topic -b brokerEndpoint command -h` to get more information about a command and its options. For example:
```bash
$> ./tank-cli -t msgs -b :11011 get -h
$> ./tank-cli -t msgs -b :11011 mirror -h
```
