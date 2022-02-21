## Maps or Dictionaries

Maps also called dictionaries are data structures that have a key and a value associated with each key.

Accessing any element on a map/dictionary is O(1) time complexity.

The keys of a map are a set.
A set is a data structure that can only contain unique values. Therefore the keys in a map/dictionary are guaranteed to be unique.

Maps and sets are unordered. They are ideal when we want to access elements randomly.

## Hashing

Hashing is the process to create keys for values that we want to save.
Does hashing always have to produce an integer? Why? To use it as an array index?

If the hashing for two different values produces the same key we have a collision.
Collisions can be handled by changing the hash function (rehash) so the key produced is different or by using buckets.
When using Buckets we are going to store a list of values for each key. 
If for example, our hashing function is to use the remaining of the division by 5:


| Input | Hash   | Key   |
|-------|--------|-------|
|  4    | 4 % 5  |  4   |
|  5    | 5 % 5  |  0   |
|  9    | 9 % 5  |  4   |


Then we would have a map like this:
```
{
 4: [4, 9],
 0: [5]
}
```

The use of hash and maps allow making algorithms more efficient because they allow reducing near to O(1) the time complexity of the lookup of any value. By calculating the hash value and using it as an index in an array.