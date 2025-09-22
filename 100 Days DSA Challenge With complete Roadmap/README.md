# 100 Days DSA Challenge With complete Roadmap

---

# 🚀 **DSA Interview Preparation Roadmap: 100-Day Plan**

## **If You Are Extremely Beginner then Follow - 100 Days of LeetCode Challenge – Problem List**

---

### **100 Days of LeetCode Challenge – Video Playlist -** https://edslash.com/dsa-with-edslash-leetcode-100-days/

### **Week 1: Math & Basic Arrays**

| Day | Problem Name |
| --- | --- |
| 1 | Palindrome Number |
| 2 | Power of Two |
| 3 | Fibonacci Number |
| 4 | Tribonacci Number |
| 5 | Water Bottles |
| 6 | Two Sum |
| 7 | Add to Array-Form of Integer |
| 8 | Maximum Product of Two Elements in an Array |
| 9 | Median of Two Sorted Arrays |
| 10 | Missing Number in an Array |

### **Week 2: Array Manipulation & Search**

| Day | Problem Name |
| --- | --- |
| 11 | Remove Element |
| 12 | Square Sorted Array |
| 13 | Two Sum II - Input Array Is Sorted |
| 14 | Product of Array Except Self |
| 15 | Bulb Switcher |
| 16 | Largest Number At Least Twice of Others |
| 17 | Container With Most Water |
| 18 | Increasing Triplet Subsequence |
| 19 | Maximum Ascending Subarray Sum |
| 20 | Find Lucky Integer in an Array |

### **Week 3: Binary Search & Subarrays**

| Day | Problem Name |
| --- | --- |
| 21 | Binary Search |
| 22 | First and Last Position of Element in Sorted Array |
| 23 | Search in Rotated Sorted Array |
| 24 | Find Minimum in Rotated Sorted Array |
| 25 | Find Peak Element |
| 26 | Search Insert Position |
| 27 | Single Element in a Sorted Array |
| 28 | Sort Colors |
| 29 | Maximum Subarray |
| 30 | Trapping Rain Water |

### **Week 4: Arrays & Strings**

| Day | Problem Name |
| --- | --- |
| 31 | Find Target Indices After Sorting Array |
| 32 | Largest Number |
| 33 | Maximum Count of Positive and Negative Integer |
| 34 | Plus One |
| 35 | Kth Largest Element in an Array |
| 36 | Average Salary |
| 37 | Min Stack |
| 38 | Implement Stack using Queues |
| 39 | Implement Queue using Stacks |
| 40 | Longest Consecutive Sequence |

### **Week 5: More Arrays & Hashing**

| Day | Problem Name |
| --- | --- |
| 41 | Find the Duplicate Number |
| 42 | Last Stone Weight |
| 43 | Find Pivot Index |
| 44 | Boats to Save People |
| 45 | Length of Last Word |
| 46 | Remove Duplicate Letters |
| 47 | Reverse Words in a String |
| 48 | String Compression |
| 49 | Decode String |
| 50 | Redistribute Characters to Make All Strings Equal |

### **Week 6: Strings & Matrices**

| Day | Problem Name |
| --- | --- |
| 51 | Consecutive Characters |
| 52 | Valid Palindrome |
| 53 | Valid Parentheses |
| 54 | Minimum Add to Make Parentheses Valid |
| 55 | Valid Anagram |
| 56 | Matrix Diagonal Sum |
| 57 | Transpose Matrix |
| 58 | Spiral Matrix II |
| 59 | Search a 2D Matrix |
| 60 | Rotate Image |

### **Week 7: Linked Lists I**

| Day | Problem Name |
| --- | --- |
| 61 | Palindrome Linked List |
| 62 | Merge Two Sorted Lists |
| 63 | Remove Duplicates from Sorted Linked List |
| 64 | Add Two Numbers |
| 65 | Double a Number Represented as Linked List |
| 66 | Odd Even Linked List |
| 67 | Intersection of Two Linked Lists |
| 68 | Remove Nth Node From End of List |
| 69 | Delete Node in a Linked List |
| 70 | Linked List Cycle |

### **Week 8: Linked Lists II**

| Day | Problem Name |
| --- | --- |
| 71 | Linked List Cycle II |
| 72 | Remove Linked List Elements |
| 73 | Next Greater Node in Linked List |
| 74 | Delete the Middle Node of a Linked List |
| 75 | Merge In Between Linked Lists |
| 76 | Merge k Sorted Lists |

### **Week 9: Binary Trees I**

| Day | Problem Name |
| --- | --- |
| 77 | Univalued Binary Tree |
| 78 | Count Complete Tree Nodes |
| 79 | Symmetric Tree |
| 80 | Binary Tree Postorder Traversal |
| 81 | Binary Tree Level Order Traversal |
| 82 | Binary Tree Paths |
| 83 | Binary Tree Zigzag Level Order Traversal |
| 84 | Balanced Binary Tree |
| 85 | Kth Smallest Element in a BST |
| 86 | Path Sum |

### **Week 10: Binary Trees II**

| Day | Problem Name |
| --- | --- |
| 87 | Binary Tree Right Side View |
| 88 | Invert Binary Tree |
| 89 | Diameter of Binary Tree |
| 90 | Convert Sorted Array to Binary Search Tree |
| 91 | Merge Two Binary Trees |
| 92 | Search in a Binary Search Tree |
| 93 | Insert into a Binary Search Tree |
| 94 | Lowest Common Ancestor of a BST |
| 95 | Validate Binary Search Tree |
| 96 | Convert Sorted List to Binary Search Tree |

### **Final Days: Advanced & Review**

| Day | Problem Name |
| --- | --- |
| 97 | Balance a Binary Search Tree |
| 98 | Deepest Leaves Sum |
| 99 | Binary Search Tree to Greater Sum Tree |
| 100 | Best Time to Buy and Sell Stock |

---

---

## 🔹 Part 1: What is Time and Space Complexity?

When solving coding problems, two things matter most:

1. **How fast** your code runs → **Time Complexity**
2. **How much memory** it uses → **Space Complexity**

We don’t measure in seconds or MB — instead, we use **Big O Notation**.

---

### ✅ What is Big O Notation?

> Big O tells you how your code scales as input size grows.
> 

Think of it like this:

| Input Size (n) | If you have O(n) → Time increases linearly |
| --- | --- |
| 10 items → ~10 units of time |  |
| 100 items → ~100 units of time |  |
| 1000 items → ~1000 units of time |  |

But if it’s **O(n²)**:

- 10 items → 100 units
- 100 items → 10,000 units
- 1000 items → 1,000,000 units → **Very slow!**

---

### 🕒 Time Complexity: How Fast Does It Run?

| Big O | Name | Example | When You See It |
| --- | --- | --- | --- |
| **O(1)** | Constant | Accessing array by index | Hash table lookup, math operations |
| **O(log n)** | Logarithmic | Binary search | Searching in sorted data |
| **O(n)** | Linear | Loop through array | One `for` loop |
| **O(n log n)** | Linearithmic | Merge Sort | Sorting algorithms |
| **O(n²)** | Quadratic | Nested loops | Two nested `for` loops |
| **O(2ⁿ)** | Exponential | Recursion without memo | Subsets, brute-force recursion |
| **O(n!)** | Factorial | Permutations | Very slow — avoid if possible |

### 🔍 Example: Two Sum (Brute Force vs Hash Map)

```python
# Brute Force → O(n²)
for i in range(n):
    for j in range(i+1, n):
        if nums[i] + nums[j] == target:
            return [i, j]

```

```python
# Hash Map → O(n)
seen = {}
for i, num in enumerate(nums):
    complement = target - num
    if complement in seen:
        return [seen[complement], i]
    seen[num] = i

```

✅ The second is **much faster** for large inputs.

---

### 💾 Space Complexity: How Much Memory?

This is about **extra memory** your code uses (not input size).

| Code | Space Used | Why? |
| --- | --- | --- |
| `int x = 5` | O(1) | One variable |
| `list = [1,2,3,4,5]` | O(n) | List grows with input |
| `dict = {}` storing n items | O(n) | Hash map stores n keys |
| Recursion with depth n | O(n) | Each call uses stack memory |

### 🔍 Example: Reverse String

```python
# O(n) space — creates new list
def reverse(s):
    return s[::-1]

```

```python
# O(1) space — modifies in-place (if mutable)
def reverse(arr):
    left, right = 0, len(arr)-1
    while left < right:
        arr[left], arr[right] = arr[right], arr[left]
        left += 1
        right -= 1

```

> ⚠️ Strings in Python are immutable, so true O(1) space isn’t possible — but the idea matters!
> 

---

## 🔹 Part 2: Problem-Solving Approaches (How to Think)

When you read a problem, don’t jump into coding. Follow this **5-step approach**:

### 🧠 Step 1: Understand the Problem

- Read carefully.
- Ask: What is input? What is output?
- Write down a small example.

> Example: Two Sum
> 
> 
> Input: `nums = [2,7,11,15], target = 9`
> 
> Output: `[0,1]` because `2+7=9`
> 

---

### 🧠 Step 2: Brute Force (Naive Solution)

Try the simplest way first — even if slow.

> For Two Sum: Try every pair → O(n²)
> 

✅ Why do this?

- You get a working solution.
- You understand edge cases.

---

### 🧠 Step 3: Optimize (Look for Patterns)

Ask:

- Can I use **hashing**? (for fast lookup)
- Is data **sorted**? → try **binary search**
- Can I use **two pointers**?
- Are there **overlapping subproblems**? → **DP**

> For Two Sum: Use a hash map to store seen values → O(n)
> 

---

### 🧠 Step 4: Code It

Write clean, readable code with comments.

```python
def twoSum(nums, target):
    seen = {}
    for i, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], i]
        seen[num] = i

```

---

### 🧠 Step 5: Test & Edge Cases

Try:

- Empty input
- Duplicates
- Negative numbers
- Single element

> Two Sum edge case: nums = [3,3], target = 6 → should return [0,1]
> 

---

## 🔹 Part 3: Common Problem-Solving Patterns

These are **templates** you can reuse across many problems.

---

### 🔄 Pattern 1: Two Pointers

**When to use**: Sorted arrays, find pairs, reverse, or reduce nested loops.

### 🔹 Types:

1. **Opposite Ends** (left & right)
2. **Fast & Slow** (cycle detection)
3. **Sliding Window** (subarray with condition)

### ✅ Example: Two Sum II (Sorted Array)

```python
left, right = 0, len(nums)-1
while left < right:
    total = nums[left] + nums[right]
    if total == target:
        return [left+1, right+1]
    elif total < target:
        left += 1
    else:
        right -= 1

```

> 🔗 LeetCode: 167. Two Sum II
> 

---

### 🪄 Pattern 2: Hashing (Dictionary / Set)

