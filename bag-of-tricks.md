
A good programmer is one who can recognize patterns. Below are some of the patterns that appear frequently.

## Arrays

Arrays or `vector` in C++ is the most commonly used data structure. It is fast. We can access an element by its index at `O(1)` time. We can go through all the elements in `O(n)` time. It it is sorted, we can use binary search and find an item in `O(n logn)` time. Arrays are as compact as they can be. There is no overhead.

### Trade space for time

Inspirations 
[1](https://leetcode.com/problems/two-sum/)


Problem: Given an array of integers, find two numbers that add up to a given target value.

Attempt 1: Two loops. The outer loop with `i` goes from 0 to n-1, the inner loop goes with `j` goes from `i+1` to n. If the values at `i` and `j` add up to target, return the numbers. No extra storage, so `O(1)` space. Two loops so `O(n^2)` in time.

Small improvement: Instead of adding up the values inside the inner loop, have another variable, `lookingFor`, which is `target - value at i`, so inner loop can do direct comparison rather than addition each time.

Attempt 2: Create a `map<int,int>` mapping value to index. Next, go through each item in array and see if its complement to get to target is in the map. Creating a map is `O(n)`, checking each item for its complement is `O(n)`, so time complexity is `O(n)`. We have an extra map for storage, so `O(n)` in storage.

Small improvement: Instead of creating the map first and then going through the array, check the map as you go though the array. Space and Time complexities do not change.

### 2-Pointers

A fast pointer and a slow pointer going through the same array.

Problem: Given a sorted array, modify the array in-place so that all the unique numbers are at the front. Return the length of the new array. Example: `[1,1,2,3,3,4,5,5,5]` becomes `[1,2,3,4,5,X,X,X,X]` returning 5. X indicates don't care.

Solution: Set `unique_location` to 1. Loop with `i` going from 1 to n. If the value at `i` is different to value before it, set the value at `unique_location` to be the value at `i` and increase `unique_location`.
