## Analise de Algoritmo

### Design and Analysis of Algorithms
Last Updated : 22 Feb, 2024
Design and Analysis of Algorithms is a fundamental aspect of computer science that involves creating efficient solutions to computational problems and evaluating their performance. DSA focuses on designing algorithms that effectively address specific challenges and analyzing their efficiency in terms of time and space complexity.

Why the Analysis of Algorithm is important?
Last Updated : 02 Nov, 2023
In this article, we will discuss why algorithm and its analysis is important? In the analysis of the algorithm, it generally focused on CPU (time) usage, Memory usage, Disk usage, and Network usage. All are important, but the most concern is about the CPU time. Be careful to differentiate between:

Performance: How much time/memory/disk/etc. is used when a program is run. This depends on the machine, compiler, etc. as well as the code we write.
Complexity: How do the resource requirements of a program or algorithm scale, i.e. what happens as the size of the problem being solved by the code gets larger.
Note: Complexity affects performance but not vice-versa.

Algorithm Analysis:
Algorithm analysis is an important part of computational complexity theory, which provides theoretical estimation for the required resources of an algorithm to solve a specific computational problem. Analysis of algorithms is the determination of the amount of time and space resources required to execute it.

#### Why Analysis of Algorithms is important?

To predict the behavior of an algorithm without implementing it on a specific computer.

It is much more convenient to have simple measures for the efficiency of an algorithm than to implement the algorithm and test the efficiency every time a certain parameter in the underlying computer system changes.

It is impossible to predict the exact behavior of an algorithm. There are too many influencing factors.

The analysis is thus only an approximation; it is not perfect.

More importantly, by analyzing different algorithms, we can compare them to determine the best one for our purpose.

#### Types of Algorithm Analysis:

**Best case**
 
**Worst case**

**Average case**

1. Best case: Define the input for which algorithm takes less time or minimum time. In the best case calculate the lower bound of an algorithm. Example: In the linear search when search data is present at the first location of large data then the best case occurs.

2. Worst Case: Define the input for which algorithm takes a long time or maximum time. In the worst calculate the upper bound of an algorithm. Example: In the linear search when search data is not present at all then the worst case occurs.

3. Average case: In the average case take all random inputs and calculate the computation time for all inputs.
And then we divide it by the total number of inputs.
          Average case = all random case time / total no of case
          

### Asymptotic Notation and Analysis (Based on input size) in Complexity Analysis of Algorithms

Last Updated : 04 May, 2023
Asymptotic Analysis is defined as the big idea that handles the above issues in analyzing algorithms. In Asymptotic Analysis, we evaluate the performance of an algorithm in terms of input size (we don’t measure the actual running time). We calculate, how the time (or space) taken by an algorithm increases with the input size. 

Asymptotic notation is a way to describe the running time or space complexity of an algorithm based on the input size. It is commonly used in complexity analysis to describe how an algorithm performs as the size of the input grows. The three most commonly used notations are Big O, Omega, and Theta.

Big O notation (O): This notation provides an upper bound on the growth rate of an algorithm’s running time or space usage. It represents the worst-case scenario, i.e., the maximum amount of time or space an algorithm may need to solve a problem. For example, if an algorithm’s running time is O(n), then it means that the running time of the algorithm increases linearly with the input size n or less.

Omega notation (?): This notation provides a lower bound on the growth rate of an algorithm’s running time or space usage. It represents the best-case scenario, i.e., the minimum amount of time or space an algorithm may need to solve a problem. For example, if an algorithm’s running time is ?(n), then it means that the running time of the algorithm increases linearly with the input size n or more.

Theta notation (?): This notation provides both an upper and lower bound on the growth rate of an algorithm’s running time or space usage. It represents the average-case scenario, i.e., the amount of time or space an algorithm typically needs to solve a problem. For example, if an algorithm’s running time is ?(n), then it means that the running time of the algorithm increases linearly with the input size n.

In general, the choice of asymptotic notation depends on the problem and the specific algorithm used to solve it. It is important to note that asymptotic notation does not provide an exact running time or space usage for an algorithm, but rather a description of how the algorithm scales with respect to input size. It is a useful tool for comparing the efficiency of different algorithms and for predicting how they will perform on large input sizes.

#### Why performance analysis? 

There are many important things that should be taken care of, like user-friendliness, modularity, security, maintainability, etc. Why worry about performance?  The answer to this is simple, we can have all the above things only if we have performance. So performance is like currency through which we can buy all the above things. Another reason for studying performance is – speed is fun! To summarize, performance == scale. Imagine a text editor that can load 1000 pages, but can spell check 1 page per minute OR an image editor that takes 1 hour to rotate your image 90 degrees left OR … you get it. If a software feature can not cope with the scale of tasks users need to perform – it is as good as dead. 

#### How to study efficiency of  algorithms?

The way to study the efficiency of an algorithm is to implement it and experiment by running the program on various test inputs while recording the time spent during each execution. A simple mechanism in Java is based on use of the currentTimeMillis() method of the System class  for collecting such running times. That method reports the number of milliseconds that have passed since a benchmark time known
as the epoch (January 1, 1970 UTC).The key is that if we record the time immediately before executing the algorithm and then immediately after it.

```javascript
long start = System.currentTimeMillis( ); // record the starting time
 /? (run the algorithm) ?/
long end = System.currentTimeMillis( ); // record the ending time
long elapsed = end ? start; //Total time elapsed
```

Measuring elapsed time  provides a reasonable reflection of an algorithm’s efficiency.

Given two algorithms for a task, how do we find out which one is better? 
One naive way of doing this is – to implement both the algorithms and run the two programs on your computer for different inputs and see which one takes less time. There are many problems with this approach for the analysis of algorithms. 

It might be possible that for some inputs, the first algorithm performs better than the second. And for some inputs second performs better. 
It might also be possible that for some inputs, the first algorithm performs better on one machine, and the second works better on another machine for some other inputs.
Asymptotic Analysis is the big idea that handles the above issues in analyzing algorithms. In Asymptotic Analysis, we evaluate the performance of an algorithm in terms of input size (we don’t measure the actual running time). We calculate, how the time (or space) taken by an algorithm increases with the input size. 

For example, let us consider the search problem (searching a given item) in a sorted array. 

The solution to above search problem includes: 

1. Linear Search (order of growth is linear) 
2. Binary Search (order of growth is logarithmic). 

To understand how Asymptotic Analysis solves the problems mentioned above in analyzing algorithms, 

let us say: 
we run the Linear Search on a fast computer A and 
Binary Search on a slow computer B and 
pick the constant values for the two computers so that it tells us exactly how long it takes for the given machine to perform the search in seconds. 

Let’s say the constant for A is 0.2 and the constant for B is 1000 which means that A is 5000 times more powerful than B. 

