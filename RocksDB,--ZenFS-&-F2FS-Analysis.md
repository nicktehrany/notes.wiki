These are my notes on analyzing and understanding the details of each of these applications, their implementations, and how we can purposely trigger certain events (mainly GC). Additionally, how can we extract information about GC, counters, how often and when it gets triggered.

## RocksDB

### Overview

Rocksdb uses __memtables__ which buffer writes in memory before being flushed to an __sstfile__ on the storage device. Any reads/writes go directly to the memtable<sup>[1](#footnote1)</sup> first before any other sstable<sup>[2](#footnote2)</sup>. Once such a memtable is full, a background thread will flush it to the next level SST, and then the memtable is destroyed (as it's replaced by another). For this writes can be optionally also placed into a logfile WAL (for consistency), which is a sequentially written file on the storage device.

However, memtables can also be flushed before they are full (see [here](https://github.com/facebook/rocksdb/wiki/MemTable#flush)). When a memtable is being flushed, it is turned into an immutable memtable and is inserted into the flush pipeline <sup>[3](#footnote3)</sup>. Recall, compaction is done by background threads, which is why it is added to the pipeline, such that new writes can be accepted and there is no stall. The WAL is flushed to the device after every user write, such that the state of the memtable can always be recovered after a crash. Duplicate or removed keys are also removed during compaction when the memtable is written to an L0 SST.

Reads are served from and LRU cache of blocks (see [here](https://github.com/facebook/rocksdb/wiki/RocksDB-Overview#block-cache----compressed-and-uncompressed-data)).

Garbage is also removed the same way compaction is done, with a background thread on compaction.

## ZenFS

## F2FS

## References

<a name="footnote1">1</a>: RocksDB - MemTable, https://github.com/facebook/rocksdb/wiki/MemTable

<a name="footnote2">2</a>: RocksDB - High Level Architecture, https://github.com/facebook/rocksdb/wiki/RocksDB-Overview#3-high-level-architecture

<a name="footnote3">3</a>: RocksDB - Memtable Pipeline, https://github.com/facebook/rocksdb/wiki/RocksDB-Overview#memtable-pipelining
