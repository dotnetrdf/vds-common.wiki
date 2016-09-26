[Home](Home) > [Filters](Filters) > Bloom Filters

# Bloom Filters

A [Bloom Filter](http://en.wikipedia.org/wiki/Bloom_filter) is a memory efficient data structure for determining whether items have previously been seen.  It is a probabilistic data structure and as such does not guarantee completely accurate answers.  However it is useful in that while it may return false positives it is guaranteed to never return false negatives.  This makes it particular useful for applications such as doing duplicate item removal where you don't mind if you accidentally discard some non-duplicates.

A bloom filter consists of some number of bits (usually referred to as `m`) and some number of hash functions (usually referred to as `k`).  To check whether an item exists in the filter the `k` functions are applied to the item and their results mapped to some subset of the `m` bits, if all the relevant bits are set then the item is considered to be present in the filter.  If any bit is not set then the item can't have previously have been added to the filter thus a negative result is always authoritative and guaranteed to never be a false negative.

However because there are limited bits and the hash functions are likely not perfect (and there is a limited number of them) there will always be some items which hash to reference the same subset of the `m` bits and thus false positives may be returned.

The behaviours with regards to false positives is in part dependent on the number of bits and hash functions (and choices thereof).  It is perfectly possible (though highly ill-advised) to construct a filter which hashes all items to the same bits and thus has a 100% false positive rate once the filter has an item added to it.

Note that a basic bloom filter does not actually store the items itself which is why it is so memory efficient.

## Choosing Parameters

Often it is desirable to have a bloom filter with a known false positive rate and the calculations around this are
optionally available in the library if you want to use them.  In order to calculate the desired `m` and `k` values the library needs to know how many distinct items are expected (known as `n`) and the desired false positive rate (known as `p`).

The expected number of distinct items `n` does not need to be known accurately but the better the estimate you can give the more accurately the library can calculate an appropriate filter size to give the desired false positive rate.  It is generally better to over-estimate this number as over-estimating will lead to a better than requested false positive rate while under-estimating will lead to a worse than expected false positive rate.

The false positive rate `p` may be expressed as a double in the range `0 < p <= 1` where values closer to zero are lower false positive rates.  Alternatively you may express it as an integer in the range `p >= 1` where `p` is interpreted as a 1 in `p` false positive rate, so `p = 100000` implies a 1 in 100,000 false positive rate.

To calculate the parameters for a bloom filter with the desired false positive rate you can use the static methods in the `BloomUtils` class:

```csharp

// Get parameters for a filter that expects to see 10,000 distinct items and for which 
// we want a 1 in 100,000 false positive rate
IBloomFilterParameters parameters = BloomUtils.CalculateBloomParameters(10000, 100000);

```

Parameters are represented by the `IBloomFilterParameters` class, this provides two properties `NumberOfBits` and `NumberOfHashFunctions` that tell you the configuration that should be used for the bloom filter.

Once you have calculated parameters you can then either pass these directly to some of the implementations or use the information provided to manually construct an appropriate filter.

It is also possible to calculate the actual false positive rate for a bloom filter provided that you known its parameters and how many items you've added to it so far:

```csharp
// Calculate our error rate so far assuming we've added 1000 items to the filter
double errorRate = BloomUtils.CalculateErrorRate(1000, parameters);
```

## Bloom Filter API

Bloom filters are implemented as the `IBloomFilter<T>` interface which provides three methods.  The `MayContain(T item)` method is used to determine whether an item may have previously been added to the filter.  We explicitly call this method `MayContain` rather than `Contains` to be clear about its behaviour.  The `Add(T item)` method is used to add items to the filter.  Finally the `Clear()` method resets a filter to a default state as if it had not seen any items.

This interface also extends the `IBloomFilterParameters` interface so once you have a bloom filter you can always find out the parameters it was created with.

For example let's create a bloom filter, this requires us to specify the number of bits and to provide the hash functions to be used:

```csharp
// Create a bloom filter
IBloomFilter<String> filter = new NaiveBloomFilter(100, new Func<String,int>[] 
  {
    s => s.GetHashCode(),
    s => s.ToCharArray().FirstOrDefault().GetHashCode(),
    s => s.ToCharArray().LastOrDefault().GetHashCode()
  });
```

In this example we use 100 bits and use three hash functions, one that just uses the hash function of the type, one that uses the hash of the first character and one that uses the hash of the last character.  Here we are using the `NaiveBloomFilter` which gives you full control over the number of bits and the hash functions used, there are more sophisticated implementations available which are detailed later on this page.

The choice of hash functions is important since if you use hash functions with higher collision probabilities then the false positive rate will be higher.

We can now see if an item is present:

```csharp
// Check if an item is present
bool mayContain = filter.MayContain("test");
```

The `MayContain()` method returns `true` if the given item may have previously been added to the filter and `false` if it has never been added to the filter.

Or we can start adding items:
```csharp
// Add an item to the filter
bool newlyAdded = filter.Add("test");
```

Here the `Add()` method returns `true` if the item was not previously seen by the filter and `false` if it may previously have been added.

## Implementations

The library provides the following implementations of the `IBloomFilter<T>` interface:

| Implementation | Storage | Hashing Strategy |
|:---------------|:--------|:-----------------|
| `NaiveBloomFilter` | Array | User controlled |
| `SparseNaiveBloomFilter` | [Sparse Array](SparseArrays) | User controlled |
| `FastBloomFilter` | Array | User provides two hash functions, these are then used to provide the necessary `k` hash functions using the technique from the [Less Hashing, Same Performance: Building a Better Bloom Filter](http://citeseer.ist.psu.edu/viewdoc/download;jsessionid=4060353E67A356EF9528D2C57C064F5A?doi=10.1.1.152.579&rep=rep1&type=pdf) paper |
| `SparseFastBloomFilter` | [Sparse Array](SparseArrays) | User provides two hash functions, these are then used to provide the necessary `k` hash functions using the technique from the [Less Hashing, Same Performance: Building a Better Bloom Filter](http://citeseer.ist.psu.edu/viewdoc/download;jsessionid=4060353E67A356EF9528D2C57C064F5A?doi=10.1.1.152.579&rep=rep1&type=pdf) paper |
| `HybridBloomFilter` | Array | User provides some number of hash functions, if this is less than `k` the approach from the [Less Hashing, Same Performance: Building a Better Bloom Filter](http://citeseer.ist.psu.edu/viewdoc/download;jsessionid=4060353E67A356EF9528D2C57C064F5A?doi=10.1.1.152.579&rep=rep1&type=pdf) paper is used to provide the necessary additional hash functions |
| `SparseHybridBloomFilter` | [Sparse Array](SparseArrays) | User provides some number of hash functions, if this is less than `k` the approach from the [Less Hashing, Same Performance: Building a Better Bloom Filter](http://citeseer.ist.psu.edu/viewdoc/download;jsessionid=4060353E67A356EF9528D2C57C064F5A?doi=10.1.1.152.579&rep=rep1&type=pdf) paper is used to provide the necessary additional hash functions |

The choice of implementation will depend on your exact usage requirements, the `FastBloomFilter` is best if you have a relatively simple type and can only provide a couple of hash functions while the `HybridBloomFilter` is best used when you have complex types where you can provide a larger number of hash functions.