For small values of input array size n, the fast computer may take less time. 

But, after a certain value of input array size, the Binary Search will definitely start taking less time compared to the Linear Search even though the Binary Search is being run on a slow machine. 

The reason is the order of growth of Binary Search with respect to input size is logarithmic while the order of growth of Linear Search is linear. 

So the machine-dependent constants can always be ignored after a certain value of input size. 


Running times for this example: 

* Linear Search running time in seconds on A: 0.2 * n 

* Binary Search running time in seconds on B: 1000*log(n) 

**Challenges of Experimental Analysis**:
Experimental running times of two algorithms are difficult to directly compare unless the experiments are performed in the same hardware and software environments. Experiments can be done only on a limited set of test inputs; hence, they leave out the running times of inputs not included in the experiment (and these inputs may be important).

To overcome the challenges in the Experimental analysis Asymptotic Analysis is used.

#### Does Asymptotic Analysis always work? 
Asymptotic Analysis is not perfect, but that’s the best way available for analyzing algorithms. For example, say there are two sorting algorithms that take 1000nLogn and 2nLogn time respectively on a machine. Both of these algorithms are asymptotically the same (order of growth is nLogn). So, With Asymptotic Analysis, we can’t judge which one is better as we ignore constants in Asymptotic Analysis. 

Also, in Asymptotic analysis, we always talk about input sizes larger than a constant value. It might be possible that those large inputs are never given to your software and an asymptotically slower algorithm always performs better for your particular situation. So, you may end up choosing an algorithm that is Asymptotically slower but faster for your software.

#### Advantages or Disadvantages

**Advantages**:
Asymptotic analysis provides a high-level understanding of how an algorithm performs with respect to input size.
It is a useful tool for comparing the efficiency of different algorithms and selecting the best one for a specific problem.
It helps in predicting how an algorithm will perform on larger input sizes, which is essential for real-world applications.
Asymptotic analysis is relatively easy to perform and requires only basic mathematical skills.

**Disadvantages**:

Asymptotic analysis does not provide an accurate running time or space usage of an algorithm.
It assumes that the input size is the only factor that affects an algorithm’s performance, which is not always the case in practice.

### Worst, Average and Best Case Analysis of Algorithms

Last Updated : 14 Mar, 2024

In the previous post, we discussed how Asymptotic analysis overcomes the problems of the naive way of analyzing algorithms. But let’s take an overview of the asymptotic notation and learn about What is Worst, Average, and Best cases of an algorithm:

#### Popular Notations in Complexity Analysis of Algorithms

1. Big-O Notation
We define an algorithm’s worst-case time complexity by using the Big-O notation, which determines the set of functions grows slower than or at the same rate as the expression. Furthermore, it explains the maximum amount of time an algorithm requires to consider all input values.

2. Omega Notation
It defines the best case of an algorithm’s time complexity, the Omega notation defines whether the set of functions will grow faster or at the same rate as the expression. Furthermore, it explains the minimum amount of time an algorithm requires to consider all input values.

3. Theta Notation
It defines the average case of an algorithm’s time complexity, the Theta notation defines when the set of functions lies in both O(expression) and Omega(expression), then Theta notation is used. This is how we define a time complexity average case for an algorithm. 

#### Measurement of Complexity of an Algorithm
Based on the above three notations of Time Complexity there are three cases to analyze an algorithm:

1. Worst Case Analysis (Mostly used) 
In the worst-case analysis, we calculate the upper bound on the running time of an algorithm. We must know the case that causes a maximum number of operations to be executed. For Linear Search, the worst case happens when the element to be searched (x) is not present in the array. When x is not present, the search() function compares it with all the elements of arr[] one by one. Therefore, the worst-case time complexity of the linear search would be O(n).

2. Best Case Analysis (Very Rarely used) 
In the best-case analysis, we calculate the lower bound on the running time of an algorithm. We must know the case that causes a minimum number of operations to be executed. In the linear search problem, the best case occurs when x is present at the first location. The number of operations in the best case is constant (not dependent on n). So time complexity in the best case would be ?(1) 

3. Average Case Analysis (Rarely used) 
In average case analysis, we take all possible inputs and calculate the computing time for all of the inputs. Sum all the calculated values and divide the sum by the total number of inputs. We must know (or predict) the distribution of cases. For the linear search problem, let us assume that all cases are uniformly distributed (including the case of x not being present in the array). So we sum all the cases and divide the sum by (n+1). Following is the value of average-case time complexity. 

> $$Average Case Time = \sum_{i=1}^{n}\frac{\theta (i)}{(n+1)} = \frac{\theta (\frac{(n+1)*(n+2)}{2})}{(n+1)} = \theta (n)$$

#### Which Complexity analysis is generally used?
Below is the ranked mention of complexity analysis notation based on popularity:

1. Worst Case Analysis: 
Most of the time, we do worst-case analyses to analyze algorithms. In the worst analysis, we guarantee an upper bound on the running time of an algorithm which is good information. 

2. Average Case Analysis 
The average case analysis is not easy to do in most practical cases and it is rarely done. In the average case analysis, we must know (or predict) the mathematical distribution of all possible inputs. 

3. Best Case Analysis 
The Best Case analysis is bogus. Guaranteeing a lower bound on an algorithm doesn’t provide any information as in the worst case, an algorithm may take years to run.

#### Interesting information about asymptotic notations:

A) For some algorithms, all the cases (worst, best, average) are asymptotically the same. i.e., there are no worst and best cases. 

Example:  Merge Sort does ?(n log(n)) operations in all cases.

B) Where as most of the other sorting algorithms have worst and best cases. 

Example 1: In the typical implementation of Quick Sort (where pivot is chosen as a corner element), the worst occurs when the input array is already sorted and the best occurs when the pivot elements always divide the array into two halves.

Example 2: For insertion sort, the worst case occurs when the array is reverse sorted and the best case occurs when the array is sorted in the same order as output.

#### Examples with their complexity analysis:

1. Linear search algorithm:

```javascript
// javascript implementation of the approach

     // Linearly search x in arr. If x is present then
    // return the index, otherwise return -1
    function search(arr , n , x) {
        var i;
        for (i = 0; i < n; i++) {
            if (arr[i] == x) {
                return i;
            }
        }
        return -1;
    }

    /* Driver program to test above functions */
    
        var arr = [ 1, 10, 30, 15 ];
        var x = 30;
        var n = arr.length;
        document.write(x+" is present at index "+ search(arr, n, x));
```


**Output**

30 is present at index 2


**Time Complexity Analysis*: (In Big-O notation)

**Best Case**: O(1), This will take place if the element to be searched is on the first index of the given list. So, the number of comparisons, in this case, is 1.

