A posting list contains a sorted list of object ids / value for a given Entity, Attribute.

Posting List gets stored on RocksDB, with a composite key: `Attribute, Entity`. RocksDB stores keys in lexicographically sorted order, so this allows all the entities for a given attribute to be stored closer to each other.

Both internal id `_uid_` and external id `_xid_` constitute posting lists, and can be queried like all the other posting lists.

If a posting list is too big (for e.g. `_uid_`, `_xid_`, `name` etc.), it can be further divided into shards. The shard division is done based on the composite key, hence each shard would contain a chunk of consecutive keys. Shard `Si+1`'s first key would thus be sorted just after Shard `Si`'s last key.