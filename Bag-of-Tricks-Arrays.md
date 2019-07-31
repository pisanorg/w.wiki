
# Bag of Tricks - Arrays

x

Arrays or `vector` in C++ is the most commonly used data structure. It is fast. We can access an element by its index at `O(1)` time. We can go through all the elements in `O(n)` time. It it is sorted, we can use binary search and find an item in `O(n logn)` time. Arrays are as compact as they can be. There is no overhead.

In C++, use a range based for loop with auto reference when iterating through the array when possible. You can use const auto for safety (but not for efficiency). Reference, `&`, is especially important when iterating through strings and other larger data structures.

```C++
  vector<int> nums{1, 3, 5};
  for (auto &item: nums)
    cout << item << endl;
  vector<string> strs{"yes", "maybe", "no"};
  for (auto &item: strs)
    cout << item << endl;
  string str = "hello world";
  for (auto &item: str)
    cout << item << endl;
```

We also want to print arrays, or rather vectors in C++, but there is no default format specified, so for convenience, let's always print vectors in square brackets, separated by commas making sure we do not have any extra commas.

```C++
template<class T>
ostream &operator<<(ostream &os, const vector<T> &v) {
  if (v.empty())
    return os << "[]";
  auto it = v.cbegin();
  os << "[" << *it++;
  while (it != v.cend())
    os << "," << *it++;
  os << "]";
  return os;
}
```

Now we can write `cout << v << endl;` for any vector.

The size of a vector in C++ is `size_t` (often `unsigned long long`) and *not* `int`. This can get us into trouble at times. Examine the two loops below, both of them check a sorted array to see if a number is the same as the number after (or before) it.

```C++
  for (int i = 0; i < ns.size() - 1; ++i) {
      if (ns[i] == ns[i + 1])
        cout << "Duplicate: " << ns[i] << endl;
  }
  for (int i = 1; i < ns.size(); ++i) {
    if (ns[i] == ns[i - 1])
      cout << "Duplicate: " << ns[i] << endl;
  }
```

Unfortunately, the first loop will give error when the vector `ns` is empty. Subtracting 1 from an `size_t` which is internally `unsigned long long` will give you 18446744073709551615 (that is `ULLONG_MAX` or  `2^64 - 1` on my machine). 

**Advice**: When comparing adjacent elements, start from index-1 rather than index 0 and compare with previous element.

Order of conditions is important. The below loop is attempting to find the next consonant character in a string, BUT checking that `i` is less than size *after* accessing the index at `i` means that we are accessing beyond the string boundaries with unexpected results.

```C++
while (isVowel(str[i]) && str[i] < str.size()) ++i;
```

If we know how large the array/vector will be, use `resize` to set the initial size of the vector. This avoid unnecessary resizing and allows us to access any index in the vector rather than always adding new values to the end.

### Trade space for time