**Average Case**: O(n), This will take place if the element to be searched is on the middle index of the given list.

**Worst Case**: O(n), This will take place if:

The element to be searched is on the last index

The element to be searched is not present on the list

2. In this example, we will take an array of length (n) and deals with the following cases :

If (n) is even then our output will be 0

If (n) is odd then our output will be the sum of the elements of the array.

```javascript
// Javascript implementation of the approach
      function getSum(arr, n) {
        if (n % 2 == 0) {
          // (n) is even
          return 0;
        }
        var sum = 0;
        for (var i = 0; i < n; i++) {
          sum += arr[i];
        }
        return sum; //  (n) is odd
      }

      // Driver's Code

      // Declaring two array one of length odd and other of
      // length even;
      var arr = [1, 2, 3, 4];
      var a = [1, 2, 3, 4, 5];

      // Function call
      console.log(getSum(arr, 4)); //print 0 because (n) is even
      console.log(getSum(a, 5)); // print sum because (n) is odd
      
      // This code is contributed by satwiksuman.
```


Output
0
15


#### Time Complexity Analysis:

Best Case: The order of growth will be constant because in the best case we are assuming that (n) is even.

Average Case: In this case, we will assume that even and odd are equally likely, therefore Order of growth will be linear

Worst Case: The order of growth will be linear because in this case, we are assuming that (n) is always odd.

Worst, Average, and Best Case Analysis of Algorithms is a technique used to analyze the performance of algorithms under different conditions. Here are some advantages, disadvantages, important points, and reference books related to this analysis technique:

**Advantages**:
This technique allows developers to understand the performance of algorithms under different scenarios, which can help in making informed decisions about which algorithm to use for a specific task.
Worst case analysis provides a guarantee on the upper bound of the running time of an algorithm, which can help in designing reliable and efficient algorithms.
Average case analysis provides a more realistic estimate of the running time of an algorithm, which can be useful in real-world scenarios.

**Disadvantages**:
This technique can be time-consuming and requires a good understanding of the algorithm being analyzed.
Worst case analysis does not provide any information about the typical running time of an algorithm, which can be a disadvantage in real-world scenarios.
Average case analysis requires knowledge of the probability distribution of input data, which may not always be available.

**Important points**:
The worst case analysis of an algorithm provides an upper bound on the running time of the algorithm for any input size.
The average case analysis of an algorithm provides an estimate of the running time of the algorithm for a random input.
The best case analysis of an algorithm provides a lower bound on the running time of the algorithm for any input size.
The big O notation is commonly used to express the worst case running time of an algorithm.
Different algorithms may have different best, average, and worst case running times.


Asymptotic analysis can sometimes be misleading, as two algorithms with the same asymptotic complexity may have different actual running times or space usage.

It is not always straightforward to determine the best asymptotic complexity for an algorithm, as there may be trade-offs between time and space complexity.


### Types of Asymptotic Notations in Complexity Analysis of Algorithms

Last Updated : 13 Apr, 2024

We have discussed Asymptotic Analysis, and Worst, Average, and Best Cases of Algorithms. The main idea of asymptotic analysis is to have a measure of the efficiency of algorithms that don’t depend on machine-specific constants and don’t require algorithms to be implemented and time taken by programs to be compared. Asymptotic notations are mathematical tools to represent the time complexity of algorithms for asymptotic analysis.

#### Asymptotic Notations:

**Asymptotic Notations** are mathematical tools used to analyze the performance of algorithms by understanding how their efficiency changes as the input size grows.

These notations provide a concise way to express the behavior of an algorithm’s time or space complexity as the input size approaches infinity.

Rather than comparing algorithms directly, asymptotic analysis focuses on understanding the relative growth rates of algorithms’ complexities.

It enables comparisons of algorithms’ efficiency by abstracting away machine-specific constants and implementation details, focusing instead on fundamental trends.

Asymptotic analysis allows for the comparison of algorithms’ space and time complexities by examining their performance characteristics as the input size varies.

By using asymptotic notations, such as Big O, Big Omega, and Big Theta, we can categorize algorithms based on their worst-case, best-case, or average-case time or space complexities, providing valuable insights into their efficiency.

There are mainly three asymptotic notations:

* Big-O Notation (O-notation)

* Omega Notation (Ω-notation)

* Theta Notation (Θ-notation)

1. Theta Notation (Θ-Notation):

Theta notation encloses the function from above and below. Since it represents the upper and the lower bound of the running time of an algorithm, it is used for analyzing the average-case complexity of an algorithm.

* Theta (Average Case) 

You add the running times for each possible input combination and take the average in the average case.

Let g and f be the function from the set of natural numbers to itself. The function f is said to be Θ(g), if there are constants c1, c2 > 0 and a natural number n0 such that c1* g(n) ≤ f(n) ≤ c2 * g(n) for all n ≥ n0

Mathematical Representation of Theta notation:

Θ (g(n)) = {f(n): there exist positive constants c1, c2 and n0 such that 0 ≤ c1 * g(n) ≤ f(n) ≤ c2 * g(n) for all n ≥ n0}

Note: Θ(g) is a set

The above expression can be described as if f(n) is theta of g(n), then the value f(n) is always between c1 * g(n) and c2 * g(n) for large values of n (n ≥ n0). The definition of theta also requires that f(n) must be non-negative for values of n greater than n0.

The execution time serves as both a lower and upper bound on the algorithm’s time complexity. 

It exist as both, most, and least boundaries for a given input value.

A simple way to get the Theta notation of an expression is to drop low-order terms and ignore leading constants. For example, Consider the expression 3n3 + 6n2 + 6000 = Θ(n3), the dropping lower order terms is always fine because there will always be a number(n) after which Θ(n3) has higher values than Θ(n2) irrespective of the constants involved. For a given function g(n), we denote Θ(g(n)) is following set of functions. 

Examples:

```
{ 100 , log (2000) , 10^4 } belongs to Θ(1)
{ (n/4) , (2n+3) , (n/100 + log(n)) } belongs to Θ(n)
{ (n^2+n) , (2n^2) , (n^2+log(n))} belongs to Θ( n2)
```

Note: Θ provides exact bounds.

2. Big-O Notation (O-notation):

Big-O notation represents the upper bound of the running time of an algorithm. Therefore, it gives the worst-case complexity of an algorithm.

* It is the most widely used notation for Asymptotic analysis.
* It specifies the upper bound of a function.
* The maximum time required by an algorithm or the worst-case time complexity.
* It returns the highest possible output value(big-O) for a given input.
* Big-Oh(Worst Case) It is defined as the condition that allows an algorithm to complete statement execution in the longest amount of time possible.
 

If f(n) describes the running time of an algorithm, f(n) is O(g(n)) if there exist a positive constant C and n0 such that, 0 ≤ f(n) ≤ cg(n) for all n ≥ n0

