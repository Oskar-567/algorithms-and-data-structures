# 📚 Algorithms & Data Structures in C

![Language](https://img.shields.io/badge/Language-C-blue?style=flat-square&logo=c)
![Topics](https://img.shields.io/badge/Topics-12-green?style=flat-square)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=flat-square)

> A collection of classic algorithms and data structures implemented in C covering sorting, searching, trees, hashing, and dynamic programming.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Topics Covered](#topics-covered)
  - [Sorting Algorithms](#1-sorting-algorithms)
  - [Sieve of Eratosthenes](#2-sieve-of-eratosthenes)
  - [Binary Search](#3-binary-search)
  - [Merge Sort](#4-merge-sort)
  - [Heap & HeapSort](#5-heap--heapsort)
  - [Quicksort](#6-quicksort)
  - [Linked List](#7-linked-list)
  - [Abstract Data Types – Stack & Queue](#8-abstract-data-types--stack--queue)
  - [Binary Search Tree](#9-binary-search-tree)
  - [AVL Tree](#10-avl-tree)
  - [Hashing](#11-hashing)
  - [Dynamic Programming](#12-dynamic-programming)
- [Complexity Overview](#complexity-overview)
- [Getting Started](#getting-started)

---

## Overview

This repository contains hands-on implementations of fundamental computer science algorithms and data structures, written entirely in C. Each file corresponds to a course topic and includes working, runnable code with print-based visualizations to trace algorithm execution step by step.

---

## Topics Covered

### 1. Sorting Algorithms
**File:** `001_Sorting.c`

Implementations of three foundational comparison-based sorting algorithms, each shown step-by-step with intermediate array states:

- **Bubble Sort** — repeatedly swaps adjacent elements if out of order; also implemented in reverse direction
- **Selection Sort** — finds the minimum element and places it at the front in each pass
- **Insertion Sort** — builds a sorted subarray one element at a time by shifting larger elements right

---

### 2. Sieve of Eratosthenes
**File:** `002_Eratosthenes.c`

An ancient and elegant algorithm for finding all prime numbers up to a given limit. It works by iteratively marking the multiples of each prime, leaving only the primes unmarked.

---

### 3. Binary Search
**File:** `003_BinSearch1.c`

Efficient search in a sorted array by repeatedly halving the search interval. Achieves O(log n) time by eliminating half the remaining candidates at each step.

---

### 4. Merge Sort
**File:** `004_MergeSort.c`

A divide-and-conquer sorting algorithm that recursively splits the array in half, sorts each half, and merges them back together in sorted order. Guarantees O(n log n) in all cases.

Key functions:
- `MergeSort()` — recursive divide step
- `Merge()` — combines two sorted subarrays

---

### 5. Heap & HeapSort
**File:** `005_Heapify.c`

Implementation of a max-heap using an array representation, followed by an in-place sorting algorithm built on top of it.

Key functions:
- `Heapify()` — restores the heap property at a given node
- `BuildHeap()` — constructs a valid max-heap from an unsorted array in O(n)
- `HeapSort()` — extracts elements from the heap one by one to sort in O(n log n)

---

### 6. Quicksort
**File:** `006_Quicksort.c`

A highly efficient, in-place divide-and-conquer sort. Uses **Hoare's partitioning scheme** to partition the array around a pivot element.

Key functions:
- `HoarePartition()` — partitions array using two converging pointers
- `QuickSort()` — recursively sorts both partitions

---

### 7. Linked List
**File:** `007_LinkedList.c`

A singly linked list implementation with a full suite of operations:

| Operation | Description |
|---|---|
| `create()` | Build list from array |
| `display()` | Print all nodes |
| `count()` | Count occurrences of a value |
| `insertbeginning()` | Prepend a node |
| `insertend()` | Append a node |
| `delete()` | Remove first occurrence of a value |
| `linkLists()` | Concatenate two lists |

---

### 8. Abstract Data Types – Stack & Queue
**File:** `008_ADT.c`

Array-based implementations of the two most fundamental linear ADTs:

**Stack** (LIFO):
- `push()`, `pop()`, `StackisEmpty()`, `StackisFull()`, `drop()`

**Queue** (FIFO):
- `enqueue()`, `dequeue()`, `isEmpty()`, `isFull()`

Both structures support display functions and boundary checks.

---

### 9. Binary Search Tree
**File:** `009_BinarySearchTree.c`

A full BST implementation with an ASCII-art tree visualization rendered in the terminal.

Key operations:
- `createBST()` — builds a BST from an array
- `InorderTreeWalk()` — traversal in sorted order
- `BSTreeSearch()` — O(h) key lookup
- `BSTreeMin()` — finds the minimum node
- `BSTreeSuccAbove()` — finds the in-order successor
- `BSTreeInsert()` — inserts a new node
- `PrintTree()` — renders the tree structure in the terminal

---

### 10. AVL Tree
**File:** `010_AVLtree.c`

A self-balancing BST that maintains the **balance factor** (BF) at every node, performing rotations to keep the height at O(log n).

Key functions:
- `height()` — recursively computes subtree height
- `BF()` — calculates balance factor
- `rotateLeft()` / `rotateRight()` — single rotations
- `AVLinsert()` — inserts with automatic rebalancing
- `PrintTree()` / `PrintTreeBFs()` — dual visualization (tree shape + balance factors)

---

### 11. Hashing
**File:** `011_Hashing.c`

Comparison of three open-addressing hash table strategies to handle collisions:

| Strategy | Hash Function | Collision Handling |
|---|---|---|
| **Linear Probing** | `h(k) = k mod m` | `h(k, i) = (h(k) + i) mod m` |
| **Double Hashing** | `h1(k)`, `h2(k)` | `h(k, i) = (h1(k) + i·h2(k)) mod m` |
| **Chained Hash Table** | `h(k) = k mod m` | Pointer-based with `insert`, `search`, `delete` and lazy deletion flags |

---

### 12. Dynamic Programming
**File:** `012_DynamicPoblems.c`

Classic dynamic programming problems solved with optimized time complexities:

| Problem | Time Complexity |
|---|---|
| Kadane's Algorithm (Max Subarray Sum) | O(n) |
| Minimum Size Subarray | O(n) |
| Longest Increasing Subsequence | O(n²) |
| Longest Common Subsequence | O(n·m) |
| Climbing Stairs | O(n) |
| Rod Cutting (Unbounded Knapsack) | O(n · rod_length) |
| Coin Change | O(amount · coins) |
| 0/1 Knapsack | O(n · capacity) |

---

## Complexity Overview

| # | Topic | Best Case | Average Case | Worst Case | Space |
|---|---|---|---|---|---|
| 1 | Bubble Sort | O(n) | O(n²) | O(n²) | O(1) |
| 1 | Selection Sort | O(n²) | O(n²) | O(n²) | O(1) |
| 1 | Insertion Sort | O(n) | O(n²) | O(n²) | O(1) |
| 3 | Binary Search | O(1) | O(log n) | O(log n) | O(1) |
| 4 | Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) |
| 5 | Heap Sort | O(n log n) | O(n log n) | O(n log n) | O(1) |
| 6 | Quicksort | O(n log n) | O(n log n) | O(n²) | O(log n) |
| 9 | BST Search | O(log n) | O(log n) | O(n) | O(n) |
| 10 | AVL Search | O(log n) | O(log n) | O(log n) | O(n) |
| 11 | Hash Table | O(1) | O(1) | O(n) | O(n) |

---

## Getting Started

All files are self-contained and can be compiled individually with `gcc`:

```bash
gcc 001_Sorting.c -o sorting && ./sorting
gcc 004_MergeSort.c -o mergesort && ./mergesort
gcc 010_AVLtree.c -o avltree && ./avltree
# ... and so on for each file
```

> **Requirements:** A C compiler (`gcc` recommended). No external dependencies needed.

---

<p align="center">
  Made with ☕ during CS lectures &nbsp;|&nbsp; C &nbsp;|&nbsp; Algorithms &nbsp;|&nbsp; Data Structures
</p>