**When to use**: Count frequency, check existence, avoid O(n) search.

### ✅ Example: Contains Duplicate

```python
seen = set()
for num in nums:
    if num in seen:
        return True
    seen.add(num)
return False

```

> 🔗 LeetCode: 217. Contains Duplicate
> 

---

### 🔍 Pattern 3: Binary Search

**When to use**: Sorted data, search efficiently in O(log n).

### ✅ Example: Binary Search

```python
def search(nums, target):
    left, right = 0, len(nums)-1
    while left <= right:
        mid = (left + right) // 2
        if nums[mid] == target:
            return mid
        elif nums[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    return -1

```

> 🔗 LeetCode: 704. Binary Search
> 

---

### 🧱 Pattern 4: Sliding Window

**When to use**: Find subarray with sum, max/min, or condition.

### ✅ Example: Maximum Sum of Subarray of Size K

```python
window_sum = 0
max_sum = 0
for i in range(len(nums)):
    window_sum += nums[i]
    if i >= k:
        window_sum -= nums[i-k]
    max_sum = max(max_sum, window_sum)

```

> 🔗 LeetCode: 643. Maximum Average Subarray I
> 

---

### 🔁 Pattern 5: Fast & Slow Pointers

**When to use**: Detect cycle, find middle, or remove nth from end.

### ✅ Example: Linked List Cycle

```python
slow = fast = head
while fast and fast.next:
    slow = slow.next
    fast = fast.next.next
    if slow == fast:
        return True
return False

```

> 🔗 LeetCode: 141. Linked List Cycle
> 

---

### 🌳 Pattern 6: Tree Traversal (DFS & BFS)

- **DFS (Depth-First Search)**: Go deep first → use **recursion or stack**
- **BFS (Breadth-First Search)**: Level by level → use **queue**

### ✅ Example: Inorder Traversal (DFS)

```python
def inorder(root):
    if root:
        inorder(root.left)
        print(root.val)
        inorder(root.right)

```

### ✅ Example: Level Order (BFS)

```python
from collections import deque
queue = deque([root])
while queue:
    node = queue.popleft()
    print(node.val)
    if node.left:
        queue.append(node.left)
    if node.right:
        queue.append(node.right)

```

> 🔗 LeetCode: 94. Inorder, 102. Level Order
> 

---

### 🧩 Pattern 7: Recursion + Backtracking

**When to use**: Generate all combos — subsets, permutations, paths.

### ✅ Example: Subsets

```python
def subsets(nums):
    result = []
    def backtrack(start, path):
        result.append(path[:])
        for i in range(start, len(nums)):
            path.append(nums[i])
            backtrack(i+1, path)
            path.pop()  # undo
    backtrack(0, [])
    return result

```

> 🔗 LeetCode: 78. Subsets
> 

---

### 💰 Pattern 8: Dynamic Programming (DP)

**When to use**: Overlapping subproblems, optimization (max/min).

### 🔹 Steps:

1. Define state: `dp[i] = best result at i`
2. Recurrence: `dp[i] = f(dp[i-1], dp[i-2])`
3. Base case
4. Return final state

### ✅ Example: Climbing Stairs

```python
dp = [0]*(n+1)
dp[0] = 1
dp[1] = 1
for i in range(2, n+1):
    dp[i] = dp[i-1] + dp[i-2]
return dp[n]

```

> 🔗 LeetCode: 70. Climbing Stairs
> 

---

## 🔹 Part 4: How to Recognize Patterns

| Clue in Problem | Likely Pattern |
| --- | --- |
| "sorted array" | Binary Search, Two Pointers |
| "find pair that sums to X" | Two Sum → Hashing or Two Pointers |
| "maximum subarray" | Sliding Window or Kadane's (DP) |
| "cycle in linked list" | Fast & Slow Pointers |
| "generate all subsets/permutations" | Backtracking |
| "longest common subsequence" | DP |
| "level by level" | BFS |
| "left → root → right" | Inorder DFS |
| "can you finish all courses?" | Topological Sort (Graphs) |

---

## 🔹 Part 5: Your Daily Checklist (Beginner Habit Stack)

✅ Every day, follow this:

| Step | Action |
| --- | --- |
| 1 | Read problem 2x |
| 2 | Write input/output example |
| 3 | Try brute force |
| 4 | Think: "Is there a pattern?" |
| 5 | Watch NeetCode video (after trying) |
| 6 | Code it yourself |
| 7 | Test edge cases |
| 8 | Re-solve tomorrow without help |

---

## ✅ Summary: Key Takeaways

| Concept | What to Remember |
| --- | --- |
| **Time Complexity** | O(1) < O(log n) < O(n) < O(n²) — aim for fastest |
| **Space Complexity** | Minimize extra memory |
| **Two Pointers** | Use in sorted arrays or to avoid O(n²) |
| **Hashing** | For O(1) lookup — store seen values |
| **Binary Search** | Only on sorted data — O(log n) |
| **Sliding Window** | Fixed or variable size subarray |
| **Fast & Slow** | Cycle detection, midpoint |
| **DFS/BFS** | DFS = recursion, BFS = queue |
| **Backtracking** | Build, recurse, undo |
| **DP** | Break problem into smaller states |

---

---

# If You Have Basic knowledge follow this List (Intermediate Roadmap)

## 🔹 **Phase 1: Arrays & Strings (Day 1–20)**

---

### **Day 1: Two Sum**

- **LeetCode Link**: https://leetcode.com/problems/two-sum
- **NeetCode Video**: https://youtu.be/klZqtxr8eOs
- **Concept Overview**: Given an array and a target, find two numbers that add up to it. Use **hash map** to store seen values for O(1) lookup.
- **Step-by-Step Approach**:
    1. Loop through the array.
    2. For each number, compute `complement = target - num`.
    3. If complement is already in hash map → return both indices.
    4. Else, store current number and index in map.
- **Code**:
    
    ```python
    def twoSum(nums, target):
        seen = {}
        for i, num in enumerate(nums):
            complement = target - num
            if complement in seen:
                return [seen[complement], i]
            seen[num] = i
        return []
    
    ```
    
- **Time Complexity**: O(n)
- **Space Complexity**: O(n)

---

### **Day 2: Best Time to Buy and Sell Stock**

- **LeetCode Link**: https://leetcode.com/problems/best-time-to-buy-and-sell-stock
- **NeetCode Video**: https://youtu.be/1pkOgXD63yU
- **Concept Overview**: Maximize profit by buying low, selling high. Track **minimum price so far** and **maximum profit**.
- **Approach**:
    1. Initialize `min_price = float('inf')`, `max_profit = 0`.
    2. For each price:
        - Update `min_price` if current price is lower.
        - Calculate profit if sold today: `price - min_price`.
        - Update `max_profit` if better.
- **Code**:
    
    ```python
    def maxProfit(prices):
        min_price = float('inf')
        max_profit = 0
        for price in prices:
            min_price = min(min_price, price)
            max_profit = max(max_profit, price - min_price)
        return max_profit
    
    ```
    
- **Time Complexity**: O(n)
- **Space Complexity**: O(1)

---

### **Day 3: Contains Duplicate**

- **LeetCode Link**: https://leetcode.com/problems/contains-duplicate
- **NeetCode Video**: https://youtu.be/3OamzN90kPg
- **Concept Overview**: Check if any value appears more than once. Use a **set** to track seen elements.
- **Approach**:
    1. Create an empty set.
    2. For each number:
        - If already in set → return `True`.
        - Else → add to set.
    3. If loop finishes → return `False`.
- **Code**:
    
    ```python
    def containsDuplicate(nums):
        seen = set()
        for num in nums:
            if num in seen:
                return True
            seen.add(num)
        return False
    
    ```
    
- **Time Complexity**: O(n)
- **Space Complexity**: O(n)

---

### **Day 4: Valid Anagram**

- **LeetCode Link**: https://leetcode.com/problems/valid-anagram
- **NeetCode Video**: https://youtu.be/9UtInBqnCgA
- **Concept Overview**: Two strings are anagrams if they have the same characters with same frequency. Use **frequency counting**.
- **Approach**:
    1. If lengths differ → not anagram.
    2. Count frequency of characters in both strings.
    3. Compare counts.
- **Code**:
    
    ```python
    def isAnagram(s, t):
        if len(s) != len(t):
            return False
        count = {}
        for char in s:
            count[char] = count.get(char, 0) + 1
        for char in t:
            count[char] = count.get(char, 0) - 1
        return all(v == 0 for v in count.values())
    
    ```
    
- **Time Complexity**: O(n)
- **Space Complexity**: O(1) (only 26 lowercase letters)

---

### **Day 5: Valid Parentheses**

- **LeetCode Link**: https://leetcode.com/problems/valid-parentheses
- **NeetCode Video**: https://youtu.be/WTzjTskDFMg
- **Concept Overview**: Check if brackets are closed in correct order. Use **stack** to match opening and closing brackets.
- **Approach**:
    1. Stack stores opening brackets.
    2. On closing bracket, pop and check if matching.
    3. If mismatch or stack empty → invalid.
    4. At end, stack must be empty.
- **Code**:
    
    ```python
    def isValid(s):
        stack = []
        mapping = {')': '(', '}': '{', ']': '['}
        for char in s:
            if char in mapping:
                if not stack or stack.pop() != mapping[char]:
                    return False
            else:
                stack.append(char)
        return not stack
    
    ```
    
- **Time Complexity**: O(n)
- **Space Complexity**: O(n)

---

### **Day 6: Majority Element**

- **LeetCode Link**: https://leetcode.com/problems/majority-element
- **NeetCode Video**: https://youtu.be/nPvWCrgLorg
- **Concept Overview**: Element that appears more than n/2 times. Use **Boyer-Moore Voting Algorithm** for O(1) space.
- **Approach**:
    1. Initialize `candidate = None`, `count = 0`.
    2. Traverse:
        - If `count == 0`, set `candidate = num`.
        - If `num == candidate`, increment count; else decrement.
    3. Candidate is the majority element.
- **Code**:
    
    ```python
    def majorityElement(nums):
        candidate = None
        count = 0
        for num in nums:
            if count == 0:
                candidate = num
            count += 1 if num == candidate else -1
        return candidate
    
    ```
    
- **Time Complexity**: O(n)
- **Space Complexity**: O(1)

---

### **Day 7: Rotate Array**

- **LeetCode Link**: https://leetcode.com/problems/rotate-array
- **NeetCode Video**: https://youtu.be/BHr381Guz3Y
- **Concept Overview**: Shift array to the right by `k` steps. Use **reverse trick**: reverse entire → reverse first k → reverse last n-k.
- **Code**:
    
    ```python
    def rotate(nums, k):
        n = len(nums)
        k = k % n  # handle k > n
        # Reverse entire array
        nums.reverse()
        # Reverse first k elements
        nums[:k] = reversed(nums[:k])
        # Reverse last n-k elements
        nums[k:] = reversed(nums[k:])
    
    ```
    
