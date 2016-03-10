We're happy to announce launch of v0.2 of DGraph. This version focuses on two things:
- mutations via GraphQL and
- the distributed aspect -- allowing you to shard your data, and serve it via multiple servers.

There're a few changes in how v0.2 runs. We have isolated UID (Internal Unique IDs) and XID (External IDs) posting lists in their own RocksDB directory. This allows us for distributed data loading, as we'll see below.

There're multiple ways to run DGraph.

## Prerequisites
We're using Go 1.6, but it should work with earlier versions just as well.

Before installing DGraph, you need to install RocksDB. Here're the instructions, based on Dockerfile. 
```
$ sudo apt-get update && sudo apt-get install -y --no-install-recommends \
	git \
	libbz2-dev \
	libgflags-dev \
	libsnappy-dev \
	zlib1g-dev
$ git clone --branch v4.2 https://github.com/facebook/rocksdb.git
$ cd rocksdb && make shared_lib && sudo make install
# Also set export LD_LIBRARY_PATH="/usr/local/lib" in your ~/.bashrc
```

## Quick hands on with DGraph
If you want to get a feel for how DGraph would run in a distributed fashion, clone our `benchmarks` repository, which contains DGraph loaded [Freebase Film data](http://www.freebase.com/).
```
# First install LFS https://git-lfs.github.com/
$ git clone https://github.com/dgraph-io/benchmarks.git
# Note that this repository is over a Gig.
$ cd benchmarks/rocks
$ tar -xzvf uids.async.tar.gz -C $DGRAPH_DIR
$ tar -xzvf postings.tar.gz -C $DGRAPH_DIR
# You should now see directories p0, p1, p2 and uasync.final. The last directory name is unfortunate, but made sense at the time.
```

## Not much existing data: Run single standalone server (testing purposes)