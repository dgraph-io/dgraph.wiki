We're happy to announce launch of v0.2 of DGraph. This version focuses on two things:
- mutations via GraphQL and
- the distributed aspect -- allowing you to shard your data, and serve it via multiple servers.

There're a few changes in how v0.2 runs. We have isolated UID (Internal Unique IDs) and XID (External IDs) posting lists in their own RocksDB directory. This allows for distributed data loading, as we'll see below.