- **Time Complexity**: O(n)
- **Space Complexity**: O(1)

---

### **Day 8: Intersection of Two Arrays II**

- **LeetCode Link**: https://leetcode.com/problems/intersection-of-two-arrays-ii
- **NeetCode Video**: https://youtu.be/ctMn8OeTPRU
- **Concept Overview**: Return common elements with frequency. Use **hash map** to count one array, then match in second.
- **Code**:
    
    ```python
    def intersect(nums1, nums2):
        from collections import Counter
        count = Counter(nums1)
        result = []
        for num in nums2:
            if count[num] > 0:
                result.append(num)
                count[num] -= 1
        return result
    
    ```
    
- **Time Complexity**: O(m + n)
- **Space Complexity**: O(min(m, n))

---

### **Day 9: Plus One**

- **LeetCode Link**: https://leetcode.com/problems/plus-one
- **NeetCode Video**: https://youtu.be/jIaA8boiG1s
- **Concept Overview**: Increment a number stored in array form. Handle carry from right to left.
- **Approach**:
    1. Start from last digit.
    2. Add 1.
    3. If < 10 → return.
    4. Else set to 0, carry = 1.
    5. If carry remains at end, insert 1 at front.
- **Code**:
    
    ```python
    def plusOne(digits):
        for i in range(len(digits)-1, -1, -1):
            if digits[i] < 9:
                digits[i] += 1
                return digits
            digits[i] = 0
        return [1] + [0] * len(digits)
    
    ```
    
- **Time Complexity**: O(n)
- **Space Complexity**: O(1) or O(n) if new array

---

### **Day 10: Move Zeroes**

- **LeetCode Link**: https://leetcode.com/problems/move-zeroes
- **NeetCode Video**: https://youtu.be/aayNA-_Rejg
- **Concept Overview**: Move all zeros to end while maintaining relative order. Use **two pointers**.
- **Approach**:
    1. `left` pointer tracks where next non-zero should go.
    2. `right` scans the array.
    3. When non-zero found → swap with `left`, increment `left`.
- **Code**:
    
    ```python
    def moveZeroes(nums):
        left = 0
        for right in range(len(nums)):
            if nums[right] != 0:
                nums[left], nums[right] = nums[right], nums[left]
                left += 1
    
    ```
    
- **Time Complexity**: O(n)
- **Space Complexity**: O(1)

---

### **Day 11: Two Sum II – Input Array Is Sorted**

- **LeetCode Link**: https://leetcode.com/problems/two-sum-ii-input-array-is-sorted
- **NeetCode Video**: https://youtu.be/cQ1Oz4ckceM
- **Concept Overview**: Sorted array → use **two pointers** from both ends.
- **Approach**:
    1. Left = 0, Right = end.
    2. Sum > target → move right left.
    3. Sum < target → move left right.
    4. Sum == target → return indices (1-indexed).
- **Code**:
    
    ```python
    def twoSum(numbers, target):
        left, right = 0, len(numbers) - 1
        while left < right:
            total = numbers[left] + numbers[right]
            if total == target:
                return [left + 1, right + 1]
            elif total < target:
                left += 1
            else:
                right -= 1
    
    ```
    
- **Time Complexity**: O(n)
- **Space Complexity**: O(1)

---

### **Day 12: Valid Sudoku**

- **LeetCode Link**: https://leetcode.com/problems/valid-sudoku
- **NeetCode Video**: https://youtu.be/T1YtgqK3Tww
- **Concept Overview**: Check if Sudoku board is valid. Validate rows, cols, and 3x3 boxes using sets.
- **Code**:
    
    ```python
    def isValidSudoku(board):
        rows = [set() for _ in range(9)]
        cols = [set() for _ in range(9)]
        boxes = [set() for _ in range(9)]
    
        for i in range(9):
            for j in range(9):
                num = board[i][j]
                if num == '.':
                    continue
                box_index = (i // 3) * 3 + (j // 3)
                if num in rows[i] or num in cols[j] or num in boxes[box_index]:
                    return False
                rows[i].add(num)
                cols[j].add(num)
                boxes[box_index].add(num)
        return True
    
    ```
    
- **Time Complexity**: O(1) (fixed 81 cells)
- **Space Complexity**: O(1)

---

### **Day 13: Rotate Image**

- **LeetCode Link**: https://leetcode.com/problems/rotate-image
- **NeetCode Video**: https://youtu.be/fMSJSS7eO1w
- **Concept Overview**: Rotate 2D matrix 90° clockwise. **Transpose + Reverse Each Row**.
- **Code**:
    
    ```python
    def rotate(matrix):
        n = len(matrix)
        # Step 1: Transpose (swap i,j with j,i)
        for i in range(n):
            for j in range(i, n):
                matrix[i][j], matrix[j][i] = matrix[j][i], matrix[i][j]
        # Step 2: Reverse each row
        for i in range(n):
            matrix[i].reverse()
    
    ```
    
- **Time Complexity**: O(n²)
- **Space Complexity**: O(1)

---

### **Day 14: Reverse Linked List**

- **LeetCode Link**: https://leetcode.com/problems/reverse-linked-list
- **NeetCode Video**: https://youtu.be/G0_I-ZF0S38
- **Concept Overview**: Reverse a singly linked list. Use **iterative three-pointer method** (prev, curr, next).
- **Code**:
    
    ```python
    class ListNode:
        def __init__(self, val=0, next=None):
            self.val = val
            self.next = next
    
    def reverseList(head):
        prev = None
        curr = head
        while curr:
            next_temp = curr.next
            curr.next = prev
            prev = curr
            curr = next_temp
        return prev
    
    ```
    
- **Time Complexity**: O(n)
- **Space Complexity**: O(1)

---

### **Day 15: Merge Two Sorted Lists**

- **LeetCode Link**: https://leetcode.com/problems/merge-two-sorted-lists
- **NeetCode Video**: https://youtu.be/XIdigk97cJw
- **Concept Overview**: Merge two sorted linked lists. Use **dummy node** to simplify head handling.
- **Code**:
    
    ```python
    def mergeTwoLists(list1, list2):
        dummy = ListNode()
        curr = dummy
        while list1 and list2:
            if list1.val <= list2.val:
                curr.next = list1
                list1 = list1.next
            else:
                curr.next = list2
                list2 = list2.next
            curr = curr.next
        # Attach remaining
        curr.next = list1 or list2
        return dummy.next
    
    ```
    
- **Time Complexity**: O(m + n)
- **Space Complexity**: O(1)

---

### **Day 16: Linked List Cycle**

- **LeetCode Link**: https://leetcode.com/problems/linked-list-cycle
- **NeetCode Video**: https://youtu.be/gBTe7lFR3vc
- **Concept Overview**: Detect cycle in linked list. Use **Floyd’s Cycle Detection (Fast & Slow Pointer)**.
- **Code**:
    
    ```python
    def hasCycle(head):
        slow = fast = head
        while fast and fast.next:
            slow = slow.next
            fast = fast.next.next
            if slow == fast:
                return True
        return False
    
    ```
    
- **Time Complexity**: O(n)
- **Space Complexity**: O(1)

---

### **Day 17: Valid Palindrome**

- **LeetCode Link**: https://leetcode.com/problems/valid-palindrome
- **NeetCode Video**: https://youtu.be/028pTf2kBFI
- **Concept Overview**: Check if string reads same forward and backward (ignore non-alphanumeric, case).
- **Approach**: Clean string or use two pointers with skipping logic.
- **Code**:
    
    ```python
    def isPalindrome(s):
        s = ''.join(c.lower() for c in s if c.isalnum())
        return s == s[::-1]
    
    ```
    
- **Time Complexity**: O(n)
- **Space Complexity**: O(n)

---

### **Day 18: Merge Sorted Array**

- **LeetCode Link**: https://leetcode.com/problems/merge-sorted-array
- **NeetCode Video**: https://youtu.be/P1Ic85RarKY
- **Concept Overview**: Merge two sorted arrays where `nums1` has extra space. Fill from **end to avoid overwriting**.
- **Code**:
    
    ```python
    def merge(nums1, m, nums2, n):
        i, j, k = m - 1, n - 1, m + n - 1
        while i >= 0 and j >= 0:
            if nums1[i] > nums2[j]:
                nums1[k] = nums1[i]
                i -= 1
            else:
                nums1[k] = nums2[j]
                j -= 1
            k -= 1
        # Copy remaining from nums2
        while j >= 0:
            nums1[k] = nums2[j]
            j -= 1
            k -= 1
    
    ```
    
- **Time Complexity**: O(m + n)
- **Space Complexity**: O(1)

---

### **Day 19: Remove Duplicates from Sorted Array**

- **LeetCode Link**: https://leetcode.com/problems/remove-duplicates-from-sorted-array
- **NeetCode Video**: https://youtu.be/DEJAZBqNpEk
- **Concept Overview**: Remove duplicates in-place. Use **slow pointer** to track unique elements.
- **Code**:
    
    ```python
    def removeDuplicates(nums):
        if not nums:
            return 0
        slow = 1
        for fast in range(1, len(nums)):
            if nums[fast] != nums[slow - 1]:
                nums[slow] = nums[fast]
                slow += 1
        return slow
    
    ```
    
- **Time Complexity**: O(n)
- **Space Complexity**: O(1)

---

### **Day 20: Length of Last Word**

- **LeetCode Link**: https://leetcode.com/problems/length-of-last-word
- **NeetCode Video**: https://youtu.be/UTUdhjzwsLM
- **Concept Overview**: Find length of last word in string. Traverse from end, skip spaces, count letters.
- **Code**:
    
    ```python
    def lengthOfLastWord(s):
        s = s.rstrip()
        i = len(s) - 1
        count = 0
        while i >= 0 and s[i] != ' ':
            count += 1
            i -= 1
        return count
    
    ```
    
- **Time Complexity**: O(n)
- **Space Complexity**: O(1)

---

# 📘 **Days 21–40: Linked Lists, Recursion, Stacks & Queues**

---

### **Day 21: Climbing Stairs**

- **LeetCode Link**: https://leetcode.com/problems/climbing-stairs
- **NeetCode Video**: https://youtu.be/Y0lT9Fck7qI
- **Concept Overview**: You can climb 1 or 2 steps at a time. How many ways to reach the top? This is **Fibonacci sequence** disguised as a DP problem.
- **Approach**:
    - `ways(n) = ways(n-1) + ways(n-2)`
    - Base: `ways(1) = 1`, `ways(2) = 2`
    - Use **iterative dynamic programming** (space optimized).
