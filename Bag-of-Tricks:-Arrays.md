
A good programmer is one who can recognize patterns. Below are some of the patterns that appear frequently.

## Arrays

Arrays or `vector` in C++ is the most commonly used data structure. It is fast. We can access an element by its index at `O(1)` time. We can go through all the elements in `O(n)` time. It it is sorted, we can use binary search and find an item in `O(n logn)` time. Arrays are as compact as they can be. There is no overhead.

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

Binary search is much much faster than linear search. `O(log n)` versus `O(n)`. To find an item in a list with 1,048,576 (or 2^ 20) items linear search will on average make over 500,000 comparisons versus a maximum of 20 by binary search.

Problem: Given a sorted array, return the index of the target or the index where target needs to be inserted.

Solution: `lo = 0` and `hi = last index`. Check if target is less than the value at `lo` or larger than value at `hi`. If not, start binary search and repeat as long as `lo < hi`. `mid = lo + (hi - lo) / 2;` Either target is at `mid` or target is in lo-mid or target is in mid-hi ranges. For cases when target is not in the array, check when `hi - lo == 1` and target is greater than value at `lo` and less than value at `hi`, and in those cases return `lo + 1`.


### Maximum SubArray

Inspirations:
[53](https://leetcode.com/problems/maximum-subarray/),
[GfG](https://www.geeksforgeeks.org/maximum-subarray-sum-using-divide-and-conquer-algorithm/),
[Kadene's Algorithm](https://en.wikipedia.org/wiki/Maximum_subarray_problem)

Problem: Given an array, with positive and negative values, find the contiguous subarray (containing at least one number) which has the largest sum and return its sum.

Attempt 1: Set max to be the first element, set curr to be the first element. Loop though the array with `i` from 1 to n. Add the value at `i` to `curr`. If `curr` is now less than value at `i`, set `curr` to value at `i`. Each iteration of the loop, update max based on curr as necessary. `O(1)` space, `O(n)` time.

Attempt 2: Divide-and-conquer approach. Recursively call sumHelper with start and end indexes for the array. SumHelper returns larger of left-side of array, right-side of array or the full array. left-side and right-side of the array are calculated recursively. SumHelper has to return 2 indices and a sum for comparison. Time complexity is `T(n) = 2T(n/2) + Θ(n)` which gives `O(n log n)`
