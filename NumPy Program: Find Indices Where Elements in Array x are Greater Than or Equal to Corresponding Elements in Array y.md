# # NumPy Program: Find Indices Where Elements in Array x are Greater Than or Equal to Corresponding Elements in Array y

## 🎯 Aim
To write a Python program using **NumPy** that finds the indices where elements in array `x` are greater than or equal to their corresponding elements in array `y`.

## 🧠 Algorithm
1. **Import NumPy**: Import the NumPy library.
2. **Define Arrays**: Define two NumPy arrays, `x` and `y`, with the same shape (i.e., same number of elements).
3. **Use Boolean Indexing**: 
   - `x > y` gives a boolean array where elements of `x` are greater than `y`.
   - `x == y` gives a boolean array where elements of `x` are equal to `y`.
4. **Find Indices**: Use `np.where()` to get the indices where the conditions `x >= y` are satisfied.
5. **Print Indices**: Print the indices where the condition holds true.

## 🧾 Program

<img width="542" height="181" alt="Screenshot 2026-12-10 112401" src="https://github.com/user-attachments/assets/87244c10-d9a7-469e-8a76-3c698918974c" />

## Output

<img width="320" height="62" alt="Screenshot 2026-12-10 112406" src="https://github.com/user-attachments/assets/2d3b9197-f84f-48f9-b877-6c2e6aa23a23" />

## Result
Thus, the NumPy program to find the indices where elements of x are greater than or equal to the corresponding elements of y was written and executed successfully, and the output was verified.
