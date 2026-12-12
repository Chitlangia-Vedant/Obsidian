---
topics:
  - Array
  - Math
  - Hash Table
patterns:
  - Design
classification:
  - Unique
---
# [380. Insert Delete GetRandom O(1)](https://leetcode.com/problems/insert-delete-getrandom-o1/)

Implement the `RandomizedSet` class:

- `RandomizedSet()` Initializes the `RandomizedSet` object.
- `bool insert(int val)` Inserts an item `val` into the set if not present. Returns `true` if the item was not present, `false` otherwise.
- `bool remove(int val)` Removes an item `val` from the set if present. Returns `true` if the item was present, `false` otherwise.
- `int getRandom()` Returns a random element from the current set of elements (it's guaranteed that at least one element exists when this method is called). Each element must have the **same probability** of being returned.

You must implement the functions of the class such that each function works in **average** `O(1)` time complexity.

**Example 1:**

**Input**
```
["RandomizedSet", "insert", "remove", "insert", "getRandom", "remove", "insert", "getRandom"]
[[], [1], [2], [2], [], [1], [2], []]
```
**Output**
```
[null, true, false, true, 2, true, false, 2]
```

**Explanation**
```
RandomizedSet randomizedSet = new RandomizedSet();
randomizedSet.insert(1); // Inserts 1 to the set. Returns true as 1 was inserted successfully.
randomizedSet.remove(2); // Returns false as 2 does not exist in the set.
randomizedSet.insert(2); // Inserts 2 to the set, returns true. Set now contains [1,2].
randomizedSet.getRandom(); // getRandom() should return either 1 or 2 randomly.
randomizedSet.remove(1); // Removes 1 from the set, returns true. Set now contains [2].
randomizedSet.insert(2); // 2 was already in the set, so return false.
randomizedSet.getRandom(); // Since 2 is the only number in the set, getRandom() will always return 2.
```

**Constraints:**

- `-231 <= val <= 231 - 1`
- At most `2 * 105` calls will be made to `insert`, `remove`, and `getRandom`.
- There will be **at least one** element in the data structure when `getRandom` is called.
```cpp
class RandomizedSet {
public:
    RandomizedSet() {
        
    }
    
    bool insert(int val) {
        
    }
    
    bool remove(int val) {
        
    }
    
    int getRandom() {
        
    }
};

/**
 * Your RandomizedSet object will be instantiated and called as such:
 * RandomizedSet* obj = new RandomizedSet();
 * bool param_1 = obj->insert(val);
 * bool param_2 = obj->remove(val);
 * int param_3 = obj->getRandom();
 */
```
# Solution
## Requirements Specification

Implement a `RandomizedSet` data structure that supports the following operations:

- `insert(val)`: Insert a value if it does not already exist.
- `search(val)`: Check whether a value exists.
- `remove(val)`: Remove a value if it exists.
- `getRandom()`: Return a random element from the set.

**All operations must take O(1) average time.**
## First Thing to Consider: "Why Is This Difficult?"

- **Just use a Set?** → Cannot access a random element by index.
- **Just use a Vector?** → Searching and removing an element takes O(n).
- **Just use a Hash Map?** → Cannot directly access a random element.

In other words, a single data structure cannot efficiently satisfy all requirements!
##  The Key to Solution: The Combination Approach

**Paradigm Shift: "Let's leverage the strengths of both data structures."**

### What Vectors Are Good At

- Index-based access: O(1)
- Appending elements: O(1) amortized
- Accessing the last element: O(1)
- Random access: O(1)

### What Unordered Maps Are Good At

- Checking whether a key exists: O(1) average
- Searching by value: O(1) average
- Insertion and deletion: O(1) average
- Storing the index associated with each value.

**→ Combine both data structures to complement each other's weaknesses!**

## Design Philosophy: Synchronization of Two Data Structures

```cpp
vector<int> v;
unordered_map<int, int> mp;
```

- `v` → Stores the actual elements.
- `mp` → Stores the mapping of each element to its index in the vector.

For example:

```cpp
v = [10, 20, 30]

mp = {
    10: 0,
    20: 1,
    30: 2
}
```

**Why this combination?**

- `v` enables O(1) random access.
- `mp` enables O(1) average-time searching and index identification.
- By synchronizing both structures, we get the benefits of both.

**Important invariant:**

For every valid index `i`:

```cpp
mp[v[i]] == i
```

This relationship must always hold.

## Design Philosophy for Each Operation

### 1. Search Operation: "Leverage Hash Map"

```cpp
bool search(int val) {
    if(mp.find(val) != mp.end())
        return true;
    return false;
}
```

**Why this works:**

- `unordered_map::find()` checks whether the element exists.
- No need to traverse the vector.
- Average lookup time is O(1).

**Key idea:** Use the hash map whenever you need to search for an element.

### 2. Insert Operation: "Simple Is Best"

```cpp
bool insert(int val) {
    if(search(val))
        return false;

    v.push_back(val);
    mp[val] = v.size() - 1;

    return true;
}
```

**Why this design?**

1. Check whether the element already exists using the hash map.
2. If it exists, return `false` to prevent duplicates.
3. Append the new element to the vector.
4. Store its index in the hash map.

**Why append to the end?**

- Appending to a vector takes O(1) amortized time.
- Updating the hash map takes O(1) average time.

**Important mindset:** Avoid unnecessary operations. Simply append the element and record its position.

### 3. GetRandom Operation: "Leverage Vector's Power"

```cpp
int getRandom() {
    return v[rand() % v.size()];
}
```

**Why does this work?**

- The vector stores all elements contiguously by index.
- Any valid index can be accessed in O(1).
- `rand() % v.size()` generates an index within the valid range.

**Design beauty:** Instead of trying to randomly access elements from a hash map, use the vector's direct index access.

**Note:** This assumes the vector is non-empty. Also, modulo-based random selection can have slight statistical bias.

### 4. Remove Operation: "The Biggest Challenge"

Normally

"Remove an element from the middle of a vector → Shift all subsequent elements → O(n)."

**Solution Idea: "Swap with the Last Element"**

Paradigm Shift:

"If we replace the element to be deleted with the last element, we can remove it without shifting anything!"

```cpp
bool remove(int val) {
    if(!search(val))
        return false;

    auto it = mp.find(val);

    v[it->second] = v.back();
    v.pop_back();

    mp[v[it->second]] = it->second;
    mp.erase(val);

    return true;
}
```

**Step-by-step explanation:**

1. **Check existence**
   ```cpp
   if(!search(val))
       return false;
   ```
   If the element does not exist, there is nothing to remove.

2. **Find its index**
   ```cpp
   auto it = mp.find(val);
   ```
   The hash map gives us the element's position in O(1) average time.

3. **Replace it with the last element**
   ```cpp
   v[it->second] = v.back();
   ```
   Instead of shifting elements, overwrite the target position with the last element.

4. **Remove the last element**
   ```cpp
   v.pop_back();
   ```
   Removing the last element takes O(1).

5. **Update the moved element's index**
   ```cpp
   mp[v[it->second]] = it->second;
   ```
   The last element has moved to the deleted element's position, so update its index in the hash map.

6. **Erase the deleted element**
   ```cpp
   mp.erase(val);
   ```
   Remove the deleted element's entry from the hash map.

**Why this order?**

- We need the original index before modifying the vector.
- We replace the target element before removing the last element.
- We update the moved element's index to maintain synchronization.
- Finally, we erase the deleted element's mapping.

**Important edge case:**

When the element to remove is already the last element, the replacement operation simply assigns the element to itself. After `pop_back()`, the subsequent map update temporarily restores its mapping, and `mp.erase(val)` removes it. The code still works.

## Common Thinking Pitfalls

**Pitfall 1: Trying to solve everything with a single data structure**

→ Develop the mindset of combining multiple data structures.

**Pitfall 2: Using vector's erase() for middle deletion**

→ Learn the swap-with-last technique to avoid shifting elements.

**Pitfall 3: Forgetting to update the moved element's index**

→ Whenever an element changes position, update its corresponding hash map entry.

**Pitfall 4: Incorrect operation order**

→ Preserve the original index and maintain consistency between the vector and hash map.

## Complexity Analysis

| Operation | Time Complexity | Reason |
|---|---|---|
| `search(val)` | O(1) average | Hash map lookup |
| `insert(val)` | O(1) average | Hash map lookup + vector append |
| `remove(val)` | O(1) average | Hash map lookup + vector replacement + pop |
| `getRandom()` | O(1) | Random index generation + vector access |

**Space Complexity: O(n)**

- Vector stores n elements.
- Unordered map stores n element-index mappings.

**Overall:** All operations achieve O(1) average time complexity, with O(n) additional space.

*Note: `unordered_map` operations have O(1) average complexity but can degrade to O(n) in the worst case due to hash collisions. Vector insertion is also O(1) amortized rather than guaranteed O(1) for every insertion.*

## CODE
```cpp
class RandomizedSet {
    vector<int> v;
    unordered_map<int,int> mp;
public:
   
    RandomizedSet() {
    }

    bool search(int val){

         if(mp.find(val)!=mp.end())
            return true;
         return false;

    }

    
    bool insert(int val) {

        if(search(val))
            return false;

        v.push_back(val);
        mp[val] = v.size()-1;
        return true;
    }

    
    bool remove(int val) {

        if(!search(val))
            return false;

       
        auto it = mp.find(val);
        v[it->second] = v.back();
        v.pop_back();
        mp[v[it->second]] = it->second;
        mp.erase(val);
        return true;
    }

   
    int getRandom() {

        return v[rand()%v.size()];
    }
};

```