It returns the highest possible output value (big-O)for a given input.

The execution time serves as an upper bound on the algorithm’s time complexity.

Mathematical Representation of Big-O Notation:

O(g(n)) = { f(n): there exist positive constants c and n0 such that 0 ≤ f(n) ≤ cg(n) for all n ≥ n0 }

For example, Consider the case of Insertion Sort. It takes linear time in the best case and quadratic time in the worst case. We can safely say that the time complexity of the Insertion sort is O(n2). 
Note: O(n2) also covers linear time. 

If we use Θ notation to represent the time complexity of Insertion sort, we have to use two statements for best and worst cases: 

The worst-case time complexity of Insertion Sort is Θ(n2).
The best case time complexity of Insertion Sort is Θ(n). 
The Big-O notation is useful when we only have an upper bound on the time complexity of an algorithm. Many times we easily find an upper bound by simply looking at the algorithm.  

 Examples :

```
{ 100 , log (2000) , 10^4 } belongs to O(1)
U { (n/4) , (2n+3) , (n/100 + log(n)) } belongs to O(n)
U { (n^2+n) , (2n^2) , (n^2+log(n))} belongs to O( n^2) 
```

Note: Here, U represents union, we can write it in these manner because O provides exact or upper bounds .

3. Omega Notation (Ω-Notation):

Omega notation represents the lower bound of the running time of an algorithm. Thus, it provides the best case complexity of an algorithm.

The execution time serves as a lower bound on the algorithm’s time complexity.

It is defined as the condition that allows an algorithm to complete statement execution in the shortest amount of time.

Let g and f be the function from the set of natural numbers to itself. The function f is said to be Ω(g), if there is a constant c > 0 and a natural number n0 such that c*g(n) ≤ f(n) for all n ≥ n0

Mathematical Representation of Omega notation :
Ω(g(n)) = { f(n): there exist positive constants c and n0 such that 0 ≤ cg(n) ≤ f(n) for all n ≥ n0 }

Let us consider the same Insertion sort example here. The time complexity of Insertion Sort can be written as Ω(n), but it is not very useful information about insertion sort, as we are generally interested in worst-case and sometimes in the average case. 

Examples :

```
{ (n^2+n) , (2n^2) , (n^2+log(n))} belongs to Ω( n^2)
U { (n/4) , (2n+3) , (n/100 + log(n)) } belongs to Ω(n)
U { 100 , log (2000) , 10^4 } belongs to Ω(1)
```

Note: Here, U represents union, we can write it in these manner because Ω provides exact or lower bounds.

#### Properties of Asymptotic Notations: 

1. General Properties:
If f(n) is O(g(n)) then a*f(n) is also O(g(n)), where a is a constant.

Example:

f(n) = 2n²+5 is O(n²) 
then, 7*f(n) = 7(2n²+5) = 14n²+35 is also O(n²).

Similarly, this property satisfies both Θ and Ω notation.

We can say,

If f(n) is Θ(g(n)) then a*f(n) is also Θ(g(n)), where a is a constant. 
If f(n) is Ω (g(n)) then a*f(n) is also Ω (g(n)), where a is a constant.

2. Transitive Properties:
If f(n) is O(g(n)) and g(n) is O(h(n)) then f(n) = O(h(n)).

Example:

If f(n) = n, g(n) = n² and h(n)=n³
n is O(n²) and n² is O(n³) then, n is O(n³)

Similarly, this property satisfies both Θ and Ω notation.

We can say,

If f(n) is Θ(g(n)) and g(n) is Θ(h(n)) then f(n) = Θ(h(n)) .
If f(n) is Ω (g(n)) and g(n) is Ω (h(n)) then f(n) = Ω (h(n))