Inspirations:
[1](https://leetcode.com/problems/two-sum/)

Problem: Given an array of integers, find two numbers that add up to a given target value.

Attempt 1: Two loops. The outer loop with `i` goes from 0 to n-1, the inner loop goes with `j` goes from `i+1` to n. If the values at `i` and `j` add up to target, return the numbers. No extra storage, so `O(1)` space. Two loops so `O(n^2)` in time.

Small improvement: Instead of adding up the values inside the inner loop, have another variable, `lookingFor`, which is `target - value at i`, so inner loop can do direct comparison rather than addition each time.

Attempt 2: Create a `map<int,int>` mapping value to index. Next, go through each item in array and see if its complement to get to target is in the map. Creating a map is `O(n)`, checking each item for its complement is `O(n)`, so time complexity is `O(n)`. We have an extra map for storage, so `O(n)` in storage.

Small improvement: Instead of creating the map first and then going through the array, check the map as you go though the array. Space and Time complexities do not change.

### 2-Pointers

Inspirations:
[26](https://leetcode.com/problems/remove-duplicates-from-sorted-array/),
[27](https://leetcode.com/problems/remove-element/)

A fast pointer and a slow pointer going through the same array.

Problem: Given a sorted array, modify the array in-place so that all the unique numbers are at the front. Return the length of the new array. Example: `[1,1,2,3,3,4,5,5,5]` becomes `[1,2,3,4,5,X,X,X,X]` returning 5. X indicates don't care.

Solution: Set `unique_location` to 1. Loop with `i` going from 1 to n. If the value at `i` is different to value before it, set the value at `unique_location` to be the value at `i` and increase `unique_location`.

Problem: Given an array nums and a value val, remove all instances of that value in-place and return the new length.

Solution: Need to move the unwanted value to the end of the array. Have `tail` point to the last element. Decrement the tail until we get to a value that does not need to be removed. Loop from start to tail. If the value at start need to be removed, swap the values at start and tail and decrease tail.  

### Binary Search is fast

Inspirations:
[35](https://leetcode.com/problems/search-insert-position/submissions/)
[167](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/)

Binary search is much much faster than linear search. `O(log n)` versus `O(n)`. To find an item in a list with 1,048,576 (or 2^ 20) items linear search will on average make over 500,000 comparisons versus a maximum of 20 by binary search.

Problem: Given a sorted array, return the index of the target or the index where target needs to be inserted.

Solution: `lo = 0` and `hi = last index`. Check if target is less than the value at `lo` or larger than value at `hi`. If not, start binary search and repeat as long as `lo < hi`. `mid = lo + (hi - lo) / 2;` Either target is at `mid` or target is in lo-mid or target is in mid-hi ranges. For cases when target is not in the array, check when `hi - lo == 1` and target is greater than value at `lo` and less than value at `hi`, and in those cases return `lo + 1`.

Problem: Given a sorted array of integers, find two numbers that add up to a given target value.

Solution: For each item in the array, perform binary search on the remainder of the array for a value that will get it to the target. Space `O(1)`, Time `O(n log n)` since there are n items in array and doing binary search for each. 

Problem: Given an array, find the number of unique pairs `(i,j)` that have a difference of `k`.

Solution: Sort the array, and then go through the array looking for the `i`s complement `j` that will add up to `k`. Use binary search in the remainder of the array as you traverse the array. Array might have duplicates, so use a `set` to skip numbers that have already been looked at.

### Maximum SubArray

Inspirations:
[53](https://leetcode.com/problems/maximum-subarray/),
[GfG](https://www.geeksforgeeks.org/maximum-subarray-sum-using-divide-and-conquer-algorithm/),
[Kadene's Algorithm](https://en.wikipedia.org/wiki/Maximum_subarray_problem),
[121](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/),
[122](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-ii/)

Problem: Given an array, with positive and negative values, find the contiguous subarray (containing at least one number) which has the largest sum and return its sum.

Attempt 1: Set max to be the first element, set curr to be the first element. Loop though the array with `i` from 1 to n. Add the value at `i` to `curr`. If `curr` is now less than value at `i`, set `curr` to value at `i`. Each iteration of the loop, update max based on curr as necessary. `O(1)` space, `O(n)` time.

Attempt 2: Divide-and-conquer approach. Recursively call sumHelper with start and end indexes for the array. SumHelper returns larger of left-side of array, right-side of array or the full array. left-side and right-side of the array are calculated recursively. SumHelper has to return 2 indices and a sum for comparison. Time complexity is `T(n) = 2T(n/2) + Θ(n)` which gives `O(n log n)`

Problem: Given an array where each element is the current price of a stock on that day, calculate maximum profit if only allowed to buy and sell once.

Solution: Keep track of lowest, highest and bestProfitSoFar. All of them are equal to the first element of the array initially. Loop with `i` from 1 to n. If the price at `i` is better than the highest, update highest and bestProfitSoFar. If price at `i` is less than the lowest, set both lowest and highest to the new value. Space `O(1)`, Time `O(n)`.

Problem: Given an array where each element is the current price of a stock on that day, calculate maximum profit if only allowed to buy and sell as many times as you like.

Solution: Every time price goes up, increase max profit. Loop with `i` from 1 to n. If the price at `i` is better than the previous price, increase max profit by price difference. If the price at `i` is less, don't do anything. This automaticaly takes care of increasing prices by updating max profit incrementally. Example: for [1, 7, 10, 15], increase profit by 6, 3, and then 5. Space `O(1)`, Time `O(n)`.

### Arrays for large numbers

Inspirations:
[66](https://leetcode.com/problems/plus-one/)

Arrays can be used to represent numbers with arbitrary number digits, so `[1,2,3]` would be 123. We can then do any number of mathematical operations on these numbers.

Problem: Given a number as an array of digits, add 1.

Solution: Loop with `i` from n to 0 increasing the value at `i` by 1. If the digit value is less than 10, then we are done and can return from function. Otherwise, set digit to 0 and continue the loop. If the loop finishes, it means that we still have a carry to take care of, insert 1 to the beginning of array. Space is `O(1)`, Time is `O(n)`.

### Merge sorted arrays

Inspirations:
[88](https://leetcode.com/problems/merge-sorted-array/)

Since both arrays are sorted, we can do this in `O(n+m)` time and space. We need to keep track of where we are on both arrays as we consume and add them to the newly created array. Some important checks
- We know the size of final array, so we can set the size at the beginning rather than increasing the size each time a new element is added (assuming duplicate numbers allowed in the array)
- One of the arrays can be empty
- While looping one of the arrays will finish first, so after the loop add any remaining elements. We can try to add all remaining elements from arr1 and arr2. One of them will be empty, so will only execute one loop.

### Duplicates

Inspirations:
[217](https://leetcode.com/problems/contains-duplicate/)

Problem: Given an array, return true if the array has a duplicate elements.

Attempt 1: For each element, check if it appears in the rest of the array. Time `O(n^2)`. Expensive.

Attempt 2: Sort the array and check if any element is the same as previous. Time `O(n log n)`. Better

Attempt 3: Create a set (or an unordered_set) and check the set as you go through the array. Time `O(n)` assuming checking item in the set is `O(1)`


Unclassified:

- https://leetcode.com/problems/pascals-triangle/
- https://leetcode.com/problems/pascals-triangle-ii/
- https://leetcode.com/problems/majority-element/
- https://leetcode.com/problems/rotate-array/





 
