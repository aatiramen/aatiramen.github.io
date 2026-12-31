---
layout: post
title: "Understanding Binary Search"
date: 2027-01-01
categories: [computer-science, algorithms]
---

## Introduction

Binary search is an efficient algorithm for finding an element in a sorted array.

Instead of checking every element, we repeatedly divide the search space into two halves.

## How does it work?

Suppose we have the following sorted array:

[1, 3, 5, 7, 9, 11, 13, 15]

We want to find the number 11.

1. Look at the middle element.
2. If it is 11, we are done.
3. If it is smaller than 11, search the right half.
4. Otherwise, search the left half.

Repeat until the element is found or the search space is empty.

## C++ Implementation

```cpp
int binarySearch(vector<int>& a, int x) {
    int l = 0, r = (int)a.size() - 1;

    while (l <= r) {
        int mid = l + (r - l) / 2;

        if (a[mid] == x) return mid;
        if (a[mid] < x) l = mid + 1;
        else r = mid - 1;
    }

    return -1;
}
```

## Complexity Analysis

The search space is halved in every iteration.

Therefore, the time complexity is O(log n).

## Conclusion

Binary search is useful whenever we can exploit an ordered search space.