3. Reflexive Properties: 
Reflexive properties are always easy to understand after transitive.
If f(n) is given then f(n) is O(f(n)). Since MAXIMUM VALUE OF f(n) will be f(n) ITSELF!
Hence x = f(n) and y = O(f(n) tie themselves in reflexive relation always.

Example:

f(n) = n² ; O(n²) i.e O(f(n))
Similarly, this property satisfies both Θ and Ω notation.   

We can say that,

If f(n) is given then f(n) is Θ(f(n)).
If f(n) is given then f(n) is Ω (f(n)).

4. Symmetric Properties: 
If f(n) is Θ(g(n)) then g(n) is Θ(f(n)).

Example:

If(n) = n² and g(n) = n²
then, f(n) = Θ(n²) and g(n) = Θ(n²)

This property only satisfies for Θ notation.

5. Transpose Symmetric Properties:
If f(n) is O(g(n)) then g(n) is Ω (f(n)).

Example:

If(n) = n , g(n) = n²
then n is O(n²) and n² is Ω (n) 

This property only satisfies O and Ω notations.

6. Some More Properties: 
1. If f(n) = O(g(n)) and f(n) = Ω(g(n)) then f(n) = Θ(g(n))
2. If f(n) = O(g(n)) and d(n)=O(e(n)) then f(n) + d(n) = O( max( g(n), e(n) )) 

Example:

f(n) = n i.e O(n) 
d(n) = n² i.e O(n²) 
then f(n) + d(n) = n + n² i.e O(n²)

3. If f(n)=O(g(n)) and d(n)=O(e(n)) then f(n) * d(n) = O( g(n) * e(n))

Example: 

f(n) = n i.e O(n) 
d(n) = n² i.e O(n²)
then f(n) * d(n) = n * n² = n³ i.e O(n³)
___

Note: If  f(n) = O(g(n)) then g(n) = Ω(f(n))  

### Examples of Big-O analysis

Last Updated : 02 Nov, 2023

Prerequisite: Analysis of Algorithms | Big-O analysis

In the previous article, the analysis of the algorithm using Big O asymptotic notation is discussed. In this article, some examples are discussed to illustrate the Big O time complexity notation and also learn how to compute the time complexity of any program.

There are different asymptotic notations in which the time complexities of algorithms are measured. Here, the ”O”(Big O) notation is used to get the time complexities. Time complexity esti­mates the time to run an algo­rithm. It’s calcu­lated by counting the elemen­tary opera­tions. It is always a good practice to know the reason for execution time in a way that depends only on the algorithm and its input. This can be achieved by choosing an elementary operation, which the algorithm performs repeatedly, and define the time complexity T(N) as the number of such operations the algorithm performs given an array of length N.

**Example 1**:

The time complexity for the loop with elementary operations: Assuming these operations take unit time for execution. This unit time can be denoted by O(1). If the loop runs for N times without any comparison. Below is the illustration for the same:

```javascript
// Javascript program to illustrate time
// complexity for single for-loop

// Driver Code
let a = 0;
let b = 0;
let N = 4; 
let M = 4;

// This loop runs for N time
for (let i = 0; i < N; i++) {
	a = a + 10;
}

// This loop runs for M time
for (let i = 0; i < M; i++) {
	b = b + 40;
}

document.write(a +' ' + b);

// This code is contributed by Shubham Singh
</script>
```


**Output**

40 160

Explanation: The Time complexity here will be O(N + M). Loop one is a single for-loop that runs N times and calculation inside it takes O(1) time. Similarly, another loop takes M times by combining both the different loops takes by adding them 
is O( N + M + 1) = O( N + M).

**Example 2**:

After getting familiar with the elementary operations and the single loop. Now, to find the time complexity for nested loops, assume that two loops with a different number of iterations. It can be seen that, if the outer loop runs once, the inner will run M times, giving us a series as M + M + M + M + M……….N times, this can be written as N * M. Below is the illustration for the same:

```javascript
// Javascript program to illustrate time
// complexity for Nested loops

// Driver Code
let a = 0;
let b = 0;
let N = 4; 
let M = 5;

// Nested loops
for (let i = 0; i < N; i++) {
	for (let j = 0; j < M; j++) {
		a = a + j;
		
		// Print the current
		// value of a
		document.write(a +' ');
	}
	document.write('<br>');
}



```


**Output**

0 1 3 6 10 

10 11 13 16 20 

20 21 23 26 30 

30 31 33 36 40

**Example 3**:

After getting the above problems. Let’s have two iterators in which, outer one runs N/2 times, and we know that the time complexity of a loop is considered as O(log N), if the iterator is divided / multiplied by a constant amount K then the time complexity is considered as O(logK N). Below is the illustration of the same:

```javascript
// Javascript program to illustrate time
// complexity of the form O(log2 N)

// Driver Code
var N = 8, k = 0;

// First loop run N/2 times
for (var i = parseInt(N / 2); i <= N; i++) {
	// Inner loop run log N
	// times for all i
	
	for (var j = 2; j <= N;j = j * 2) {
		// Print the value k
		document.write(k +" ");
		k = k + parseInt(N / 2);
	}
}

//This code is contributed By Shubham Singh 
```


**Output**

0 4 8 12 16 20 24 28 32 36 40 44 48 52 56

**Example 4**:

Now, let’s understand the while loop and try to update the iterator as an expression. Below is the illustration for the same: 


```javascript
// javaScript program to illustrate time
// complexity while updating the
// iteration


// Driver Code
function main()
{
	var N = 18;
	var i = N, a = 0;

	// Iterate until i is greater
	// than 0
	while (i > 0) {

		// Print the value of a
		document.write(a +" ");
		a = a + i;

		// Update i
		i = parseInt(i / 2);
	}
}

main();

// This code is contributed by Shubham Singh
```



Output

0 18 27 31 33

Explanation: The equation for above code can be given as:  

=> (N/2)K = 1 (for k iterations) 

=> N = 2k (taking log on both sides) 

=> k = log(N) base 2. 

Therefore, the time complexity will be 

T(N) = O(log N)

**Example 5**: 

Another way of finding the time complexity is converting them into an expression and use the following to get the required result. Given an expression based on the algorithm, the task is to solve and find the time complexity. This methodology is easier as it uses a basic mathematical calculation to expand a given formula to get a particular solution. Below are the two examples to understand the method.

Steps: 

1. Find the solution for (N – 1)th iteration/step.
2. Similarly, calculate for the next step.
3. Once, you get familiar with the pattern, find a solution for the Kth step.
4. Find the solution for N times, and solve for obtained expression.

Below is the illustration for the same: 

Let the expression be:

```
T(N) = 3*T(N – 1).

T(N) = 3*(3T(N-2))
T(N) = 3*3*(3T(N – 3))

For k times:
T(N) = (3^k – 1)*(3T(N – k)) 
 

For N times:
T(N) = 3^N – 1 (3T(N – N))
T(N) = 3^N – 1 *3(T(0))
T(N) = 3^N * 1 
T(N) = 3^N 
```

The third and the simplest method is to use the Master’s Theorem or calculating time complexities. For finding time complexity using the Master’s Theorem, please refer to this article.

For more details, please refer: Design and Analysis of Algorithms.

___

### How to analyse Complexity of Recurrence Relation

Last Updated : 15 Feb, 2023

The analysis of the complexity of a recurrence relation involves finding the asymptotic upper bound on the running time of a recursive algorithm. This is usually done by finding a closed-form expression for 
the number of operations performed by the algorithm as a function of the input size, and then determining the order of growth of the expression as the input size becomes large.

Here are the general steps to analyze the complexity of a recurrence relation:

* Substitute the input size into the recurrence relation to obtain a sequence of terms.

* Identify a pattern in the sequence of terms, if any, and simplify the recurrence relation to obtain a closed-form expression for the number of operations performed by the algorithm.

* Determine the order of growth of the closed-form expression by using techniques such as the Master Theorem, or by finding the dominant term and ignoring lower-order terms.

* Use the order of growth to determine the asymptotic upper bound on the running time of the algorithm, which can be expressed in terms of big O notation.

It’s important to note that the above steps are just a general outline and that the specific details of how to analyze the complexity of a recurrence relation can vary greatly depending on the specific recurrence relation being analyzed.

In the previous post, we discussed the analysis of loops. Many algorithms are recursive. When we analyze them, we get a recurrence relation for time complexity. We get running time on an input of size n as a function of n and the running time on inputs of smaller sizes. For example in Merge Sort, to sort a given array, we divide it into two halves and recursively repeat the process for the two halves. Finally, we merge the results. Time complexity of Merge Sort can be written as  `T(n) = 2T(n/2) + cn`. There are many other algorithms like Binary Search, Tower of Hanoi, etc. 

need of solving recurrences:

The solution of recurrences is important because it provides information about the running time of a recursive algorithm. By solving a recurrence, we can determine the asymptotic upper bound on the number of operations performed by the algorithm, which is crucial for evaluating the efficiency and scalability of the algorithm.

**Here are some of the reasons for solving recurrences**:

* Algorithm Analysis: Solving a recurrence is an important step in analyzing the time complexity of a recursive algorithm. This information can then be used to determine the best algorithm for a particular problem, or to optimize an existing algorithm.

* Performance Comparison: By solving recurrences, it is possible to compare the running times of different algorithms, which can be useful in selecting the best algorithm for a particular use case.

* Optimization: By understanding the running time of an algorithm, it is possible to identify bottlenecks and make optimizations to improve the performance of the algorithm.

* Research: Solving recurrences is an essential part of research in computer science, as it helps to understand the behavior of algorithms and to develop new algorithms.

Overall, solving recurrences plays a crucial role in the analysis, design, and optimization of algorithms, and is an important topic in computer science.
There are mainly three ways of solving recurrences:

**Substitution Method**: 

We make a guess for the solution and then we use mathematical induction to prove the guess is correct or incorrect. 

For example consider the recurrence `T(n) = 2T(n/2) + n`

We guess the solution as `T(n) = O(nLogn)`. Now we use induction to prove our guess.

We need to prove that `T(n) <= cnLogn`. We can assume that it is true for values smaller than **n**.

```
T(n) = 2T(n/2) + n
     <= 2cn/2Log(n/2) + n
       =  cnLogn – cnLog2 + n
       =  cnLogn – cn + n
    <= cnLogn
```
    
#### Recurrence Tree Method:
In this method, we draw a recurrence tree and calculate the time taken by every level of the tree. Finally, we sum the work done at all levels. To draw the recurrence tree, we start from the given recurrence and keep drawing till we find a pattern among levels. The pattern is typically arithmetic or geometric series. 
 
```

For example, consider the recurrence relation 

T(n) = T(n/4) + T(n/2) + cn2

            cn2
            /      \
  T(n/4)     T(n/2)

If we further break down the expression T(n/4) and T(n/2), 
we get the following recursion tree.

                    cn2
              /             \      
    c(n2)/16          c(n2)/4
   /         \            /         \
T(n/16)  T(n/8)  T(n/8)    T(n/4) 

Breaking down further gives us following

                       cn2 
                /                \     
       c(n2)/16              c(n2)/4
    /          \                 /          \
c(n2)/256  c(n2)/64  c(n2)/64   c(n2)/16
 /    \            /    \      /    \        /    \  

```

To know the value of `T(n)`, we need to calculate the sum of tree 
nodes level by level. If we sum the above tree level by level, 

we get the following series `T(n)  = c(n^2 + 5(n^2)/16 + 25(n^2)/256) + ….`
The above series is a geometrical progression with a ratio of `5/16`.

To get an upper bound, we can sum the infinite series. We get the sum as `(n2)/(1 – 5/16)` which is O(n2)

#### Master Method: 

Master Method is a direct way to get the solution. The master method works only for the following type of recurrences or for recurrences that can be transformed into the following type. 
 

`T(n) = aT(n/b) + f(n) where a >= 1 and b > 1`

There are the following three cases: 
```
If f(n) = O(nc) where c < Logba then T(n) = ?(nLogba) 
If f(n) = ?(nc) where c = Logba then T(n) = ?(ncLog n) 
If f(n) = ?(nc) where c > Logba then T(n) = ?(f(n)) 
```

#### How does this work? 

The master method is mainly derived from the recurrence tree method. If we draw the recurrence tree of `T(n) = aT(n/b) + f(n)`, 
we can see that the work done at the root is `f(n)`, and work done at all leaves is ?
`(nc)` where c is Logba. And the height of the recurrence tree is Logbn 
 
 
 
In the recurrence tree method, we calculate the total work done. If the work done at leaves is polynomially more, then leaves are the dominant part, and our result becomes the work done at leaves (Case 1). If work done at leaves and root is asymptotically the same, then our result becomes height multiplied by work done at any level (Case 2). If work done at the root is asymptotically more, then our result becomes work done at the root (Case 3). 

#### Examples of some standard algorithms whose time complexity can be evaluated using the Master Method 

* Merge Sort: `T(n) = 2T(n/2) + ?(n)`. It falls in case 2 as c is 1 and Logba] is also 1. So the solution is ?(n Logn) 

