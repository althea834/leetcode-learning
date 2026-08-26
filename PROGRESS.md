# NeetCode 150 Progress

同步自 Google Sheet [NeetCode150_Progress_Tracker](https://docs.google.com/spreadsheets/d/11V1rdfyeYLhgakHdjEHkFRqlxRPqTV0cMX4pYiuoXSg/edit)(最後同步日期:2026-08-26)。

**目前進度:14 / 150 (9%)**

| Category | Total | Solved | % |
| --- | --- | --- | --- |
| Arrays & Hashing | 9 | 3 | 33% |
| Two Pointers | 5 | 1 | 20% |
| Sliding Window | 6 | 1 | 17% |
| Stack | 6 | 1 | 17% |
| Binary Search | 7 | 1 | 14% |
| Linked List | 11 | 4 | 36% |
| Trees | 15 | 1 | 7% |
| Heap / Priority Queue | 7 | 0 | 0% |
| Backtracking | 10 | 0 | 0% |
| Tries | 3 | 0 | 0% |
| Graphs | 13 | 0 | 0% |
| Advanced Graphs | 6 | 0 | 0% |
| 1-D Dynamic Programming | 12 | 0 | 0% |
| 2-D Dynamic Programming | 11 | 0 | 0% |
| Greedy | 8 | 0 | 0% |
| Intervals | 6 | 0 | 0% |
| Math & Geometry | 8 | 2 | 25% |
| Bit Manipulation | 7 | 0 | 0% |
| **TOTAL** | **150** | **14** | **9%** |

---

## 01. Arrays & Hashing (3/9)

- [x] Contains Duplicate — Easy — Hash Set:用 `Set(nums)` 的 size 跟原陣列長度比較,size 變小代表有重複 (2026-02-27)
- [x] Valid Anagram — Easy — 26 字母陣列計數:s 逐字 ++、t 逐字 --,最後檢查陣列是否全為 0 (2026-07-24)
- [x] Two Sum — Easy — 目前為暴力雙層迴圈 O(n²),待優化成 Hash Map 存「數值 → 索引」達到 O(n) (2025-09-22)
- [ ] Group Anagrams — Medium
- [ ] Top K Frequent Elements — Medium
- [ ] Encode and Decode Strings — Medium
- [ ] Product of Array Except Self — Medium
- [ ] Valid Sudoku — Medium
- [ ] Longest Consecutive Sequence — Medium

## 02. Two Pointers (1/5)

- [x] Valid Palindrome — Easy — regex 過濾非英數字元轉小寫,雙指標從頭尾向中間夾擠比對 (2026-07-27)
- [ ] Two Sum II Input Array Is Sorted — Medium
- [ ] 3Sum — Medium
- [ ] Container With Most Water — Medium
- [ ] Trapping Rain Water — Hard

## 03. Sliding Window (1/6)

- [x] Best Time to Buy And Sell Stock — Easy — 一次遍歷同時維護 low/high,出現新低點就重置兩者,更新最大獲利 (2026-02-27)
- [ ] Longest Substring Without Repeating Characters — Medium
- [ ] Longest Repeating Character Replacement — Medium
- [ ] Permutation In String — Medium
- [ ] Minimum Window Substring — Hard
- [ ] Sliding Window Maximum — Hard

## 04. Stack (1/6)

- [x] Valid Parentheses — Easy — Stack:遇右括號就 pop 比對是否為對應的左括號 (2026-07-27)
- [ ] Min Stack — Medium
- [ ] Evaluate Reverse Polish Notation — Medium
- [ ] Daily Temperatures — Medium
- [ ] Car Fleet — Medium
- [ ] Largest Rectangle In Histogram — Hard

## 05. Binary Search (1/7)

- [x] Binary Search — Easy — 標準二分搜尋,left/right 縮小範圍 (2026-07-27)
- [ ] Search a 2D Matrix — Medium
- [ ] Koko Eating Bananas — Medium
- [ ] Find Minimum In Rotated Sorted Array — Medium
- [ ] Search In Rotated Sorted Array — Medium
- [ ] Time Based Key Value Store — Medium
- [ ] Median of Two Sorted Arrays — Hard

## 06. Linked List (4/11)

- [x] Reverse Linked List — Easy — 迭代反轉指標方向(prev / current 交換) (2026-08-12)
- [x] Merge Two Sorted Lists — Easy — dummy node + 雙指標依序比較兩串列節點值,合併成新串列 (2026-08-14)
- [x] Linked List Cycle — Easy — 快慢指標(Floyd's),O(1) 空間 (2026-08-19)
- [ ] Reorder List — Medium
- [x] Remove Nth Node From End of List — Medium — 先把節點存進陣列,用索引 length-1-n 定位刪除點 (2026-02-10)
- [ ] Copy List With Random Pointer — Medium
- [ ] Add Two Numbers — Medium
- [ ] Find The Duplicate Number — Medium
- [ ] LRU Cache — Medium
- [ ] Merge K Sorted Lists — Hard
- [ ] Reverse Nodes In K Group — Hard

## 07. Trees (1/15)

- [ ] Invert Binary Tree — Easy
- [ ] Maximum Depth of Binary Tree — Easy
- [ ] Diameter of Binary Tree — Easy
- [ ] Balanced Binary Tree — Easy
- [ ] Same Tree — Easy
- [ ] Subtree of Another Tree — Easy
- [ ] Lowest Common Ancestor of a Binary Search Tree — Medium
- [x] Binary Tree Level Order Traversal — Medium — BFS + Queue:每層先取出目前所有節點的值,再把子節點推入佇列 (2024-07-11)
- [ ] Binary Tree Right Side View — Medium
- [ ] Count Good Nodes In Binary Tree — Medium
- [ ] Validate Binary Search Tree — Medium
- [ ] Kth Smallest Element In a Bst — Medium
- [ ] Construct Binary Tree From Preorder And Inorder Traversal — Medium
- [ ] Binary Tree Maximum Path Sum — Hard
- [ ] Serialize And Deserialize Binary Tree — Hard

## 08. Heap / Priority Queue (0/7)

- [ ] Kth Largest Element In a Stream — Easy
- [ ] Last Stone Weight — Easy
- [ ] K Closest Points to Origin — Medium
- [ ] Kth Largest Element In An Array — Medium
- [ ] Task Scheduler — Medium
- [ ] Design Twitter — Medium
- [ ] Find Median From Data Stream — Hard

## 09. Backtracking (0/10)

- [ ] Subsets — Medium
- [ ] Combination Sum — Medium
- [ ] Combination Sum II — Medium
- [ ] Permutations — Medium
- [ ] Subsets II — Medium
- [ ] Generate Parentheses — Medium
- [ ] Word Search — Medium
- [ ] Palindrome Partitioning — Medium
- [ ] Letter Combinations of a Phone Number — Medium
- [ ] N Queens — Hard

## 10. Tries (0/3)

- [ ] Implement Trie Prefix Tree — Medium
- [ ] Design Add And Search Words Data Structure — Medium
- [ ] Word Search II — Hard

## 11. Graphs (0/13)

- [ ] Number of Islands — Medium
- [ ] Max Area of Island — Medium
- [ ] Clone Graph — Medium
- [ ] Walls And Gates — Medium
- [ ] Rotting Oranges — Medium
- [ ] Pacific Atlantic Water Flow — Medium
- [ ] Surrounded Regions — Medium
- [ ] Course Schedule — Medium
- [ ] Course Schedule II — Medium
- [ ] Graph Valid Tree — Medium
- [ ] Number of Connected Components In An Undirected Graph — Medium
- [ ] Redundant Connection — Medium
- [ ] Word Ladder — Hard

## 12. Advanced Graphs (0/6)

- [ ] Network Delay Time — Medium
- [ ] Reconstruct Itinerary — Hard
- [ ] Min Cost to Connect All Points — Medium
- [ ] Swim In Rising Water — Hard
- [ ] Alien Dictionary — Hard
- [ ] Cheapest Flights Within K Stops — Medium

## 13. 1-D Dynamic Programming (0/12)

- [ ] Climbing Stairs — Easy
- [ ] Min Cost Climbing Stairs — Easy
- [ ] House Robber — Medium
- [ ] House Robber II — Medium
- [ ] Longest Palindromic Substring — Medium
- [ ] Palindromic Substrings — Medium
- [ ] Decode Ways — Medium
- [ ] Coin Change — Medium
- [ ] Maximum Product Subarray — Medium
- [ ] Word Break — Medium
- [ ] Longest Increasing Subsequence — Medium
- [ ] Partition Equal Subset Sum — Medium

## 14. 2-D Dynamic Programming (0/11)

- [ ] Unique Paths — Medium
- [ ] Longest Common Subsequence — Medium
- [ ] Best Time to Buy And Sell Stock With Cooldown — Medium
- [ ] Coin Change II — Medium
- [ ] Target Sum — Medium
- [ ] Interleaving String — Medium
- [ ] Longest Increasing Path In a Matrix — Hard
- [ ] Distinct Subsequences — Hard
- [ ] Edit Distance — Medium
- [ ] Burst Balloons — Hard
- [ ] Regular Expression Matching — Hard

## 15. Greedy (0/8)

- [ ] Maximum Subarray — Medium
- [ ] Jump Game — Medium
- [ ] Jump Game II — Medium
- [ ] Gas Station — Medium
- [ ] Hand of Straights — Medium
- [ ] Merge Triplets to Form Target Triplet — Medium
- [ ] Partition Labels — Medium
- [ ] Valid Parenthesis String — Medium

## 16. Intervals (0/6)

- [ ] Insert Interval — Medium
- [ ] Merge Intervals — Medium
- [ ] Non Overlapping Intervals — Medium
- [ ] Meeting Rooms — Easy
- [ ] Meeting Rooms II — Medium
- [ ] Minimum Interval to Include Each Query — Hard

## 17. Math & Geometry (2/8)

- [ ] Rotate Image — Medium
- [x] Spiral Matrix — Medium — 遞迴模擬版本(取第一列、其餘反轉再遞迴);待補邊界收縮版本 (2021-08-09)
- [ ] Set Matrix Zeroes — Medium
- [ ] Happy Number — Easy
- [x] Plus One — Easy — 從陣列尾端往前處理進位,遇非 9 直接 +1 回傳,全部進位完在最前面補 1 (2021-03-01)
- [ ] Pow(x, n) — Medium
- [ ] Multiply Strings — Medium
- [ ] Detect Squares — Medium

## 18. Bit Manipulation (0/7)

- [ ] Single Number — Easy
- [ ] Number of 1 Bits — Easy
- [ ] Counting Bits — Easy
- [ ] Reverse Bits — Easy
- [ ] Missing Number — Easy
- [ ] Sum of Two Integers — Medium
- [ ] Reverse Integer — Medium
