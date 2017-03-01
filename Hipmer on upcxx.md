# Hash Table Construction #

Hipmer implements its own mailboxes for remotely generated hashtable inserts using puts and atomic fetch-add. UPC does not expose gasnet's AM's but UPC++ does. It would seem to make sense to leverage these (upcxx::rpc) instead of hipmer rolling its own.

```
#!c++
for(kmer: kmerlist) {
  int owner = hash(kmer) % upcxx::rank_n();
  upcxx::rpc(owner, [=]() {
    kmer_table_insert(kmer);
  });
  upcxx::progress();
}
```

If `upcxx::rpc` is implemented naively (one AM per rpc), then spewing zillions of tiny messages this way will probably suffer from high overhead per message. Can we make `upcxx::rpc`
 automatically start bundling when it detects this use-case? With immediate mode AM's we can. If the immediate AM fails, then we know the system is full of messages so we defer the user's message into a bundle. As resources come back, we'll have meatier messages to send. For gasnet conduits that are credit based (ugni) this works well because we will quickly exhaust credits and immedate AM will fail locally thereafter. Other types of AM implementations may fair much worse like shared receive buffers that always require a remote atomic to determine if there is space.

If we don't want to rely on immediate AM failure to signal bundling, then we expose a new `upcxx::bulk_rpc`. It would have the same signature as `upcxx::rpc` but will incur the higher latency of deferring sends into bundles at the gain of reduced per-message overhead. It is reasonable to assume users will know if their messages will benefit from bulk-mode upfront. Regular `upcxx::rpc` would retain the naive implementation to achieve best possible latency. This need not become "core" upcxx since it could conceivable be written on `upcxx::rpc`, though we would forfeit possible optimizations of giving bulk-rpc's custom AM handlers (but I can't think of any huge wins).

# Contig Extension (walk_left, walk_right) #

## 1. Overlapping CAS for multiple contigs ##
```
#!c++
// blocking
void walk_left(contig_t contig) {
  kmer_t kmer = contig.seed_kmer();
  while(1) {
    kmer_t left_kmer = left_of(kmer);
    global_ptr<int> left_flag = flag_of(left_kmer);

    int was = upcxx::atomic_cas(left_flag, UNUSED, USED);

    if(was == USED)
      break;
    contig.add_kmer(left_kmer);
    kmer = left_kmer;
  }
}

// non-blocking
future<> walk_left_nb(contig_t contig, kmer_t kmer = contig.seed()) {
  kmer_t left_kmer = left_of(kmer);
  global_ptr<int> left_flag = flag_of(left_kmer);

  future<int> was = upcxx::atomic_cas_nb(left_flag, UNUSED, USED);

  return was.then([=](int was) {
    if(was == USED)
      return future_ready();
    else {
      contig.add_kmer(left_kmer);
      return walk_left_nb(contig, left_kmer);
    }
  });
}

// use of non-blocking for concurrent contig processing
vector<future<>> all;
for(int i=0; i < contig_n; i++)
  all.push_back(walk_left_nb(contigs[i]));
upcxx::wait_all(all);
```

## 2. Ditch CAS, Use RPC ##

```
#!c++
void walk_left_rpc(contig_t contig, kmer_t kmer = contig.seed()) {
  kmer_t left = left_of(kmer);
  upcxx::rpc(owner_of(left), [=]() {
    int *local_flag = /*find "left" kmer's local flag*/;
    if(*local_flag == UNUSED) {
      *local_flag = USED;
      contig.add_kmer(left); // this has to be "distributed safe"
      walk_left_rpc(contig, left);
    }
  });
}
```

# Contig Merging #

This uses upc_lock's heavily. Grabs 3 locks at a time, the one for this contig, its left, and right neighbors. Once locks acquired, decide how to merge the contigs, with some cases involving abort and retry.

Providing a future-based `upcxx::lock_nb` could allow lock acquisition overlap for processing multiple contigs concurrently.

Also, extending lock semantics to return data from lock owner if the lock succeeds would also eliminate extra trips over network. This would be an easy win for AM-based locking. Easy to implement on `upcxx::rpc`.