* Binary Search: `T(n) = T(n/2) + ?(1)`. It also falls in case 2 as c is 0 and Logba is also 0. So the solution is ?(Logn) 


Notes: 

It is not necessary that a recurrence of the form T(n) = aT(n/b) + f(n) can be solved using Master Theorem. 
The given three cases have some gaps between them. For example, the recurrence T(n) = 2T(n/2) + n/Logn cannot be solved using master method. 
Case 2 can be extended for f(n) = ?(ncLogkn) 
If f(n) = ?(ncLogkn) for some constant k >= 0 and c = Logba, then T(n) = ?(ncLogk+1n) 

___


### How to Analyse Loops for Complexity Analysis of Algorithms

Last Updated : 08 Mar, 2024

We have discussed Asymptotic Analysis,  Worst, Average and Best Cases and Asymptotic Notations in previous posts. In this post, an analysis of iterative programs with simple examples is discussed. 

The analysis of loops for the complexity analysis of algorithms involves finding the number of operations performed by a loop as a function of the input size. This is usually done by determining the number of iterations of the loop and the number of operations performed in each iteration.

Here are the general steps to analyze loops for complexity analysis:

* Determine the number of iterations of the loop. This is usually done by analyzing the loop control variables and the loop termination condition.

* Determine the number of operations performed in each iteration of the loop. This can include both arithmetic operations and data access operations, such as array accesses or memory accesses.

* Express the total number of operations performed by the loop as a function of the input size. This may involve using mathematical expressions or finding a closed-form expression for the number of operations performed by the loop.

* Determine the order of growth of the expression for the number of operations performed by the loop. This can be done by using techniques such as big O notation or by finding the dominant term and ignoring lower-order terms.

#### Constant Time Complexity O(1):

The time complexity of a function (or set of statements) is considered as O(1) if it doesn’t contain a loop, recursion, and call to any other non-constant time function. 
 i.e. set of non-recursive and non-loop statements

In computer science, O(1) refers to constant time complexity, which means that the running time of an algorithm remains constant and does not depend on the size of the input. This means that the execution time of an O(1) algorithm will always take the same amount of time regardless of the input size. An example of an O(1) algorithm is accessing an element in an array using an index.

Example: 

swap() function has O(1) time complexity. 
A loop or recursion that runs a constant number of times is also considered O(1). For example, the following loop is O(1).

```
// Here c is a constant
for (var i = 1; i <= c; i++) {
	// some O(1) expressions
}
```

#### Linear Time Complexity O(n):

The Time Complexity of a loop is considered as O(n) if the loop variables are incremented/decremented by a constant amount. For example following functions have O(n) time complexity. Linear time complexity, denoted as O(n), is a measure of the growth of the running time of an algorithm proportional to the size of the input. In an O(n) algorithm, the running time increases linearly with the size of the input. For example, searching for an element in an unsorted array or iterating through an array and performing a constant amount of work for each element would be O(n) operations. In simple words, for an input of size n, the algorithm takes n steps to complete the operation.

```
// Here c is a positive integer constant
for (int i = 1; i <= n; i = i + c) {
	// some O(1) expressions
}
```

```
for (int i = n; i > 0; i = i - c) {
	// some O(1) expressions
}
// This code is contributed by Kshitij
```


