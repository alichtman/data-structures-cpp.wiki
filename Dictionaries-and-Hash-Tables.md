## Dictionaries

Can be implemented with: Binary Tree, BST, AVL, B-Tree

All keys must be unique

|     Methods     |   Data Struct     |   Data Struct    |
|      ----       |     ----         |    ----      |
| insert(K key, V val)  |  O(1)   |     Amortized O(1)     |
| remove(K key)   |  O(1)  | O(1)  |
| find(K key)     |  O(1)   |     Amortized O(1)     |


You can access elements in a map with the `[]` operator, just like arrays and vectors, but you have to be careful. If key doesn’t exist in the map, m[key] will create a default value for the key, insert it into m and then return a reference to it. Because of this, you can’t use `[]` on a const map.

For each `key_val` in `map`, do...
```cpp
map<int, string> map;
for (std::pair<const int, string> & key_val : map)
{
    cout << key_val.first << ", " << key_val.second << endl;
}
```

Memoization is an optimization technique that stores the result of expensive function calls and returns a cached result when the same inputs occur again.