- **Code**:
    
    ```python
    def climbStairs(n):
        if n == 1:
            return 1
        if n == 2:
            return 2
        prev2, prev1 = 1, 2
        for i in range(3, n+1):
            current = prev1 + prev2
            prev2 = prev1
            prev1 = current
        return prev1
    
    ```
    
- **Time Complexity**: O(n)
- **Space Complexity**: O(1)

---

### **Day 22: Binary Tree Inorder Traversal**

- **LeetCode Link**: https://leetcode.com/problems/binary-tree-inorder-traversal
- **NeetCode Video**: https://youtu.be/gSs32Sp5G3A
- **Concept Overview**: Visit nodes in order: **Left → Root → Right**. Use **recursion** or **stack**.
- **Approach (Recursive)**:
    1. If node exists:
        - Traverse left subtree.
        - Add root value.
        - Traverse right subtree.
- **Code**:
    
    ```python
    class TreeNode:
        def __init__(self, val=0, left=None, right=None):
            self.val = val
            self.left = left
            self.right = right
    
    def inorderTraversal(root):
        result = []
        def inorder(node):
            if node:
                inorder(node.left)
                result.append(node.val)
                inorder(node.right)
        inorder(root)
        return result
    
    ```
    
- **Time Complexity**: O(n)
- **Space Complexity**: O(h) where h = height (due to recursion stack)

---

### **Day 23: Symmetric Tree**

- **LeetCode Link**: https://leetcode.com/problems/symmetric-tree
- **NeetCode Video**: https://youtu.be/tu-syQk8uAo
- **Concept Overview**: A tree is symmetric if the left subtree is a mirror of the right. Compare **left.left with right.right** and **left.right with right.left**.
- **Approach**:
    - Use helper function to compare two subtrees.
    - Base: both `None` → `True`, one `None` → `False`.
    - Values must match, and children must mirror.
- **Code**:
    
    ```python
    def isSymmetric(root):
        def isMirror(t1, t2):
            if not t1 and not t2:
                return True
            if not t1 or not t2:
                return False
            return (t1.val == t2.val and
                    isMirror(t1.left, t2.right) and
                    isMirror(t1.right, t2.left))
        return isMirror(root, root)
    
    ```
    
- **Time Complexity**: O(n)
- **Space Complexity**: O(h)

---

### **Day 24: Maximum Depth of Binary Tree**

- **LeetCode Link**: https://leetcode.com/problems/maximum-depth-of-binary-tree
- **NeetCode Video**: https://youtu.be/hTM3phVI6YQ
- **Concept Overview**: Find the number of nodes along the longest path from root to leaf. Use **DFS recursion**.
- **Approach**:
    - Depth = 1 + max(depth of left, depth of right)
    - Base: if node is `None`, depth = 0.
- **Code**:
    
    ```python
    def maxDepth(root):
        if not root:
            return 0
        left_depth = maxDepth(root.left)
        right_depth = maxDepth(root.right)
        return 1 + max(left_depth, right_depth)
    
    ```
    
- **Time Complexity**: O(n)
- **Space Complexity**: O(h)

---

### **Day 25: Balanced Binary Tree**

