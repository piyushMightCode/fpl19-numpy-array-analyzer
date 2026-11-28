# FPL19: NumPy Array Analyzer

Reads `n` integers, builds a NumPy array, and prints the maximum, minimum, the elements at indices 1, 3, 5, ... (slicing), the array after adding 5 (vectorized), and the mean to two decimal places.

Run: `python array_analyzer.py`

## Sample 1 (all positive)

Input:
```
6
4 8 15 16 23 42
```

Output:
```
Maximum: 42
Minimum: 4
Elements at indices 1, 3, 5, ...: [ 8 16 42]
Array after adding 5: [ 9 13 20 21 28 47]
Mean: 18.00
```

## Sample 2 (zero and negatives)

Input:
```
5
-3 7 0 -10 12
```

Output:
```
Maximum: 12
Minimum: -10
Elements at indices 1, 3, 5, ...: [  7 -10]
Array after adding 5: [ 2 12  5 -5 17]
Mean: 1.20
```

## Sample 3 (minimum size, n = 2)

Input:
```
2
10 -4
```

Output:
```
Maximum: 10
Minimum: -4
Elements at indices 1, 3, 5, ...: [-4]
Array after adding 5: [15  1]
Mean: 3.00
```