#### Quadratic Time Complexity O(nc):

The time complexity is defined as an algorithm whose performance is directly proportional to the squared size of the input data, as in nested loops it is equal to the number of times the innermost statement is executed. For example, the following sample loops have O(n2) time complexity 

Quadratic time complexity, denoted as O(n^2), refers to an algorithm whose running time increases proportional to the square of the size of the input. In other words, for an input of size n, the algorithm takes n * n steps to complete the operation. An example of an O(n^2) algorithm is a nested loop that iterates over the entire input for each element, performing a constant amount of work for each iteration. This results in a total of n * n iterations, making the running time quadratic in the size of the input.

```
for (var i = 1; i <= n; i += c) {
	for (var j = 1; j <= n; j += c) {
		// some O(1) expressions
	}
}

for (var i = n; i > 0; i -= c) {
	for (var j = i + 1; j <= n; j += c) {
		// some O(1) expressions
	}
}
```


#### Logarithmic Time Complexity O(Log n):

The time Complexity of a loop is considered as O(Logn) if the loop variables are divided/multiplied by a constant amount. And also for recursive calls in the recursive function, the Time Complexity is considered as O(Logn).

```
for (var i = 1; i <= n; i *= c) {
	// some O(1) expressions
}
for (var i = n; i > 0; i /= c) {
	// some O(1) expressions
}
```


```
// Recursive function
function recurse(n)
{
	if (n <= 0)
		return;
	else {
		// some O(1) expressions
	}
	recurse(n/c);
// Here c is positive integer constant greater than 1
}
```


#### Logarithmic Time Complexity O(Log Log n):

The Time Complexity of a loop is considered as O(LogLogn) if the loop variables are reduced/increased exponentially by a constant amount. 

```
// Here c is a constant greater than 1
for (var i = 2; i <= n; i = i**c) {
	// some O(1) expressions
}
// Here fun is sqrt or cuberoot or any other constant root
for (var i = n; i > 1; i = fun(i)) {
	// some O(1) expressions
}
```

#### Factorial Complexity: 

It imposes a complexity of O(n!). For N input data size, it executes the order of N! steps on N elements to solve a given problem.

```
// Function to print permutations of string
// This function takes three parameters:
// 1. String
// 2. Starting index of the string
// 3. Ending index of the string.
function permute(a, l, r) {
    // Base case
    if (l == r)
        console.log(a);
    else {
        // Permutations made
        for (let i = l; i <= r; i++) {

            // Swapping done
            a = swap(a, l, i);

            // Recursion called
            permute(a, l + 1, r);

            // backtrack
            a = swap(a, l, i);
        }
    }
}

// Utility function to swap characters at position i and j in a string
function swap(str, i, j) {
    const arr = str.split('');
    const temp = arr[i];
    arr[i] = arr[j];
    arr[j] = temp;
    return arr.join('');
}

// Driver Code
let str = "ABC";
let n = str.length;

// Function call
permute(str, 0, n - 1);
```


#### Exponential Complexity: 

It imposes a complexity of O(2N), O(N!), O(nk), …. For N elements, it will execute the order of the count of operations that is exponentially dependable on the input data size. 

```
// Function to check if there is a subset of set[] with sum equal to given sum
function isSubsetSum(set, n, sum) {
    // Base Cases
    if (sum === 0)
        return true;
    if (n === 0)
        return false;

    // If last element is greater than sum, then ignore it
    if (set[n - 1] > sum)
        return isSubsetSum(set, n - 1, sum);

    /* else, check if sum can be obtained by either:
        (a) including the last element
        (b) excluding the last element */
    return isSubsetSum(set, n - 1, sum) || isSubsetSum(set, n - 1, sum - set[n - 1]);
}

// Driver code
let set = [3, 34, 4, 12, 5, 2];
let sum = 9;
let n = set.length;
if (isSubsetSum(set, n, sum))
    console.log("Found a subset with given sum");
else
    console.log("No subset with given sum");
```


#### How to combine the time complexities of consecutive loops? 

When there are consecutive loops, we calculate time complexity as a sum of the time complexities of individual loops. 

To combine the time complexities of consecutive loops, you need to consider the number of iterations performed by each loop and the amount of work performed in each iteration. The total time complexity of the algorithm can be calculated by multiplying the number of iterations of each loop by the time complexity of each iteration and taking the maximum of all possible combinations.

For example, consider the following code:

```
for i in range(n):
  for j in range(m):
    # some constant time operation
Here, the outer loop performs n iterations, and the inner loop performs m iterations for each iteration of the outer loop. So, the total number of iterations performed by the inner loop is n * m, and the total time complexity is O(n * m).
```

In another example, consider the following code:

```
for i in range(n):
  for j in range(i):
    # some constant time operation
```
    
Here, the outer loop performs n iterations, and the inner loop performs i iterations for each iteration of the outer loop, where i is the current iteration count of the outer loop. The total number of iterations performed by the inner loop can be calculated by summing the number of iterations performed in each iteration of the outer loop, which is given by the formula sum(i) from i=1 to n, which is equal to `n * (n + 1) / 2`. Hence, the total time complex

```
for (var i = 1; i <= m; i += c) {
	// some O(1) expressions
}
for (var i = 1; i <= n; i += c) {
	// some O(1) expressions
}
```

```
// Time complexity of above code is O(m) + O(n) which is O(m + n) 
// If m == n, the time complexity becomes O(2n) which is O(n).
```

  
#### How to calculate time complexity when there are many if, else statements inside loops? 

As discussed here, the worst-case time complexity is the most useful among best, average and worst. Therefore we need to consider the worst case. We evaluate the situation when values in if-else conditions cause a maximum number of statements to be executed. 
For example, consider the linear search function where we consider the case when an element is present at the end or not present at all. 
When the code is too complex to consider all if-else cases, we can get an upper bound by ignoring if-else and other complex control statements. 

#### How to calculate the time complexity of recursive functions? 

The time complexity of a recursive function can be written as a mathematical recurrence relation. To calculate time complexity, we must know how to solve recurrences. We will soon be discussing recurrence-solving techniques as a separate post. 

**Algorithms Cheat Sheet:**

Algorithm	Best Case	Average Case	Worst Case
Selection Sort	O(n^2)		O(n^2)		O(n^2)
Bubble Sort	O(n)		O(n^2)		O(n^2)
Insertion Sort	O(n)		O(n^2)		O(n^2)
Tree Sort	O(nlogn)	O(nlogn)	O(n^2)
Radix Sort	O(dn)		O(dn)		O(dn)
Merge Sort	O(nlogn)	O(nlogn)	O(nlogn)
Heap Sort	O(nlogn)	O(nlogn)	O(nlogn)
Quick Sort	O(nlogn)	O(nlogn)	O(n^2)
Bucket Sort	O(n+k)		O(n+k)		O(n^2)
Counting Sort	O(n+k)		O(n+k)		O(n+k)