- **LeetCode Link**: https://leetcode.com/problems/balanced-binary-tree
- **NeetCode Video**: [https://youtu.be=QfJsau0ItOY](https://youtu.be=qfjsau0itoy/)
- **Concept Overview**: A tree is balanced if the depth difference between left and right subtrees is ≤1 for every node.
- **Approach**:
    - For each node, compute height and check balance.
    - Use **post-order traversal** to avoid recalculating heights.
- **Code**:
    
    ```python
    def isBalanced(root):
        def checkHeight(node):
            if not node:
                return 0
            left = checkHeight(node.left)
            if left == -1:
                return -1
            right = checkHeight(node.right)
            if right == -1 or abs(left - right) > 1:
                return -1
            return 1 + max(left, right)
        return checkHeight(root) != -1
    
    ```
    
- **Time Complexity**: O(n)
- **Space Complexity**: O(h)

---

### **Day 26: Minimum Depth of Binary Tree**

- **LeetCode Link**: https://leetcode.com/problems/minimum-depth-of-binary-tree
- **NeetCode Video**: https://youtu.be/UlkjsWO8rUY *(Not a direct video, but same pattern as max depth)*
- **Concept Overview**: Shortest path from root to any leaf. Use **DFS** or **BFS** (BFS is better for this).
- **Approach (DFS)**:
    - If node is `None`, return 0.
    - If no children, return 1.
    - If one child missing, go to the other.
    - Else, take min of both.
- **Code**:
    
    ```python
    def minDepth(root):
        if not root:
            return 0
        if not root.left and not root.right:
            return 1
        if not root.left:
            return 1 + minDepth(root.right)
        if not root.right:
            return 1 + minDepth(root.left)
        return 1 + min(minDepth(root.left), minDepth(root.right))
    
    ```
    
- **Time Complexity**: O(n)
- **Space Complexity**: O(h)

---

### **Day 27: Path Sum**

- **LeetCode Link**: https://leetcode.com/problems/path-sum
- **NeetCode Video**: https://youtu.be/LSKQyOz_P8I
- **Concept Overview**: Check if any root-to-leaf path sums to a given value. Use **DFS recursion**.
- **Approach**:
    - Subtract current value from target.
    - If at leaf, check if remaining sum is 0.
- **Code**:
    
    ```python
    def hasPathSum(root, targetSum):
        if not root:
            return False
        if not root.left and not root.right:
            return targetSum == root.val
        return (hasPathSum(root.left, targetSum - root.val) or
                hasPathSum(root.right, targetSum - root.val))
    
    ```
    
- **Time Complexity**: O(n)
- **Space Complexity**: O(h)

---

### **Day 28: Subsets**

- **LeetCode Link**: https://leetcode.com/problems/subsets
- **NeetCode Video**: https://youtu.be/REOH22Xwdkk
- **Concept Overview**: Generate all possible subsets (power set). Use **backtracking** to build subsets incrementally.
- **Approach**:
    - Start with empty subset.
    - For each number, add it to existing subsets and create new ones.
- **Code (Backtracking)**:
    
    ```python
    def subsets(nums):
        result = []
        def backtrack(start, path):
            result.append(path[:])  # copy current path
            for i in range(start, len(nums)):
                path.append(nums[i])
                backtrack(i + 1, path)
                path.pop()  # undo
        backtrack(0, [])
        return result
    
    ```
    
- **Time Complexity**: O(n × 2^n)
- **Space Complexity**: O(n)

---

### **Day 29: Combination Sum**

- **LeetCode Link**: https://leetcode.com/problems/combination-sum
- **NeetCode Video**: https://youtu.be/GBKI9VSKD4A
- **Concept Overview**: Find all combinations that sum to target. Numbers can be reused. Use **backtracking**.
- **Approach**:
    - Try each number, subtract from target, recurse.
    - If target == 0 → add combination.
    - If target < 0 → stop (pruning).
- **Code**:
    
    ```python
    def combinationSum(candidates, target):
        result = []
        def backtrack(remain, path, start):
            if remain == 0:
                result.append(path[:])
                return
            for i in range(start, len(candidates)):
                if candidates[i] <= remain:
                    path.append(candidates[i])
                    backtrack(remain - candidates[i], path, i)  # allow reuse
                    path.pop()
        backtrack(target, [], 0)
        return result
    
    ```
    
- **Time Complexity**: O(2^t) where t = target (worst case)
- **Space Complexity**: O(t)

---

### **Day 30: Word Search**

- **LeetCode Link**: https://leetcode.com/problems/word-search
- **NeetCode Video**: https://youtu.be/pfiQ_PS1g8E
- **Concept Overview**: Given a 2D board and a word, check if the word exists by moving horizontally/vertically. Use **DFS + Backtracking**.
- **Approach**:
    - Try every cell as starting point.
    - Use DFS to match each character.
    - Mark visited cells temporarily.
- **Code**:
    
    ```python
    def exist(board, word):
        def dfs(i, j, k):
            if k == len(word):
                return True
            if (i < 0 or i >= len(board) or
                j < 0 or j >= len(board[0]) or
                board[i][j] != word[k]):
                return False
            temp = board[i][j]
            board[i][j] = '#'  # mark as visited
            found = (dfs(i+1, j, k+1) or dfs(i-1, j, k+1) or
                     dfs(i, j+1, k+1) or dfs(i, j-1, k+1))
            board[i][j] = temp  # restore
            return found
    
        for i in range(len(board)):
            for j in range(len(board[0])):
                if dfs(i, j, 0):
                    return True
        return False
    
    ```
    
- **Time Complexity**: O(m × n × 4^L) where L = word length
- **Space Complexity**: O(L)

---

### **Day 31: Permutations**

- **LeetCode Link**: https://leetcode.com/problems/permutations
- **NeetCode Video**: https://youtu.be/s7AvT7cGdSo
- **Concept Overview**: Generate all possible arrangements of numbers. Use **backtracking** to swap or build paths.
- **Approach**:
    - Fix one number at a time.
    - Recurse on remaining.
    - Backtrack by removing.
- **Code**:
    
    ```python
    def permute(nums):
        result = []
        def backtrack(path):
            if len(path) == len(nums):
                result.append(path[:])
                return
            for num in nums:
                if num not in path:
                    path.append(num)
                    backtrack(path)
                    path.pop()
        backtrack([])
        return result
    
    ```
    
- **Time Complexity**: O(n × n!)
- **Space Complexity**: O(n)

---

### **Day 32: Rotate List**

- **LeetCode Link**: https://leetcode.com/problems/rotate-list
- **NeetCode Video**: https://youtu.be/UaKZ4wKytcA
- **Concept Overview**: Rotate a linked list to the right by `k` places. Use **two pointers** to find the new tail.
- **Approach**:
    1. Find length and make list circular.
    2. New tail is at position `n - k % n - 1`.
    3. Break the cycle there.
- **Code**:
    
    ```python
    def rotateRight(head, k):
        if not head or not head.next or k == 0:
            return head
        # Find length
        n = 1
        curr = head
        while curr.next:
            curr = curr.next
            n += 1
        curr.next = head  # make circular
        k = k % n
        # Find new tail
        new_tail = head
        for _ in range(n - k - 1):
            new_tail = new_tail.next
        new_head = new_tail.next
        new_tail.next = None
        return new_head
    
    ```
    
- **Time Complexity**: O(n)
- **Space Complexity**: O(1)

---

### **Day 33: Group Anagrams**

- **LeetCode Link**: https://leetcode.com/problems/group-anagrams
- **NeetCode Video**: https://youtu.be/vzdNOK2oB2E
- **Concept Overview**: Group strings that are anagrams. Use **sorted string as key** in hash map.
- **Approach**:
    - For each string, sort its letters → use as key.
    - All anagrams will have same sorted form.
- **Code**:
    
    ```python
    def groupAnagrams(strs):
        groups = {}
        for s in strs:
            key = ''.join(sorted(s))
            groups.setdefault(key, []).append(s)
        return list(groups.values())
    
    ```
    
- **Time Complexity**: O(n × m log m) where m = avg string length
- **Space Complexity**: O(n × m)

---

### **Day 34: Pow(x, n)**

- **LeetCode Link**: https://leetcode.com/problems/powx-n
- **NeetCode Video**: https://youtu.be/g9YQyYi4IQQ
- **Concept Overview**: Compute x^n efficiently. Use **fast exponentiation (binary exponentiation)**.
- **Approach**:
    - If n is even: `x^n = (x^2)^(n/2)`
    - If odd: `x^n = x * x^(n-1)`
    - Handle negative n.
- **Code**:
    
    ```python
    def myPow(x, n):
        if n == 0:
            return 1
        if n < 0:
            x = 1 / x
            n = -n
        result = 1
        while n:
            if n % 2 == 1:
                result *= x
            x *= x
            n //= 2
        return result
    
    ```
    
- **Time Complexity**: O(log n)
- **Space Complexity**: O(1)

---

### **Day 35: N-Queens**

- **LeetCode Link**: https://leetcode.com/problems/n-queens
- **NeetCode Video**: https://youtu.be/Ph95IHmRp5M
- **Concept Overview**: Place N queens on N×N board so no two attack each other. Use **backtracking** with column, diagonal checks.
- **Approach**:
    - Try placing queen row by row.
    - Track occupied cols, diag1 (r-c), diag2 (r+c).
- **Code**:
    
    ```python
    def solveNQueens(n):
        cols = set()
        diag1 = set()  # r - c
        diag2 = set()  # r + c
        result = []
        board = [['.'] * n for _ in range(n)]
    
        def backtrack(r):
            if r == n:
                result.append([''.join(row) for row in board])
                return
            for c in range(n):
                if (c in cols or (r - c) in diag1 or (r + c) in diag2):
                    continue
                cols.add(c)
                diag1.add(r - c)
                diag2.add(r + c)
                board[r][c] = 'Q'
                backtrack(r + 1)
                board[r][c] = '.'
                cols.remove(c)
                diag1.remove(r - c)
                diag2.remove(r + c)
        backtrack(0)
        return result
    
    ```
    
- **Time Complexity**: O(n!)
- **Space Complexity**: O(n²)

---

### **Day 36: Letter Combinations of a Phone Number**

- **LeetCode Link**: https://leetcode.com/problems/letter-combinations-of-a-phone-number
- **NeetCode Video**: https://youtu.be/0snEunUacZY
- **Concept Overview**: Given digits, return all possible letter combinations (like old phone keypad). Use **backtracking**.
- **Approach**:
    - Map digits to letters.
    - Build combination one digit at a time.
- **Code**:
    
    ```python
    def letterCombinations(digits):
        if not digits:
            return []
        mapping = {
            '2': 'abc', '3': 'def', '4': 'ghi', '5': 'jkl',
            '6': 'mno', '7': 'pqrs', '8': 'tuv', '9': 'wxyz'
        }
        result = []
        def backtrack(i, path):
            if i == len(digits):
                result.append(''.join(path))
                return
            for char in mapping[digits[i]]:
                path.append(char)
                backtrack(i + 1, path)
                path.pop()
        backtrack(0, [])
        return result
    
    ```
    
- **Time Complexity**: O(4^n)
- **Space Complexity**: O(n)

---

### **Day 37: Construct Binary Tree from Preorder and Inorder Traversal**

- **LeetCode Link**: https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal
- **NeetCode Video**: https://youtu.be/ihj4IQGZ2zc
- **Concept Overview**: Reconstruct tree from preorder (root-first) and inorder (left-root-right). Use **recursion** with index mapping.
- **Approach**:
    - First in preorder is root.
    - Find root in inorder → split left/right subtrees.
- **Code**:
    
    ```python
    def buildTree(preorder, inorder):
        if not preorder or not inorder:
            return None
        root = TreeNode(preorder[0])
        mid = inorder.index(preorder[0])
        root.left = buildTree(preorder[1:mid+1], inorder[:mid])
        root.right = buildTree(preorder[mid+1:], inorder[mid+1:])
        return root
    
    ```
    
- **Time Complexity**: O(n²) or O(n) with hash map
- **Space Complexity**: O(n)

---

### **Day 38: Validate Binary Search Tree**

- **LeetCode Link**: https://leetcode.com/problems/validate-binary-search-tree
- **NeetCode Video**: https://youtu.be/s6ATEkipzow
- **Concept Overview**: Check if a tree is a valid BST. Use **range checking** — each node must be in (min, max).
- **Approach**:
    - Recurse with valid range.
    - Update bounds when going left/right.
- **Code**:
    
    ```python
    def isValidBST(root):
        def validate(node, low, high):
            if not node:
                return True
            if node.val <= low or node.val >= high:
                return False
            return (validate(node.left, low, node.val) and
                    validate(node.right, node.val, high))
        return validate(root, float('-inf'), float('inf'))
    
    ```
    
- **Time Complexity**: O(n)
- **Space Complexity**: O(h)

---

### **Day 39: Unique Binary Search Trees**

- **LeetCode Link**: https://leetcode.com/problems/unique-binary-search-trees
- **NeetCode Video**: https://youtu.be/H5w6doOXz10
- **Concept Overview**: How many structurally unique BSTs with `n` nodes? Use **Catalan numbers** or **DP**.
- **Approach**:
    - For each root `i`, left has `i-1` nodes, right has `n-i`.
    - Total = sum of `G(i-1) * G(n-i)` for i=1..n
- **Code**:
    
    ```python
    def numTrees(n):
        G = [0] * (n + 1)
        G[0] = G[1] = 1
        for i in range(2, n + 1):
            for j in range(1, i + 1):
                G[i] += G[j - 1] * G[i - j]
        return G[n]
    
    ```
    
- **Time Complexity**: O(n²)
- **Space Complexity**: O(n)

---

### **Day 40: Binary Tree Level Order Traversal**

- **LeetCode Link**: https://leetcode.com/problems/binary-tree-level-order-traversal
- **NeetCode Video**: https://youtu.be/6ZnyEApgFYg
- **Concept Overview**: Return nodes level by level. Use **BFS (queue)**.
- **Approach**:
    - Use queue to store nodes.
    - For each level, process all nodes at once.
- **Code**:
    
    ```python
    def levelOrder(root):
        if not root:
            return []
        result = []
        queue = [root]
        while queue:
            level = []
            for _ in range(len(queue)):
                node = queue.pop(0)
                level.append(node.val)
                if node.left:
                    queue.append(node.left)
                if node.right:
                    queue.append(node.right)
            result.append(level)
        return result
    
    ```
    
- **Time Complexity**: O(n)
- **Space Complexity**: O(w) where w = max width

---

# 📘 **Days 41–60: Trees, BFS/DFS, Graphs, and Heaps**

---

### **Day 41: Binary Tree Zigzag Level Order Traversal**

- **LeetCode Link**: https://leetcode.com/problems/binary-tree-zigzag-level-order-traversal
- **NeetCode Video**: https://youtu.be/43Fdv8r7gGc *(Pattern similar to level order traversal)*
- **Concept Overview**: Return nodes level by level, but alternate direction (left→right, then right→left). Use **BFS + flag for direction**.
- **Approach**:
    - Do normal level-order traversal.
    - Use a flag to reverse every other level.
- **Code**:
    
    ```python
    def zigzagLevelOrder(root):
        if not root:
            return []
        result = []
        queue = [root]
        left_to_right = True
        while queue:
            level = []
            for _ in range(len(queue)):
                node = queue.pop(0)
                level.append(node.val)
                if node.left:
                    queue.append(node.left)
                if node.right:
                    queue.append(node.right)
            if not left_to_right:
                level.reverse()
            result.append(level)
            left_to_right = not left_to_right
        return result
    
    ```
    
- **Time Complexity**: O(n)
- **Space Complexity**: O(w) where w = max width

---

### **Day 42: Convert Sorted Array to Binary Search Tree**

- **LeetCode Link**: https://leetcode.com/problems/convert-sorted-array-to-binary-search-tree
- **NeetCode Video**: https://youtu.be/0K0uCMYq5ng
- **Concept Overview**: Convert sorted array into a height-balanced BST. Use **divide and conquer**: middle element is root.
- **Approach**:
    - Pick middle element as root.
    - Left half → left subtree.
    - Right half → right subtree.
    - Recurse.
- **Code**:
    
    ```python
    def sortedArrayToBST(nums):
        if not nums:
            return None
        mid = len(nums) // 2
        root = TreeNode(nums[mid])
        root.left = sortedArrayToBST(nums[:mid])
        root.right = sortedArrayToBST(nums[mid+1:])
        return root
    
    ```
    
- **Time Complexity**: O(n)
- **Space Complexity**: O(log n) due to recursion stack

---

### **Day 43: Populating Next Right Pointers in Each Node**

- **LeetCode Link**: https://leetcode.com/problems/populating-next-right-pointers-in-each-node
- **NeetCode Video**: https://youtu.be/YNu1EKYrDRA
- **Concept Overview**: Connect each node's `next` pointer to its right neighbor. Use **level-order traversal** or **pointer manipulation**.
- **Approach (BFS)**:
    - Process level by level.
    - For each level, link `node.next` to the next node in queue.
- **Code**:
    
    ```python
    class Node:
        def __init__(self, val=0, left=None, right=None, next=None):
            self.val = val
            self.left = left
            self.right = right
            self.next = next
    
    def connect(root):
        if not root:
            return None
        queue = [root]
        while queue:
            prev = None
            for _ in range(len(queue)):
                node = queue.pop(0)
                if prev:
                    prev.next = node
                prev = node
                if node.left:
                    queue.append(node.left)
                if node.right:
                    queue.append(node.right)
        return root
    
    ```
    
- **Time Complexity**: O(n)
- **Space Complexity**: O(w)

---

### **Day 44: Path Sum II**

- **LeetCode Link**: https://leetcode.com/problems/path-sum-ii
- **NeetCode Video**: https://youtu.be/LSKQyOz_P8I *(Same as Day 27, but now return all paths)*
- **Concept Overview**: Find all root-to-leaf paths where sum equals target. Use **DFS + backtracking**.
- **Approach**:
    - Traverse path, subtract value.
    - At leaf, if sum == 0 → add path to result.
- **Code**:
    
    ```python
    def pathSum(root, targetSum):
        result = []
        def dfs(node, path, remaining):
            if not node:
                return
            path.append(node.val)
            if not node.left and not node.right and remaining == node.val:
                result.append(path[:])
            dfs(node.left, path, remaining - node.val)
            dfs(node.right, path, remaining - node.val)
            path.pop()  # backtrack
        dfs(root, [], targetSum)
        return result
    
    ```
    
- **Time Complexity**: O(n²) in worst case (copying paths)
- **Space Complexity**: O(h)

---

### **Day 45: Construct Binary Tree from Inorder and Postorder Traversal**

- **LeetCode Link**: https://leetcode.com/problems/construct-binary-tree-from-inorder-and-postorder-traversal
- **NeetCode Video**: https://youtu.be/vm63HuIU7kw
- **Concept Overview**: Reconstruct tree from inorder and postorder. Last in postorder is root. Use **recursion + index lookup**.
- **Approach**:
    - Last element in postorder = root.
    - Find in inorder → split left/right.
    - Recurse on left, then right.
- **Code**:
    
    ```python
    def buildTree(inorder, postorder):
        if not inorder or not postorder:
            return None
        root = TreeNode(postorder[-1])
        mid = inorder.index(postorder[-1])
        root.left = buildTree(inorder[:mid], postorder[:mid])
        root.right = buildTree(inorder[mid+1:], postorder[mid:-1])
        return root
    
    ```
    
- **Time Complexity**: O(n²) or O(n) with hash map
- **Space Complexity**: O(n)

---

### **Day 46: Binary Tree Maximum Path Sum**

- **LeetCode Link**: https://leetcode.com/problems/binary-tree-maximum-path-sum
- **NeetCode Video**: https://youtu.be/Hr5cWUld4vU
- **Concept Overview**: Find the maximum sum of any path (can start/end anywhere). Use **post-order DFS** and track max gain.
- **Approach**:
    - For each node, compute max path sum through it.
    - Return max gain to parent (only one child path).
    - Update global max.
- **Code**:
    
    ```python
    def maxPathSum(root):
        max_sum = float('-inf')
        def maxGain(node):
            nonlocal max_sum
            if not node:
                return 0
            left_gain = max(maxGain(node.left), 0)
            right_gain = max(maxGain(node.right), 0)
            current_sum = node.val + left_gain + right_gain
            max_sum = max(max_sum, current_sum)
            return node.val + max(left_gain, right_gain)
        maxGain(root)
        return max_sum
    
    ```
    
- **Time Complexity**: O(n)
- **Space Complexity**: O(h)

---

### **Day 47: Binary Tree Right Side View**

- **LeetCode Link**: https://leetcode.com/problems/binary-tree-right-side-view
- **NeetCode Video**: https://youtu.be/d4zLyf32eog
- **Concept Overview**: Return the rightmost node at each level. Use **BFS** and take last node of each level.
- **Code**:
    
    ```python
    def rightSideView(root):
        if not root:
            return []
        result = []
        queue = [root]
        while queue:
            level_length = len(queue)
            for i in range(level_length):
                node = queue.pop(0)
                if i == level_length - 1:
                    result.append(node.val)
                if node.left:
                    queue.append(node.left)
                if node.right:
                    queue.append(node.right)
        return result
    
    ```
    
- **Time Complexity**: O(n)
- **Space Complexity**: O(w)

---

### **Day 48: Number of Islands**

- **LeetCode Link**: https://leetcode.com/problems/number-of-islands
- **NeetCode Video**: https://youtu.be/pV2kpPD66nE
- **Concept Overview**: Count connected '1's in a grid. Use **DFS/BFS** to mark visited islands.
- **Approach**:
    - Traverse grid.
    - When find '1', increment count and flood-fill (DFS) to mark whole island.
- **Code (DFS)**:
    
    ```python
    def numIslands(grid):
        if not grid:
            return 0
        rows, cols = len(grid), len(grid[0])
        count = 0
    
        def dfs(r, c):
            if (r < 0 or r >= rows or c < 0 or c >= cols or grid[r][c] == '0'):
                return
            grid[r][c] = '0'
            dfs(r+1, c)
            dfs(r-1, c)
            dfs(r, c+1)
            dfs(r, c-1)
    
        for r in range(rows):
            for c in range(cols):
                if grid[r][c] == '1':
                    count += 1
                    dfs(r, c)
        return count
    
    ```
    
- **Time Complexity**: O(m × n)
- **Space Complexity**: O(m × n) due to recursion stack

---

### **Day 49: Course Schedule**

- **LeetCode Link**: https://leetcode.com/problems/course-schedule
- **NeetCode Video**: https://youtu.be/EgI5nU9etF4
- **Concept Overview**: Can you finish all courses with prerequisites? Use **Topological Sort** (Kahn’s Algorithm or DFS cycle detection).
- **Approach (DFS)**:
    - Build adjacency list.
    - Use `visited` and `path` sets to detect cycles.
- **Code**:
    
    ```python
    def canFinish(numCourses, prerequisites):
        graph = [[] for _ in range(numCourses)]
        for crs, pre in prerequisites:
            graph[pre].append(crs)
    
        visited, path = set(), set()
    
        def hasCycle(crs):
            if crs in path:
                return True
            if crs in visited:
                return False
            path.add(crs)
            visited.add(crs)
            for nei in graph[crs]:
                if hasCycle(nei):
                    return True
            path.remove(crs)
            return False
    
        for i in range(numCourses):
            if hasCycle(i):
                return False
        return True
    
    ```
    
- **Time Complexity**: O(V + E)
- **Space Complexity**: O(V + E)

---

### **Day 50: Course Schedule II**

- **LeetCode Link**: https://leetcode.com/problems/course-schedule-ii
- **NeetCode Video**: https://youtu.be/Akt3glAwyfY
- **Concept Overview**: Return a valid order of courses. Use **Topological Sort with DFS or BFS (Kahn’s)**.
- **Code (DFS)**:
    
    ```python
    def findOrder(numCourses, prerequisites):
        graph = [[] for _ in range(numCourses)]
        for crs, pre in prerequisites:
            graph[pre].append(crs)
    
        visited, path, result = set(), set(), []
    
        def dfs(crs):
            if crs in path:
                return False
            if crs in visited:
                return True
            path.add(crs)
            for nei in graph[crs]:
                if not dfs(nei):
                    return False
            path.remove(crs)
            visited.add(crs)
            result.append(crs)
            return True
    
        for i in range(numCourses):
            if not dfs(i):
                return []
        return result[::-1]
    
    ```
    
- **Time Complexity**: O(V + E)
- **Space Complexity**: O(V + E)

---

### **Day 51: Implement Trie (Prefix Tree)**

- **LeetCode Link**: https://leetcode.com/problems/implement-trie-prefix-tree
- **NeetCode Video**: https://youtu.be/oobqoCJlHA0
- **Concept Overview**: Trie stores strings for fast prefix search. Each node has children and a flag for end of word.
- **Code**:
    
    ```python
    class TrieNode:
        def __init__(self):
            self.children = {}
            self.isEnd = False
    
    class Trie:
        def __init__(self):
            self.root = TrieNode()
    
        def insert(self, word):
            node = self.root
            for c in word:
                if c not in node.children:
                    node.children[c] = TrieNode()
                node = node.children[c]
            node.isEnd = True
    
        def search(self, word):
            node = self.root
            for c in word:
                if c not in node.children:
                    return False
                node = node.children[c]
            return node.isEnd
    
        def startsWith(self, prefix):
            node = self.root
            for c in prefix:
                if c not in node.children:
                    return False
                node = node.children[c]
            return True
    
    ```
    
- **Time Complexity**: O(m) per operation (m = word length)
- **Space Complexity**: O(ALPHABET_SIZE × N × M)

---

### **Day 52: Word Search II**

- **LeetCode Link**: https://leetcode.com/problems/word-search-ii
- **NeetCode Video**: https://youtu.be/asbcE9mZz_U
- **Concept Overview**: Find all words from a list in a board. Use **Trie + DFS** to avoid redundant searches.
- **Approach**:
    - Build Trie of words.
    - DFS from each cell, traverse Trie simultaneously.
- **Code**: *(Too long for inline, but pattern is Trie + DFS with pruning)*
→ Watch NeetCode video for full implementation.
- **Time Complexity**: O(m × n × 4^(L)) where L = max word length
- **Space Complexity**: O(N) for Trie

---

### **Day 53: Min Stack**

- **LeetCode Link**: https://leetcode.com/problems/min-stack
- **NeetCode Video**: https://youtu.be/qkLl7nAwDPo
- **Concept Overview**: Design a stack that supports `getMin()` in O(1). Use **two stacks**: one for values, one for minimums.
- **Code**:
    
    ```python
    class MinStack:
        def __init__(self):
            self.stack = []
            self.minStack = []
    
        def push(self, val):
            self.stack.append(val)
            if not self.minStack or val <= self.minStack[-1]:
                self.minStack.append(val)
    
        def pop(self):
            if self.stack:
                if self.stack[-1] == self.minStack[-1]:
                    self.minStack.pop()
                self.stack.pop()
    
        def top(self):
            return self.stack[-1] if self.stack else None
    
        def getMin(self):
            return self.minStack[-1] if self.minStack else None
    
    ```
    
- **Time Complexity**: O(1) for all operations
- **Space Complexity**: O(n)

---

### **Day 54: Evaluate Reverse Polish Notation**

- **LeetCode Link**: https://leetcode.com/problems/evaluate-reverse-polish-notation
- **NeetCode Video**: https://youtu.be/iu0082c4HDE
- **Concept Overview**: Evaluate postfix expression using **stack**.
- **Approach**:
    - Push numbers.
    - On operator, pop two, apply, push result.
- **Code**:
    
    ```python
    def evalRPN(tokens):
        stack = []
        for t in tokens:
            if t in "+-*/":
                b, a = stack.pop(), stack.pop()
                if t == "+":
                    stack.append(a + b)
                elif t == "-":
                    stack.append(a - b)
                elif t == "*":
                    stack.append(a * b)
                elif t == "/":
                    stack.append(int(a / b))  # truncate toward zero
            else:
                stack.append(int(t))
        return stack[0]
    
    ```
    
- **Time Complexity**: O(n)
- **Space Complexity**: O(n)

---

### **Day 55: Generate Parentheses**

- **LeetCode Link**: https://leetcode.com/problems/generate-parentheses
- **NeetCode Video**: https://youtu.be/s9fokUqJ76A
- **Concept Overview**: Generate all valid combinations of `n` pairs. Use **backtracking** with count of open/close.
- **Code**:
    
    ```python
    def generateParenthesis(n):
        result = []
        def backtrack(s, open_count, close_count):
            if len(s) == 2 * n:
                result.append(s)
                return
            if open_count < n:
                backtrack(s + "(", open_count + 1, close_count)
            if close_count < open_count:
                backtrack(s + ")", open_count, close_count + 1)
        backtrack("", 0, 0)
        return result
    
    ```
    
- **Time Complexity**: O(4^n / √n)
- **Space Complexity**: O(n)

---

### **Day 56: Daily Temperatures**

- **LeetCode Link**: https://leetcode.com/problems/daily-temperatures
- **NeetCode Video**: https://youtu.be/cTBiBSnjO3c
- **Concept Overview**: For each day, how many days until a warmer temperature? Use **monotonic decreasing stack**.
- **Code**:
    
    ```python
    def dailyTemperatures(temperatures):
        result = [0] * len(temperatures)
        stack = []  # indices
        for i, temp in enumerate(temperatures):
            while stack and temperatures[stack[-1]] < temp:
                idx = stack.pop()
                result[idx] = i - idx
            stack.append(i)
        return result
    
    ```
    
- **Time Complexity**: O(n)
- **Space Complexity**: O(n)

---

### **Day 57: Car Fleet**

- **LeetCode Link**: https://leetcode.com/problems/car-fleet
- **NeetCode Video**: https://youtu.be/Pr6T-3yB9RM
- **Concept Overview**: Cars moving toward target. A car catches up → forms a fleet. Use **sorting by position + time to target**.
- **Code**:
    
    ```python
    def carFleet(target, position, speed):
        cars = sorted(zip(position, speed))
        times = [(target - pos) / spd for pos, spd in cars]
        fleets = 0
        while len(times) > 1:
            lead = times.pop()
            if times[-1] > lead:
                fleets += 1
            else:
                times[-1] = lead
        return fleets + len(times)
    
    ```
    
- **Time Complexity**: O(n log n)
- **Space Complexity**: O(n)

---

### **Day 58: Largest Rectangle in Histogram**

- **LeetCode Link**: https://leetcode.com/problems/largest-rectangle-in-histogram
- **NeetCode Video**: https://youtu.be/zx5Sw9130L0
- **Concept Overview**: Find largest rectangular area. Use **monotonic increasing stack** to track indices.
- **Code**:
    
    ```python
    def largestRectangleArea(heights):
        stack = []
        max_area = 0
        for i, h in enumerate(heights + [0]):
            while stack and heights[stack[-1]] > h:
                height = heights[stack.pop()]
                width = i if not stack else i - stack[-1] - 1
                max_area = max(max_area, height * width)
            stack.append(i)
        return max_area
    
    ```
    
- **Time Complexity**: O(n)
- **Space Complexity**: O(n)

---

### **Day 59: Sliding Window Maximum**

- **LeetCode Link**: https://leetcode.com/problems/sliding-window-maximum
- **NeetCode Video**: https://youtu.be/DfljaUwZsOk
- **Concept Overview**: Find max in each sliding window. Use **monotonic decreasing deque**.
- **Code**:
    
    ```python
    from collections import deque
    def maxSlidingWindow(nums, k):
        dq = deque()
        result = []
        for i, num in enumerate(nums):
            while dq and dq[0] <= i - k:
                dq.popleft()
            while dq and nums[dq[-1]] < num:
                dq.pop()
            dq.append(i)
            if i >= k - 1:
                result.append(nums[dq[0]])
        return result
    
    ```
    
- **Time Complexity**: O(n)
- **Space Complexity**: O(k)

---

### **Day 60: Find Median from Data Stream**

- **LeetCode Link**: https://leetcode.com/problems/find-median-from-data-stream
- **NeetCode Video**: https://youtu.be/itmhHWaHupI
- **Concept Overview**: Maintain median of a stream. Use **two heaps**: max-heap (left), min-heap (right).
- **Code**:
    
    ```python
    import heapq
    class MedianFinder:
        def __init__(self):
            self.small = []  # max-heap (use negative values)
            self.large = []  # min-heap
    
        def addNum(self, num):
            heapq.heappush(self.small, -num)
            if (self.small and self.large and
                -self.small[0] > self.large[0]):
                val = -heapq.heappop(self.small)
                heapq.heappush(self.large, val)
            if len(self.small) > len(self.large) + 1:
                val = -heapq.heappop(self.small)
                heapq.heappush(self.large, val)
            if len(self.large) > len(self.small) + 1:
                val = heapq.heappop(self.large)
                heapq.heappush(self.small, -val)
    
        def findMedian(self):
            if len(self.small) > len(self.large):
                return -self.small[0]
            if len(self.large) > len(self.small):
                return self.large[0]
            return (-self.small[0] + self.large[0]) / 2
    
    ```
    
- **Time Complexity**: O(log n) per add, O(1) for find
- **Space Complexity**: O(n)

---

# 📘 **Days 61–80: Graphs, Dynamic Programming, and Advanced Patterns**

---

### **Day 61: Word Ladder**

- **LeetCode Link**: https://leetcode.com/problems/word-ladder
- **NeetCode Video**: https://youtu.be/h9iTnkgv05E
- **Concept Overview**: Transform one word to another, one letter at a time. Each intermediate word must be in the dictionary. Use **BFS** to find shortest path.
- **Approach**:
    - Treat words as nodes, edges = one-letter difference.
    - BFS from `beginWord` to `endWord`.
    - For each word, generate all possible one-letter variants.
- **Code**:
    
    ```python
    from collections import deque
    def ladderLength(beginWord, endWord, wordList):
        wordSet = set(wordList)
        if endWord not in wordSet:
            return 0
        queue = deque([(beginWord, 1)])
        while queue:
            word, steps = queue.popleft()
            if word == endWord:
                return steps
            for i in range(len(word)):
                for c in 'abcdefghijklmnopqrstuvwxyz':
                    next_word = word[:i] + c + word[i+1:]
                    if next_word in wordSet:
                        wordSet.remove(next_word)
                        queue.append((next_word, steps + 1))
        return 0
    
    ```
    
- **Time Complexity**: O(M² × N) where M = word length, N = number of words
- **Space Complexity**: O(N)

---

### **Day 62: Clone Graph**

- **LeetCode Link**: https://leetcode.com/problems/clone-graph
- **NeetCode Video**: https://youtu.be/mQeF6bN8hMk
- **Concept Overview**: Deep copy a connected undirected graph. Use **BFS or DFS with a hash map** to track cloned nodes.
- **Approach**:
    - Use a dictionary to map original nodes to their clones.
    - BFS: for each node, create clone and connect neighbors.
- **Code (BFS)**:
    
    ```python
    class Node:
        def __init__(self, val=0, neighbors=None):
            self.val = val
            self.neighbors = neighbors if neighbors is not None else []
    
    def cloneGraph(node):
        if not node:
            return None
        from collections import deque
        clones = {node: Node(node.val)}
        queue = deque([node])
        while queue:
            curr = queue.popleft()
            for nei in curr.neighbors:
                if nei not in clones:
                    clones[nei] = Node(nei.val)
                    queue.append(nei)
                clones[curr].neighbors.append(clones[nei])
        return clones[node]
    
    ```
    
- **Time Complexity**: O(N + M)
- **Space Complexity**: O(N)

---

### **Day 63: Course Schedule III**

- **LeetCode Link**: https://leetcode.com/problems/course-schedule-iii
- **NeetCode Video**: https://youtu.be/neOjH6jTP7M
- **Concept Overview**: Maximize number of courses you can take, each with duration and deadline. Use **greedy + max-heap**.
- **Approach**:
    - Sort by deadline.
    - Use max-heap to store durations.
    - If adding course exceeds deadline, remove longest course.
- **Code**:
    
    ```python
    def scheduleCourse(courses):
        courses.sort(key=lambda x: x[1])
        heap = []
        time = 0
        import heapq
        for duration, lastDay in courses:
            time += duration
            heapq.heappush(heap, -duration)
            if time > lastDay:
                time += heapq.heappop(heap)  # remove longest course
        return len(heap)
    
    ```
    
- **Time Complexity**: O(n log n)
- **Space Complexity**: O(n)

---

### **Day 64: Jump Game**

- **LeetCode Link**: https://leetcode.com/problems/jump-game
- **NeetCode Video**: https://youtu.be/Yan0cv2cLy8
- **Concept Overview**: Can you reach the last index? Use **greedy**: track farthest reachable index.
- **Approach**:
    - For each index, update `farthest = max(farthest, i + nums[i])`.
    - If `farthest >= last index`, return True.
- **Code**:
    
    ```python
    def canJump(nums):
        farthest = 0
        for i in range(len(nums)):
            if i > farthest:
                return False
            farthest = max(farthest, i + nums[i])
            if farthest >= len(nums) - 1:
                return True
        return False
    
    ```
    
- **Time Complexity**: O(n)
- **Space Complexity**: O(1)

---

### **Day 65: Jump Game II**

- **LeetCode Link**: https://leetcode.com/problems/jump-game-ii
- **NeetCode Video**: https://youtu.be/dJ7sWiOoK7g
- **Concept Overview**: Minimize number of jumps to reach end. Use **BFS-like greedy**: track current reach and next reach.
- **Code**:
    
    ```python
    def jump(nums):
        if len(nums) <= 1:
            return 0
        jumps = 0
        current_end = 0
        farthest = 0
        for i in range(len(nums) - 1):
            farthest = max(farthest, i + nums[i])
            if i == current_end:
                jumps += 1
                current_end = farthest
                if current_end >= len(nums) - 1:
                    break
        return jumps
    
    ```
    
- **Time Complexity**: O(n)
- **Space Complexity**: O(1)

---

### **Day 66: Gas Station**

- **LeetCode Link**: https://leetcode.com/problems/gas-station
- **NeetCode Video**: https://youtu.be/lJwbPZGo05A
- **Concept Overview**: Can you complete a circular route? Use **greedy**: if total gas >= total cost, there’s a solution. Start from index where cumulative gas never drops below 0.
- **Code**:
    
    ```python
    def canCompleteCircuit(gas, cost):
        if sum(gas) < sum(cost):
            return -1
        start = 0
        tank = 0
        for i in range(len(gas)):
            tank += gas[i] - cost[i]
            if tank < 0:
                start = i + 1
                tank = 0
        return start
    
    ```
    
- **Time Complexity**: O(n)
- **Space Complexity**: O(1)

---

### **Day 67: House Robber**

- **LeetCode Link**: https://leetcode.com/problems/house-robber
- **NeetCode Video**: https://youtu.be/73r3KWiEvyk
- **Concept Overview**: Maximize money without robbing adjacent houses. Use **DP**: `dp[i] = max(dp[i-1], dp[i-2] + nums[i])`.
- **Code (Space Optimized)**:
    
    ```python
    def rob(nums):
        if len(nums) == 1:
            return nums[0]
        prev2 = nums[0]
        prev1 = max(nums[0], nums[1])
        for i in range(2, len(nums)):
            current = max(prev1, prev2 + nums[i])
            prev2 = prev1
            prev1 = current
        return prev1
    
    ```
    
- **Time Complexity**: O(n)
- **Space Complexity**: O(1)

---

### **Day 68: House Robber II**

- **LeetCode Link**: https://leetcode.com/problems/house-robber-ii
- **NeetCode Video**: https://youtu.be/rWAJCfYYOvM
- **Concept Overview**: Houses in a circle → can’t rob first and last together. Solve **two subproblems**: exclude first or exclude last.
- **Code**:
    
    ```python
    def rob(nums):
        if len(nums) == 1:
            return nums[0]
        def rob_range(nums_slice):
            prev2 = 0
            prev1 = 0
            for num in nums_slice:
                current = max(prev1, prev2 + num)
                prev2 = prev1
                prev1 = current
            return prev1
        return max(rob_range(nums[:-1]), rob_range(nums[1:]))
    
    ```
    
- **Time Complexity**: O(n)
- **Space Complexity**: O(1)

---

### **Day 69: Decode Ways**

- **LeetCode Link**: https://leetcode.com/problems/decode-ways
- **NeetCode Video**: https://youtu.be/6aEyTjOwlM8
- **Concept Overview**: How many ways to decode a string of digits? Use **DP**: `dp[i] = dp[i-1]` (if valid single digit) + `dp[i-2]` (if valid two-digit).
- **Code**:
    
    ```python
    def numDecodings(s):
        if not s or s[0] == '0':
            return 0
        prev2 = 1
        prev1 = 1 if s[0] != '0' else 0
        for i in range(2, len(s) + 1):
            current = 0
            if s[i-1] != '0':
                current += prev1
            two_digit = int(s[i-2:i])
            if 10 <= two_digit <= 26:
                current += prev2
            prev2, prev1 = prev1, current
        return prev1
    
    ```
    
- **Time Complexity**: O(n)
- **Space Complexity**: O(1)

---

### **Day 70: Unique Paths**

- **LeetCode Link**: https://leetcode.com/problems/unique-paths
- **NeetCode Video**: https://youtu.be/IlEsdxuD4lY
- **Concept Overview**: Robot moves from top-left to bottom-right. Only right/down. Use **combinatorics or DP**.
- **Code (DP)**:
    
    ```python
    def uniquePaths(m, n):
        dp = [1] * n
        for i in range(1, m):
            for j in range(1, n):
                dp[j] += dp[j-1]
        return dp[-1]
    
    ```
    
- **Time Complexity**: O(m × n)
- **Space Complexity**: O(n)

---

### **Day 71: Longest Increasing Subsequence**

- **LeetCode Link**: https://leetcode.com/problems/longest-increasing-subsequence
- **NeetCode Video**: https://youtu.be/cjWnW0hdF1Y
- **Concept Overview**: Find longest subsequence where elements are strictly increasing. Use **DP or binary search (patience sorting)**.
- **Code (DP)**:
    
    ```python
    def lengthOfLIS(nums):
        if not nums:
            return 0
        dp = [1] * len(nums)
        for i in range(1, len(nums)):
            for j in range(i):
                if nums[j] < nums[i]:
                    dp[i] = max(dp[i], dp[j] + 1)
        return max(dp)
    
    ```
    
- **Time Complexity**: O(n²)
- **Space Complexity**: O(n)

---

### **Day 72: Word Break**

- **LeetCode Link**: https://leetcode.com/problems/word-break
- **NeetCode Video**: https://youtu.be/Sx9NNgInc3A
- **Concept Overview**: Can the string be segmented into dictionary words? Use **DP**: `dp[i] = True` if `dp[j]` is True and `s[j:i]` in wordDict.
- **Code**:
    
    ```python
    def wordBreak(s, wordDict):
        wordSet = set(wordDict)
        dp = [False] * (len(s) + 1)
        dp[0] = True
        for i in range(1, len(s) + 1):
            for j in range(i):
                if dp[j] and s[j:i] in wordSet:
                    dp[i] = True
                    break
        return dp[-1]
    
    ```
    
- **Time Complexity**: O(n³)
- **Space Complexity**: O(n)

---

### **Day 73: Combination Sum IV**

- **LeetCode Link**: https://leetcode.com/problems/combination-sum-iv
- **NeetCode Video**: https://youtu.be/dw2nMCxG0ik
- **Concept Overview**: How many combinations sum to target? Numbers can be reused. Use **DP**: `dp[t] = sum(dp[t - num] for num in nums if t >= num)`.
- **Code**:
    
    ```python
    def combinationSum4(nums, target):
        dp = [0] * (target + 1)
        dp[0] = 1
        for t in range(1, target + 1):
            for num in nums:
                if num <= t:
                    dp[t] += dp[t - num]
        return dp[target]
    
    ```
    
- **Time Complexity**: O(t × n)
- **Space Complexity**: O(t)

---

### **Day 74: Coin Change**

- **LeetCode Link**: https://leetcode.com/problems/coin-change
- **NeetCode Video**: https://youtu.be/H9bfqoznoQc
- **Concept Overview**: Minimize number of coins to make amount. Use **DP**: `dp[a] = min(dp[a], dp[a - coin] + 1)`.
- **Code**:
    
    ```python
    def coinChange(coins, amount):
        dp = [float('inf')] * (amount + 1)
        dp[0] = 0
        for coin in coins:
            for a in range(coin, amount + 1):
                dp[a] = min(dp[a], dp[a - coin] + 1)
        return dp[amount] if dp[amount] != float('inf') else -1
    
    ```
    
- **Time Complexity**: O(amount × n)
- **Space Complexity**: O(amount)

---

### **Day 75: Longest Common Subsequence**

- **LeetCode Link**: https://leetcode.com/problems/longest-common-subsequence
- **NeetCode Video**: https://youtu.be/Ua0GhsJSlWM
- **Concept Overview**: Longest subsequence common to two strings. Use **2D DP**: `dp[i][j] = dp[i-1][j-1] + 1` if match, else `max(dp[i-1][j], dp[i][j-1])`.
- **Code**:
    
    ```python
    def longestCommonSubsequence(text1, text2):
        m, n = len(text1), len(text2)
        dp = [[0] * (n + 1) for _ in range(m + 1)]
        for i in range(1, m + 1):
            for j in range(1, n + 1):
                if text1[i-1] == text2[j-1]:
                    dp[i][j] = dp[i-1][j-1] + 1
                else:
                    dp[i][j] = max(dp[i-1][j], dp[i][j-1])
        return dp[m][n]
    
    ```
    
- **Time Complexity**: O(m × n)
- **Space Complexity**: O(m × n)

---

### **Day 76: Best Time to Buy and Sell Stock with Cooldown**

- **LeetCode Link**: https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-cooldown
- **NeetCode Video**: https://youtu.be/I7j0F7AHpb8
- **Concept Overview**: After selling, must wait one day before buying. Use **state machine DP**: `hold`, `sold`, `rest`.
- **Code**:
    
    ```python
    def maxProfit(prices):
        if not prices:
            return 0
        hold = -prices[0]  # bought
        sold = 0           # just sold
        rest = 0           # cooldown or idle
        for price in prices[1:]:
            prev_sold = sold
            sold = hold + price
            hold = max(hold, rest - price)
            rest = max(rest, prev_sold)
        return max(sold, rest)
    
    ```
    
- **Time Complexity**: O(n)
- **Space Complexity**: O(1)

---

### **Day 77: House Robber III**

- **LeetCode Link**: https://leetcode.com/problems/house-robber-iii
- **NeetCode Video**: https://youtu.be/nHR8ytpzz7c
- **Concept Overview**: Rob houses in a binary tree. Can’t rob parent and child. Use **tree DP**: return `(rob_root, not_rob_root)`.
- **Code**:
    
    ```python
    def rob(root):
        def dfs(node):
            if not node:
                return (0, 0)
            left = dfs(node.left)
            right = dfs(node.right)
            rob = node.val + left[1] + right[1]  # rob current
            not_rob = max(left) + max(right)    # skip current
            return (rob, not_rob)
        return max(dfs(root))
    
    ```
    
- **Time Complexity**: O(n)
- **Space Complexity**: O(h)

---

### **Day 78: Palindromic Substrings**

- **LeetCode Link**: https://leetcode.com/problems/palindromic-substrings
- **NeetCode Video**: https://youtu.be/4RACzI5-du8
- **Concept Overview**: Count all palindromic substrings. Use **expand around centers**.
- **Code**:
    
    ```python
    def countSubstrings(s):
        count = 0
        for i in range(len(s)):
            # Odd length
            l, r = i, i
            while l >= 0 and r < len(s) and s[l] == s[r]:
                count += 1
                l -= 1
                r += 1
            # Even length
            l, r = i, i+1
            while l >= 0 and r < len(s) and s[l] == s[r]:
                count += 1
                l -= 1
                r += 1
        return count
    
    ```
    
- **Time Complexity**: O(n²)
- **Space Complexity**: O(1)

---

### **Day 79: Maximum Product Subarray**

- **LeetCode Link**: https://leetcode.com/problems/maximum-product-subarray
- **NeetCode Video**: https://youtu.be/lXVy6YWFcRM
- **Concept Overview**: Find subarray with max product. Track both **max and min** (since negative × negative = positive).
- **Code**:
    
    ```python
    def maxProduct(nums):
        res = nums[0]
        cur_min = cur_max = 1
        for n in nums:
            if n < 0:
                cur_min, cur_max = cur_max, cur_min
            cur_max = max(n, cur_max * n)
            cur_min = min(n, cur_min * n)
            res = max(res, cur_max)
        return res
    
    ```
    
- **Time Complexity**: O(n)
- **Space Complexity**: O(1)

---

### **Day 80: Word Search III (Follow-up: Multiple Words)**

> ⚠️ Note: This is likely a misalignment — Day 80 in EdSlash is usually "Word Break II", not "Word Search III".
> 

### ✅ **Day 80: Word Break II**

- **LeetCode Link**: https://leetcode.com/problems/word-break-ii
- **NeetCode Video**: https://youtu.be/BexZ6dkNrjA *(Community solution, not official NeetCode)*
- **Concept Overview**: Return all ways to segment string into dictionary words. Use **DP + DFS (backtracking)**.
- **Code**:
    
    ```python
    def wordBreak(s, wordDict):
        wordSet = set(wordDict)
        from functools import lru_cache
        @lru_cache(None)
        def dfs(start):
            if start == len(s):
                return [""]
            sentences = []
            for end in range(start + 1, len(s) + 1):
                word = s[start:end]
                if word in wordSet:
                    for subsentence in dfs(end):
                        if subsentence:
                            sentences.append(word + " " + subsentence)
                        else:
                            sentences.append(word)
            return sentences
        return dfs(0)
    
    ```
    
- **Time Complexity**: O(2^n) in worst case
- **Space Complexity**: O(n × 2^n)