# What is TidesDB? 
TidesDB is a passion project started by the lead maintainer Alex Gaetano Padula. It is a time-series log structured storage engine designed and engineered from the ground up.  It allows for fast writes, reads, iteration and column organized key value storage.  

# How is TidesDB different?
TidesDB is different from most log structured type engines in that it does not use a tiered or leveled approach for storing disk sstables.  TidesDB tries to simplify some of the complexities with log-structured-merge tree's.  

# Little run down

![Screenshot from 2025-01-10 20-26-54](https://github.com/user-attachments/assets/1ac736f3-0901-44a3-b1d3-5cd6e4969c64)

Data is stored in column families.  You store key value pairs.  Each column family is contained in its own directory under the main configured database directory.  When using TidesDB you can choose a hash table or skip list memory table.  Once this memory table get's to your configured threshold size in bytes the key value pairs are flushed to disk sorted or not, depending on memtable.  A flush operation for a column family generates a new sstable with a unique name.  This sstable takes priority over the older ones for existing keys. 

![Screenshot from 2025-01-10 20-36-18](https://github.com/user-attachments/assets/38f15cca-2a19-43c8-8b3e-c6fede119023)

Each column family has a write ahead log which contains the state of your memtable.  Each operation is written to WAL before memtable.  The WAL is truncated on flush.  The WAL is also replayed on TidesDB start up for each column family. 

Column family sstables can be compacted manually using multi-threaded compaction which will pair and merge all your sstables in a column family, or in the background partially, incrementally and automatically based on configured conditions.  A compaction uses step merge operations to merge pairs of sstables expiring keys if ttl is set, removing tombstoned values and merging older key value pairs, whilst trying to achieve a sorted block layout within the new merged sstable.  

![Screenshot from 2025-01-10 20-27-27](https://github.com/user-attachments/assets/aa959305-70e1-4de3-9ba4-a5aa882afcdf)

Again TidesDB is meant to be simple in it's approach but offer with that lot's of expression for the user and internally with it's certain policies.  This provides a durable, fast and consistent experience.  