### Sample Practice Problems on Complexity Analysis of Algorithms

Last Updated : 30 Apr, 2024

Prerequisite: Asymptotic Analysis, Worst, Average and Best Cases, Asymptotic Notations, Analysis of loops.

**Problem 1**: Find the complexity of the below recurrence:  
              `{ 3T(n-1), if  n>0, T(n) =   { 1, otherwise`

Solution:  

Let us solve using substitution.

```
T(n) = 3T(n-1)
       = 3(3T(n-2)) 
       = 32T(n-2)
       = 33T(n-3)
       … 
       …
       = 3nT(n-n)
       = 3nT(0) 
       = 3n
```

##### This clearly shows that the complexity of this function is O(3n).

**Problem 2**: Find the complexity of the recurrence:  

```
     { 2T(n-1) – 1, if n>0,
T(n) =   { 1, otherwise
```

Solution: 

Let us try solving this function with substitution.

```
T(n) = 2T(n-1) – 1
       = 2(2T(n-2)-1)-1 
       = 22(T(n-2)) – 2 – 1
       = 22(2T(n-3)-1) – 2 – 1 
       = 23T(n-3) – 22 – 21 – 20
          …..
       …..
       = 2nT(n-n) – 2n-1 – 2n-2 – 2n-3
          ….. 22 – 21 – 20

       = 2n – 2n-1 – 2n-2 – 2n-3
          ….. 22 – 21 – 20
          = 2n – (2n-1) 

[Note: 2n-1 + 2n-2 + …… +  20 = 2n – 1]

T(n) = 1
```

#####Time Complexity is O(1). 

Note that while the recurrence relation looks exponential
he solution to the recurrence relation here gives a different result.

**Problem 3**: Find the complexity of the below program: 

```javascript
function funct(n)
{
    if (n==1)
       return;
    for (let i=1; i<=n; i++)
    {
        for (let j=1; j<=n; j++)
        {
            console.log("*");
            break;
        }
          console.log();
    }
}
// The code is contributed by Nidhi goel.
```


Solution: Consider the comments in the following function. 

```javascript
function printStars(n) {
  if (n === 1) {
    return; // If n is 1, exit the function
  }

  for (let i = 1; i <= n; i++) {
    // Outer loop to iterate from 1 to n
    // Inner loop executes only once due to the break statement
    for (let j = 1; j <= n; j++) {
      console.log("*"); // Print a star
      break; // Break the inner loop after printing one star
    }
  }
}

// Example usage:
printStars(5); // Call the function with n = 5
```


##### Time Complexity: O(n), Even though the inner loop is bounded by n, but due to the break statement, it is executing only once.

**Problem 4**: Find the complexity of the below program: 

```javascript
function function1(n)
{
    var count = 0;
    for (var i = n / 2; i <= n; i++)
        for (var j = 1; j <= n; j = 2 * j)
            for (var k = 1; k <= n; k = k * 2)
                count++;
}


// Solution: Consider the comments in the following function. 

function functionMain(n) {
    let count = 0;
    for (let i = Math.floor(n / 2); i <= n; i++) {
        // Executes O(Log n) times
        for (let j = 1; j <= n; j *= 2) {
            // Executes O(Log n) times
            for (let k = 1; k <= n; k *= 2) {
                count++;
            }
        }
    }
    console.log("Count: " + count);
}
functionMain(10); // Example usage
```


##### Time Complexity: O(n log2n).

**Problem 5**: Find the complexity of the below program: 

```javascript
function myFunction(n) {
    let count = 0;

    // Outer loop runs from n/2 to n
    for (let i = n / 2; i <= n; i++) {

        // Middle loop runs from 1 to n - n/2
        for (let j = 1; j + n / 2 <= n; j++) {
            
            // Inner loop runs from 1 to n, doubling k in each iteration
            for (let k = 1; k <= n; k = k * 2) {
                count++;
            }
        }
    }

    return count;
}
```


Solution: Consider the comments in the following function. 

```javascript

function function(n)
{
    let count = 0;

    // outer loop executes n/2 times
    for (let i= Math.floor(n/2); i<=n; i++)

        // middle loop executes  n/2 times
        for (let j=1; j+n/2<=n; j = j++)

            // inner loop executes logn times
            for (let k=1; k<=n; k = k * 2)
                count++;
}

// The code is contributed by Nidhi goel. 
```


##### Time Complexity: O(n2logn).

**Problem 6**: Find the complexity of the below program: 

```

function functionJS(n) {
    let i = 1; // Initialize i to 1
    let s = 1; // Initialize s to 1

    // Loop until the sum of consecutive integers exceeds n
    while (s <= n) {
        i++; // Increment i
        s += i; // Add i to the sum
        process.stdout.write("*"); // Print '*' without a newline
    }
}

// Example value of n
let n = 10;
functionJS(n); // Call the function
```


Solution: We can define the terms ‘s’ according to relation si = si-1 + i. The value of ‘i’ increases by one for each iteration. The value contained in ‘s’ at the ith iteration is the sum of the first ‘i’ positive integers. If k is total number of iterations taken by the program, then while loop terminates if: 1 + 2 + 3 ….+ k = [k(k+1)/2] > n So k = O(√n).

##### Time Complexity: O(√n).

**Problem 7** : Find a tight upper bound on the complexity of the below program: 

```javascript
function myFunction(n) {
    for (let i = 0; i < n; i++) {
        for (let j = i; j < i * i; j++) {
            if (j % i === 0) { // Check if j is divisible by i
                for (let k = 0; k < j; k++) {
                    process.stdout.write("*"); // Print '*' to the console
                }
            }
        }
    }
}
```


Solution: Consider the comments in the following function. 

```javascript

// JavaScript equivalent of the Python code

function someFunction(n) {
    let count = 0;

    // executes n times
    for (let i = 0; i < n; i++) {

        // executes O(n*n) times.
        for (let j = i; j < i * i; j++) {
            if (j % i === 0) {

                // executes j times = O(n*n) times
                for (let k = 0; k < j; k++) {
                    process.stdout.write("*");
                }
            }
        }
    }
}

// Example usage
someFunction(5); // You can replace 5 with any desired value for n
```


##### Time Complexity: O(n5)

This article is contributed by Mr. Somesh Awasthi. If you like GeeksforGeeks and would like to contribute, you can also write an article using write.geeksforgeeks.org or mail your article to review-team@geeksforgeeks.org. See your article appearing on the GeeksforGeeks main page and help other Geeks.
Please write comments if you find anything incorrect, or if you want to share more information about the topic discussed above.

