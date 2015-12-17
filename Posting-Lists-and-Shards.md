# Posting List
A posting list contains a sorted list of object ids / value for a given Entity, Attribute.

Posting List gets stored on RocksDB, with a composite key: `Attribute, Entity`, in that order. RocksDB stores keys in lexicographically sorted order, so this allows all the entities for a given attribute to be stored closer to each other. Generally, all the posting lists for a given `Attribute` would thus be stored on the same server.

`Attribute, Entity -> Sorted list of Entity ids / Value`

Both internal id `_uid_` and external id `_xid_` are treated as attributes and constitute posting lists. They can be queried like all the other attributes.

# Shard
A shard is composed of all the posting lists for a bunch of `Attribute`s. Typically, all the posting lists for an `Attribute` would be present in the same shard. However, if placing all the posting lists for some `Attribute` can cause the shard to go over a certain threshold size (for e.g. `_uid_`, `_xid_`, `name` etc.), posting lists for the same `Attribute` can be divided among multiple shards.

When an `Attribute` is divided among multiple shards, the keys would still be lexicographically sorted. Thus, a Shard `Si+1`'s first key for Attribute A, would be sorted just after Shard `Si`'s last key for Attribute A.

# Implementation

Posting List concept sits at the core of DGraph. It's designed keeping performance and concurrency in mind.

## Mutations
In addition to being written to a Commit Log, Mutations to posting lists get stored in 3 layers in-memory.

```
L0: Immutable sorted list of Entity ids / Value, stored persistently in RocksDB
L1: Map of index -> Value, used for Replace instructions
L2: Overlay of Add / Delete instructions based off indices corresponding to L0
```

These 3 layers together provide a way to do random accesses to any index, over a **sorted-looking** list. The cost of adding a mutation is `O(log N + log M), where N = number of elements in L0, and M = number of elements in L2`.

If a posting list has one or more mutations, it's considered **dirty**.

## Merge
Periodically, we'll pick a dirty posting list and merge it's mutations into layer L0, and write that out to RocksDB along with the latest `timestamp`. This process is termed `Merging`. Merging ensures that we don't need to rewind back too much into Commit Logs to figure out the missed mutations, when we need to `Initialize` a posting list.