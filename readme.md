# Recursion Algorithms Project

This project demonstrates the implementation of important recursive algorithms and their time and space complexity analysis.

The following problems are covered:

1. Recursive Factorial (Simple and Using Stored Values)
2. Recursive Fibonacci (Simple and Using Stored Values)
3. Tower of Hanoi (with trace for N = 3)
4. Recursive Binary Search

---

# 1️⃣ Recursive Factorial

## Simple Recursive Version

The function calls itself until it reaches the base case (n ≤ 1).

### Time Complexity: O(n)

- One recursive call is made for each value from n down to 1.
- Total calls = n.
- Each call performs one multiplication.

➡ Time Complexity = O(n)

### Space Complexity: O(n)

- Maximum recursion depth = n.
- Each call stays in the stack until the base case.

➡ Space Complexity = O(n)

---

## Factorial Using Stored Values (Memoization)

This version stores previously calculated values to avoid recomputation.

### Time Complexity: O(n)

- Each factorial value is computed only once.
- Stored results are reused when needed.

➡ Time Complexity = O(n)

### Space Complexity: O(n)

- Recursion depth = n.
- Storage list size = n + 1.

➡ Space Complexity = O(n)

---

# 2️⃣ Recursive Fibonacci

## Simple Recursive Version

Each term is calculated using:

F(n) = F(n-1) + F(n-2)

### Time Complexity: O(2^n)

- Each call makes two recursive calls.
- Many values are recalculated multiple times.
- The recursion tree grows exponentially.

This makes the simple Fibonacci inefficient for large n.

➡ Time Complexity = O(2^n)

### Space Complexity: O(n)

- Maximum recursion depth = n.

➡ Space Complexity = O(n)

---

## Fibonacci Using Stored Values (Memoization)

Previously calculated values are stored and reused.

### Time Complexity: O(n)

- Each Fibonacci term is calculated only once.
- After storing, it is directly returned without recalculating.

➡ Time Complexity = O(n)

### Space Complexity: O(n)

- Recursion depth = n.
- Storage list size = n + 1.

➡ Space Complexity = O(n)

---

# 3️⃣ Tower of Hanoi

The recursive solution follows the rule:

T(n) = 2T(n-1) + 1

## Trace for N = 3

Move disk 1 from A to C  
Move disk 2 from A to B  
Move disk 1 from C to B  
Move disk 3 from A to C  
Move disk 1 from B to A  
Move disk 2 from B to C  
Move disk 1 from A to C  

Total moves = 7

This matches the formula:

2^n - 1  
2^3 - 1 = 7

---

### Time Complexity: O(2^n)

- Each call makes two recursive calls.
- Total number of moves follows 2^n - 1.
- Growth is exponential.

➡ Time Complexity = O(2^n)

### Space Complexity: O(n)

- Maximum recursion depth equals number of disks (n).

➡ Space Complexity = O(n)

---

# 4️⃣ Recursive Binary Search

Binary search works on sorted arrays and divides the search space into half each time.

Recurrence relation:

T(n) = T(n/2) + 1

---

### Time Complexity: O(log n)

- After each step, the array size becomes half.
- The number of times n can be divided by 2 until it becomes 1 is log₂(n).

➡ Time Complexity = O(log n)

### Space Complexity: O(log n)

- Recursion depth equals number of halvings.
- Maximum stack depth = log₂(n).

➡ Space Complexity = O(log n)

---

# Conclusion

This project demonstrates:

- Linear recursion (Factorial)
- Exponential recursion (Naive Fibonacci, Tower of Hanoi)
- Optimized recursion using storage (Memoization)
- Divide and Conquer approach (Binary Search)

It also compares efficiency between naive recursion and optimized recursive solutions.