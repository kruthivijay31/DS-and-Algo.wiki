# Big O 
- Describes the worst-case scenario, or maximum execution time/maximum space used by an algorithm. 
- Quantify the performance of the algorithm for the given input.

## Some common Big O notations

### O(1) 
**Constant Time:** The algorithm takes the same amount of time to complete, regardless of the size of the input data set.

### O(N)
**Linear Time:** The execution time of the algorithm grows linearly with the input size. If the input size doubles, so does the time to complete.

### O(N^2)
**Quadratic Time:** The time complexity of these algorithms is proportional to the square of the input size. This is common with algorithms that involve nested iterations over the input data.

### O(log N)
**Logarithmic Time:** The time complexity increases logarithmically with the input size. These algorithms are quite efficient, as the increase in computation is slower compared to linear time. Binary search algorithms are an example.

### O(N log N)
**Linearithmic Time:** The execution time increases linearly with the input size, but also includes a logarithmic factor. Often seen in efficient sorting algorithms like heapsort and mergesort.