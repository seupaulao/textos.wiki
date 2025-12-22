# Heurísticas Programação

## Algoritmo Guloso

Greedy Algorithm is defined as a method for solving optimization problems by taking decisions that result in the most evident and immediate benefit irrespective of the final outcome. It works for cases where minimization or maximization leads to the required solution.

What is Greedy Algorithm?
A greedy algorithm is a problem-solving technique that makes the best local choice at each step in the hope of finding the global optimum solution. It prioritizes immediate benefits over long-term consequences, making decisions based on the current situation without considering future implications. While this approach can be efficient and straightforward, it doesn’t guarantee the best overall outcome for all problems.

However, it’s important to note that not all problems are suitable for greedy algorithms. They work best when the problem exhibits the following properties:

Greedy Choice Property: The optimal solution can be constructed by making the best local choice at each step.
Optimal Substructure: The optimal solution to the problem contains the optimal solutions to its subproblems.
Characteristics of Greedy Algorithm
Here are the characteristics of a greedy algorithm:

Greedy algorithms are simple and easy to implement.
They are efficient in terms of time complexity, often providing quick solutions.
Greedy algorithms are used for optimization problems where a locally optimal choice leads to a globally optimal solution.
These algorithms do not reconsider previous choices, as they make decisions based on current information without looking ahead.
Greedy algorithms are suitable for problems for optimal substructure.
These characteristics help to define the nature and usage of greedy algorithms in problem-solving.

Examples of Greedy Algorithm
Several well-known algorithms fall under the category of greedy algorithms. Here are a few examples:

Dijkstra’s Algorithm: This algorithm finds the shortest path between two nodes in a graph. It works by repeatedly choosing the shortest edge available from the current node.

Kruskal’s Algorithm: This algorithm finds the minimum spanning tree of a graph. It works by repeatedly choosing the edge with the minimum weight that does not create a cycle.

Fractional Knapsack Problem: This problem involves selecting items with the highest value-to-weight ratio to fill a knapsack with a limited capacity. The greedy algorithm selects items in decreasing order of their value-to-weight ratio until the knapsack is full.

Scheduling and Resource Allocation: The greedy algorithm can be used to schedule jobs or allocate resources in an efficient manner.

Coin Change Problem: The greedy algorithm can be used to make change for a given amount with the minimum number of coins, by always choosing the coin with the highest value that is less than the remaining amount to be changed.

Huffman Coding: The greedy algorithm can be used to generate a prefix-free code for data compression, by constructing a binary tree in a way that the frequency of each character is taken into consideration.

Why to use Greedy Approach?

Simple and easy to understand: The Greedy Approach is straightforward and easy to implement, making it a good choice for beginners.

Fast and efficient: It usually finds a solution quickly, making it suitable for problems where time is a constraint.

Provides a good enough solution: While not always optimal, the Greedy Approach often finds a solution that is close to the best possible solution.

Can be used as a building block for other algorithms: The Greedy Approach can be used as a starting point for developing more complex algorithms.

Useful for a variety of problems: The Greedy Approach can be applied to a wide range of optimization problems, including knapsack problems, scheduling problems, and routing problems.

However, it’s important to remember that the Greedy Approach doesn’t always find the optimal solution. There are cases where it can lead to suboptimal solutions. Therefore, it is necessary to carefully consider the problem and the potential drawbacks before using the Greedy Approach.

How does the Greedy Algorithm works?
Greedy Algorithm solve optimization problems by making the best local choice at each step in the hope of finding the global optimum. It’s like taking the best option available at each moment, hoping it will lead to the best overall outcome.

Here’s how it works:

1. Start with the initial state of the problem. This is the starting point from where you begin making choices.
2. Evaluate all possible choices you can make from the current state. Consider all the options available at that specific moment.
3. Choose the option that seems best at that moment, regardless of future consequences. This is the “greedy” part – you take the best option available now, even if it might not be the best in the long run.
4. Move to the new state based on your chosen option. This becomes your new starting point for the next iteration.
5. Repeat steps 2-4 until you reach the goal state or no further progress is possible. Keep making the best local choices until you reach the end of the problem or get stuck.. 

Example:

Let’s say you have a set of coins with values {1, 2, 5, 10, 20, 50, 100} and you need to give minimum number of coin to someone change for 36.

The greedy algorithm for making change would work as follows:

Start with the largest coin value that is less than or equal to the amount to be changed. In this case, the largest coin less than 36 is 20.
Subtract the largest coin value from the amount to be changed, and add the coin to the solution. In this case, subtracting 20 from 36 gives 16, and we add a 20 coin to the solution.
Repeat steps 1 and 2 until the amount to be changed becomes 0.
So, using the greedy algorithm, the solution for making change for 36 would be one 20 coins, one 10 coin, one 5 coins and one 1 coin needed.

Note: This is just one example, and other greedy choices could have been made at each step. However, in this case, the greedy approach leads to the optimal solution.


The general structure of a greedy algorithm can be summarized in the following steps:

1. Identify the problem as an optimization problem where we need to find the best solution among a set of possible solutions.
2. Determine the set of feasible solutions for the problem.
3. Identify the optimal substructure of the problem, meaning that the optimal solution to the problem can be constructed from the optimal solutions of its subproblems.
4. Develop a greedy strategy to construct a feasible solution step by step, making the locally optimal choice at each step.
5. Prove the correctness of the algorithm by showing that the locally optimal choices at each step lead to a globally optimal solution.

All greedy algorithms follow a basic structure: 

declare an empty result = 0.
We make a greedy choice to select, If the choice is feasible add it to the final result.
return the result.

Characteristics of Greedy approach:

There is an ordered list of resources(profit, cost, value, etc.) 
Maximum of all the resources(max profit, max value, etc.) are taken. 
For example, in the fractional knapsack problem, the maximum value/weight is taken first according to available capacity. 

Characteristic components of greedy algorithm:

The feasible solution: A subset of given inputs that satisfies all specified constraints of a problem is known as a “feasible solution”.
Optimal solution: The feasible solution that achieves the desired extremum is called an “optimal solution”. In other words, the feasible solution that either minimizes or maximizes the objective function specified in a problem is known as an “optimal solution”.
Feasibility check: It investigates whether the selected input fulfils all constraints mentioned in a problem or not. If it fulfils all the constraints then it is added to a set of feasible solutions; otherwise, it is rejected.
Optimality check: It investigates whether a selected input produces either a minimum or maximum value of the objective function by fulfilling all the specified constraints. If an element in a solution set produces the desired extremum, then it is added to a sel of optimal solutions.
Optimal substructure property: The globally optimal solution to a problem includes the optimal sub solutions within it.
Greedy choice property: The globally optimal solution is assembled by selecting locally optimal choices. The greedy approach applies some locally optimal criteria to obtain a partial solution that seems to be the best at that moment and then find out the solution for the remaining sub-problem.

Greedy Algorithm Vs Dynamic Programming

Criteria	      	Greedy Algorithm						Dynamic Programming
Basic Idea		Makes the locally optimal choice at each stage			Solves subproblems and builds up to the optimal solution
Optimal Solution	Not always guaranteed to provide the globally optimal solution	Guarantees the globally optimal solution
Time Complexity	Typically faster; often linear or polynomial time			Usually slower due to solving overlapping subproblems
Space Complexity	Requires less memory; often constant or linear space		Requires more memory due to storing intermediate results
Subproblems Overlapping	Does not handle overlapping subproblems				Handles overlapping subproblems efficiently
Examples	Finding minimum spanning tree, Huffman coding				Matrix chain multiplication, shortest path problems
Applications	Used when a greedy choice at each step leads to the globally optimal solution	Applied when the problem can be broken down into overlapping subproblems

Applications of Greedy Algorithms:
Dijkstra’s shortest path algorithm: Finds the shortest path between two nodes in a graph.
Kruskal’s minimum spanning tree algorithm: Finds the minimum spanning tree for a weighted graph.
Huffman coding: Creates an optimal prefix code for a set of symbols based on their frequencies.
Fractional knapsack problem: Determines the most valuable items to carry in a knapsack with a limited weight capacity.
Activity selection problem: Chooses the maximum number of non-overlapping activities from a set of activities.
Finding an optimal solution (Activity selection, Fractional Knapsack, Job Sequencing, Huffman Coding). 
Finding close to the optimal solution for NP-Hard problems like TSP. 
Network design: Greedy algorithms can be used to design efficient networks, such as minimum spanning trees, shortest paths, and maximum flow networks. These algorithms can be applied to a wide range of network design problems, such as routing, resource allocation, and capacity planning.
Machine learning: Greedy algorithms can be used in machine learning applications, such as feature selection, clustering, and classification. In feature selection, greedy algorithms are used to select a subset of features that are most relevant to a given problem. In clustering and classification, greedy algorithms can be used to optimize the selection of clusters or classes.
Image processing: Greedy algorithms can be used to solve a wide range of image processing problems, such as image compression, denoising, and segmentation. For example, Huffman coding is a greedy algorithm that can be used to compress digital images by efficiently encoding the most frequent pixels.
Combinatorial optimization: Greedy algorithms can be used to solve combinatorial optimization problems, such as the traveling salesman problem, graph coloring, and scheduling. Although these problems are typically NP-hard, greedy algorithms can often provide close-to-optimal solutions that are practical and efficient.
Game theory: Greedy algorithms can be used in game theory applications, such as finding the optimal strategy for games like chess or poker. In these applications, greedy algorithms can be used to identify the most promising moves or actions at each turn, based on the current state of the game.
Financial optimization: Greedy algorithms can be used in financial applications, such as portfolio optimization and risk management. In portfolio optimization, greedy algorithms can be used to select a subset of assets that are most likely to provide the best return on investment, based on historical data and current market trends.


Advantages of Greedy Algorithms:
Simple and easy to understand: Greedy algorithms are often straightforward to implement and reason about.
Efficient for certain problems: They can provide optimal solutions for specific problems, like finding the shortest path in a graph with non-negative edge weights.
Fast execution time: Greedy algorithms generally have lower time complexity compared to other algorithms for certain problems.
Intuitive and easy to explain: The decision-making process in a greedy algorithm is often easy to understand and justify.
Can be used as building blocks for more complex algorithms: Greedy algorithms can be combined with other techniques to design more sophisticated algorithms for challenging problems.

Disadvantages of the Greedy Approach:
Not always optimal: Greedy algorithms prioritize local optima over global optima, leading to suboptimal solutions in some cases.
Difficult to prove optimality: Proving the optimality of a greedy algorithm can be challenging, requiring careful analysis.
Sensitive to input order: The order of input data can affect the solution generated by a greedy algorithm.
Limited applicability: Greedy algorithms are not suitable for all problems and may not be applicable to problems with complex constraints.

Frequently Asked Questions on Greedy Algorithm:
1. What is a greedy algorithm?
A greedy algorithm is an algorithm that makes the best local choice at each step in the hope of finding the global optimum solution. It is a heuristic approach, meaning it does not guarantee finding the optimal solution but often provides a good approximation.

2. When should I use a greedy algorithm?
Greedy algorithms are best suited for problems where optimal substructure exists. This means that the optimal solution to the problem can be constructed from the optimal solutions to its subproblems. Examples of problems where greedy algorithms are effective include Dijkstra’s shortest path algorithm, Kruskal’s minimum spanning tree algorithm, and Huffman coding.

3. What are the advantages and disadvantages of greedy algorithms?
Advantages of greedy algorithms:

Easy to understand and implement.
Often computationally efficient.
Can provide good approximate solutions even when the optimal solution is difficult to find.
Disadvantages of greedy algorithms:

Do not always guarantee finding the optimal solution.
May not be applicable to all problems.
4. What are some examples of greedy algorithms?
Below are some example of greedy algorithms:

Dijkstra’s shortest path algorithm
Kruskal’s minimum spanning tree algorithm
Huffman coding
Fractional knapsack problem
Activity selection problem


Ex: Minimum product subset of an array

<script>

// Javascript program to find maximum 
// product of a subset.
function minProductSubset(a, n)
{
	if (n == 1)
		return a[0];

	// Find count of negative numbers,
	// count of zeros, maximum valued
	// negative number, minimum valued
	// positive number and product of
	// non-zero numbers
	let negmax = Number.MAX_VALUE;
	let posmin = Number.NEGATIVE_INFINITY;
	let count_neg = 0, count_zero = 0;
	let product = 1;

	for(let i = 0; i < n; i++)
	{
		
		// If number is zero, count it
		// but dont multiply
		if (a[i] == 0)
		{
			count_zero++;
			continue;
		}

		// Count the negative numbers
		// and find the max negative number
		if (a[i] < 0) 
		{
			count_neg++;
			negmax = Math.max(negmax, a[i]);
		}

		// Find the minimum positive number
		if (a[i] > 0 && a[i] < posmin) 
		{
			posmin = a[i];
		}

		product *= a[i];
	}

	// If there are all zeroes
	// or zero is present but no
	// negative number is present
	if (count_zero == n || (count_neg == 0 && 
		count_zero > 0))
		return 0;

	// If there are all positive
	if (count_neg == 0)
		return posmin;

	// If there are even number except
	// zero of negative numbers
	if (count_neg % 2 == 0 && count_neg != 0)
	{

		// Otherwise result is product of
		// all non-zeros divided by maximum
		// valued negative.
		product = parseInt(product / negmax, 10);
	}
	return product;
}

// Driver code
let a = [ -1, -1, -2, 4, 3 ];
let n = 5;

document.write(minProductSubset(a, n));

</script>

Ex: Minimum sum of product of two arrays

Input : a[] = {1, 2, -3}
        b[]  = {-2, 3, -5}
           k = 5
Output : -31
Explanation:
Here n = 3 and k = 5. 
So, we modified a[2], which is -3 and 
increased it by 10 (as 5 modifications 
are allowed).
Final sum will be :
(1 * -2) + (2 * 3) + (7 * -5)
   -2    +    6    -    35
             -31
(which is the minimum sum of the array 
with given conditions)

Input : a[] = {2, 3, 4, 5, 4}
        b[] = {3, 4, 2, 3, 2}
        k = 3
Output : 25
Explanation: 
Here, total numbers are 5 and total 
modifications allowed are 3. So, modify 
a[1], which is 3 and decreased it by 6 
(as 3 modifications are allowed).
Final sum will be :
(2 * 3) + (-3 * 4) + (4 * 2) + (5 * 3) + (4 * 2)
   6    –    12    +    8    +    15   +    8
                        25
(which is the minimum sum of the array with 
given conditions)

Since we need to minimize the product sum, we find the maximum product and reduce it. By taking some examples, we observe that making 2*k changes to only one element is enough to get the minimum sum. We will further see why this works but first, let us try to understand the intuition behind doing an increase or decrease of 2*k on any element.

If you want to make the sum of all the products as minimum as possible then thinking greedily we will try to minimize the product at every step possible.

a[] = {1, 2, -3}

b[] = {-2, 3, -5}

At index = 0, the original product is (1*-2) = -2 If we want to decrease it further we would try to increase the value of a[0] in order to increase the -ve magnitude

At index = 1, the original product is (2*3) = 6 here there is only one way to decrease the product which is by decreasing a[1] in order to bring the product to -ve or lesser +ve magnitude.

At index = 2, the original product is (-3*-5) = 15, to decrease the product we need to increase a[2] to make the product -ve

Based on the needs we either increase or decrease an element by 2

Why are we applying 2*k operations on a single element only?
The question might have come to your mind why are we applying 2*k operations (either reducing or increasing) on a single element only, why not apply +2 on some ith index and -4 on some jth index and then -2 on some kth index to find out the minimum product sum. Wouldn’t there be a possibility that applying operations on different elements fetch us the optimal answer?

Let us try to understand the same with an example

a[] = {-4, -3, 2, 8, 9}

b[] = {7, -6, 4, 2, -3}

K = 3

Now if I apply 2*k operations on my 0th index of a then a[0] = a[0] – 2*k = -10 so the product = -10*7 = -70

Had it been applied in a different manner such as -2 on the 0th index, +2 on the 1th index, and -2 on the 3th index then array a would be a[] ={-6, -1, 2, 6, 9} and the products at respective indices would be -42, 6, and 12 so our overall reduction = -24 which is less than the case when 2*k operations are being applied on a single element.

Just think in the way that if applying an operation on any element decreases your product then applying the rest of the operation on the same element would further decrease your product and eventually your sum and that’s the most optimal way.

I would suggest you write down a few test cases of your own and try applying operations in different ways.

Based on this observation, we consider every element as the element on which we apply all k operations and keep track of the element that reduces the result to a minimum.  

<script>
// Javascript program to find minimum sum
// of product of two arrays with k
// operations allowed on first array.

// Function to find the minimum product
function minproduct(a, b, n, k)
{
	let diff = 0, res = 0;
	let temp = 0;
	for (let i = 0; i < n; i++)
	{

		// Find product of current elements
		// and update result.
		let pro = a[i] * b[i];
		res = res + pro;

		// If both product and b[i] are
		// negative, we must increase value
		// of a[i] to minimize result.
		if (pro < 0 && b[i] < 0)
			temp = (a[i] + 2 * k) * b[i];

		// If both product and a[i] are
		// negative, we must decrease value
		// of a[i] to minimize result.
		else if (pro < 0 && a[i] < 0)
			temp = (a[i] - 2 * k) * b[i];

		// Similar to above two cases
		// for positive product.
		else if (pro > 0 && a[i] < 0)
			temp = (a[i] + 2 * k) * b[i];
		else if (pro > 0 && a[i] > 0)
			temp = (a[i] - 2 * k) * b[i];

		// Check if current difference
		// becomes higher than the maximum
		// difference so far.
		let d = Math.abs(pro - temp);
		if (d > diff)
			diff = d; 
	}

	return res - diff;
}
	
// Driver code
		let a = [ 2, 3, 4, 5, 4 ];
	let b = [ 3, 4, 2, 3, 2 ];
	let n = 5, k = 3;
	document.write(minproduct(a, b, n, k));
	
// This code is contributed by sanjoy_62.
</script>


Ex: Sum of Areas of Rectangles possible for an array

Given an array, the task is to compute the sum of all possible maximum area rectangles which can be formed from the array elements. Also, you can reduce the elements of the array by at most 1. 

Input: a = {10, 10, 10, 10, 11, 
            10, 11, 10}
Output: 210
Explanation: 
We can form two rectangles one square (10 * 10) 
and one (11 * 10). Hence, total area = 100 + 110 = 210.

Input: a = { 3, 4, 5, 6 }
Output: 15
Explanation: 
We can reduce 4 to 3 and 6 to 5 so that we got 
rectangle of (3 * 5). Hence area = 15.

Input: a = { 3, 2, 5, 2 }
Output: 0

Naive Approach: Check for all possible four elements of the array and then whichever can form a rectangle. In these rectangles, separate all those rectangles which are of the maximum area formed by these elements. After getting the rectangles and their areas, sum them all to get our desired solution.

Efficient Approach: To get the maximum area rectangle, first sort the elements of the array in the non-increasing array. After sorting, start the procedure to select the elements of the array. Here, selection of two elements of array (as length of rectangle) is possible if elements of array are equal (a[i] == a[i+1]) or if length of smaller element a[i+1] is one less than a[i] (in this case we have our length a[i+1] because a[i] is decreased by 1). One flag variable is maintained to check that whether we get length and breadth both. After getting the length, set the flag variable, now calculate the breadth in the same way as we have done for length, and sum the area of the rectangle. After getting length and breadth both, again set the flag variable false so that we will now search for a new rectangle. This process is repeated and lastly, the final sum of the area is returned. 

<script>

// Javascript code to find sum of all
// area rectangle possible

// Function to find 
// area of rectangles
function MaxTotalRectangleArea( a, n)
{
	// sorting the array in
	// descending order
	a.sort();
	a.reverse();

	// store the final sum of
	// all the rectangles area
	// possible
	let sum = 0;
	let flag = false;

	// temporary variable to store
	// the length of rectangle
	let len;
	
	for (let i = 0; i < n; i++) 
	{
		
		// Selecting the length of 
		// rectangle so that difference 
		// between any two number is 1 
		// only. Here length is selected 
		// so flag is set
		if ((a[i] == a[i + 1] || a[i] - 
			a[i + 1] == 1) && (!flag)) 
		{
			// flag is set means
			// we have got length of
			// rectangle
			flag = true;

			// length is set to
			// a[i+1] so that if 
			// a[i] a[i+1] is less 
			// than by 1 then also
			// we have the correct 
			// choice for length
			len = a[i + 1];

			// incrementing the counter 
			// one time more as we have 
			// considered a[i+1] element 
			// also so.
			i++;
		}

		// Selecting the width of rectangle
		// so that difference between any
		// two number is 1 only. Here width
		// is selected so now flag is again 
		// unset for next rectangle
		else if ((a[i] == a[i + 1] || 
				a[i] - a[i + 1] == 1) && (flag)) 
			{
				// area is calculated for
				// rectangle
				sum = sum + a[i + 1] * len;

				// flag is set false
				// for another rectangle
				// which we can get from
				// elements in array
				flag = false;

				// incrementing the counter 
				// one time more as we have 
				// considered a[i+1] element 
				// also so.
				i++;
			}
	}

	return sum;
}


// Driver Code

let a = [ 10, 10, 10, 10,
		11, 10, 11, 10,
		9, 9, 8, 8 ];
let n = a.length;
	
document.write(MaxTotalRectangleArea(a, n));

</script>

Output
282
Time Complexity: O(nlog(n)) 
Auxiliary Space: O(1)

## Programação Dinâmica

Dynamic Programming (DP) is defined as a technique that solves some particular type of problems in Polynomial Time. Dynamic Programming solutions are faster than the exponential brute method and can be easily proved their correctness.

Dynamic Programming is mainly an optimization over plain recursion. Wherever we see a recursive solution that has repeated calls for the same inputs, we can optimize it using Dynamic Programming. The idea is to simply store the results of subproblems so that we do not have to re-compute them when needed later. This simple optimization reduces time complexities from exponential to polynomial.

Characteristics of Dynamic Programming Algorithm:

In general, dynamic programming (DP) is one of the most powerful techniques for solving a certain class of problems. 
There is an elegant way to formulate the approach and a very simple thinking process, and the coding part is very easy. 
Essentially, it is a simple idea, after solving a problem with a given input, save the result as a reference for future use, so you won’t have to re-solve it.. briefly ‘Remember your Past’ :). 
It is a big hint for DP if the given problem can be broken up into smaller sub-problems, and these smaller subproblems can be divided into still smaller ones, and in this process, you see some overlapping subproblems. 
Additionally, the optimal solutions to the subproblems contribute to the optimal solution of the given problem (referred to as the Optimal Substructure Property).
 The solutions to the subproblems are stored in a table or array (memoization) or in a bottom-up manner (tabulation) to avoid redundant computation.
The solution to the problem can be constructed from the solutions to the subproblems.
Dynamic programming can be implemented using a recursive algorithm, where the solutions to subproblems are found recursively, or using an iterative algorithm, where the solutions are found by working through the subproblems in a specific order.

Dynamic programming works on following principles: 

Characterize structure of optimal solution, i.e. build a mathematical model of the solution.
Recursively define the value of the optimal solution. 
Using bottom-up approach, compute the value of the optimal solution for each possible subproblems.
 Construct optimal solution for the original problem using information computed in the previous step.


Applications

Dynamic programming is used to solve optimization problems. It is used to solve many real-life problems such as,

(i) Make a change problem

 (ii) Knapsack problem

(iii) Optimal binary search tree

What is the difference between a Dynamic programming algorithm and recursion?
In dynamic programming, problems are solved by breaking them down into smaller ones to solve the larger ones, while recursion is when a function is called and executed by itself. While dynamic programming can function without making use of recursion techniques, since the purpose of dynamic programming is to optimize and accelerate the process, programmers usually make use of recursion techniques to accelerate and turn the process efficiently.
When a function can execute a specific task by calling itself, receive the name of the recursive function. In order to perform and accomplish the work, this function calls itself when it has to be executed.
Using dynamic programming, you can break a problem into smaller parts, called subproblems, to solve it. Dynamic programming involves solving the problem for the first time, then using memoization to store the solutions.
Therefore, the main difference between the two techniques is their intended use; recursion is used to automate a function, whereas dynamic programming is an optimization technique used to solve problems.
Recursive functions recognize when they are needed, execute themselves, then stop working. When the function identifies the moment it is needed, it calls itself and is executed; this is called a recursive case. As a result, the function must stop once the task is completed, known as the base case.
By establishing states, dynamic programming recognizes the problem and divides it into sub-problems in order to solve the whole scene. After solving these sub-problems, or variables, the programmer must establish a mathematical relationship between them. Last but not least, these solutions and results are stored as algorithms, so they can be accessed in the future without having to solve the whole problem again.
Techniques to solve Dynamic Programming Problems:
1. Top-Down(Memoization):
Break down the given problem in order to begin solving it. If you see that the problem has already been solved, return the saved answer. If it hasn’t been solved, solve it and save it. This is usually easy to think of and very intuitive, This is referred to as Memoization.

2. Bottom-Up(Tabulation):
Analyze the problem and see in what order the subproblems are solved, and work your way up from the trivial subproblem to the given problem. This process ensures that the subproblems are solved before the main problem. This is referred to as Dynamic Programming.

Tabulation vs Memoization:
There are two different ways to store the values so that the values of a sub-problem can be reused. Here, will discuss two patterns of solving dynamic programming (DP) problems: 

Tabulation: Bottom Up
Memoization: Top Down
Before getting to the definitions of the above two terms consider the following statements:

Version 1: I will study the theory of DP from GeeksforGeeks, then I will practice some problems on classic DP and hence I will master DP.
Version 2: To Master DP, I would have to practice Dynamic problems and practice problems – Firstly, I would have to study some theories of DP from GeeksforGeeks
Both versions say the same thing, the difference simply lies in the way of conveying the message and that’s exactly what Bottom-Up and Top-Down DP do. Version 1 can be related to Bottom-Up DP and Version-2 can be related to Top-Down DP.

	   	Tabulation   	   							Memoization   
State			State transition relation is difficult to think	State 		Transition relation is easy to think
Code			Code gets complicated when a lot of 
conditions are required									Code is easy and less complicated
Speed			Fast, as we directly access previous states from the table	Slow due to a lot of recursive calls and return statements
Subproblem solving	If all subproblems must be solved at least once, a bottom-up dynamic programming algorithm usually outperforms a top-down memoized algorithm by a constant factor	
											If some subproblems in the subproblem space need not be solved at all, the memoized solution has the advantage of solving only those subproblems that are definitely required 
Table entries		In the Tabulated version, starting from the first entry, all entries are filled one by one	
											Unlike the Tabulated version, all entries of the lookup table are not necessarily filled in Memoized version. The table is filled on demand.
Approach		Generally, tabulation(dynamic programming) is an iterative approach	
											On the other hand, memoization is a recursive approach.
How to solve a Dynamic Programming Problem?
To dynamically solve a problem, we need to check two necessary conditions: 

Overlapping Subproblems: When the solutions to the same subproblems are needed repetitively for solving the actual problem. The problem is said to have overlapping subproblems property.

Optimal Substructure Property: If the optimal solution of the given problem can be obtained by using optimal solutions of its subproblems then the problem is said to have Optimal Substructure Property.

Steps to solve a Dynamic programming problem:

1. Identify if it is a Dynamic programming problem.
2. Decide a state expression with the Least parameters.
3. Formulate state and transition relationships.
4. Do tabulation (or memorization).

1) How to classify a problem as a Dynamic Programming algorithm Problem?
Typically, all the problems that require maximizing or minimizing certain quantities or counting problems that say to count the arrangements under certain conditions or certain probability problems can be solved by using Dynamic Programming.
All dynamic programming problems satisfy the overlapping subproblems property and most of the classic Dynamic programming problems also satisfy the optimal substructure property. Once we observe these properties in a given problem be sure that it can be solved using Dynamic Programming.
2) Deciding the state:
Problems with dynamic programming are mostly concerned with the state and its transition. The most fundamental phase must be carried out with extreme care because the state transition depends on the state definition you select.

State:

A state is a collection of characteristics that can be used to specifically describe a given position or standing in a given challenge. To minimise state space, this set of parameters has to be as compact as feasible.

3) Formulating a relation among the states:
The hardest part of a Dynamic Programming challenge is this step, which calls for a lot of intuition, observation, and training.

Example:

Given 3 numbers {1, 3, 5}, the task is to tell the total number of ways we can form a number N using the sum of the given three numbers. (allowing repetitions and different arrangements).

The total number of ways to form 6 is: 8
1+1+1+1+1+1
1+1+1+3
1+1+3+1
1+3+1+1
3+1+1+1
3+3
1+5
5+1

Following are the steps to solve the problem:

We choose a state for the given problem.
N will be used as the determining factor for the state because it can be used to identify any subproblem.
The DP state will resemble state(N), where the state(N) is the total number of arrangements required to create N using the elements 1, 3, and 5. Identify the relationship of the transition between any two states.
We must now calculate the state (N).
3.1) How to Compute the state?
As we can only use 1, 3, or 5 to form a given number N. Let us assume that we know the result for N = 1, 2, 3, 4, 5, 6 

Let us say we know the result for:
state (n = 1), state (n = 2), state (n = 3) ……… state (n = 6) 
Now, we wish to know the result of the state (n = 7). See, we can only add 1, 3, and 5. Now we can get a sum total of 7 in the following 3 ways:

1) Adding 1 to all possible combinations of state (n = 6) 
Eg: [ (1+1+1+1+1+1) + 1] 
[ (1+1+1+3) + 1] 
[ (1+1+3+1) + 1] 
[ (1+3+1+1) + 1] 
[ (3+1+1+1) + 1] 
[ (3+3) + 1] 
[ (1+5) + 1] 
[ (5+1) + 1]

2) Adding 3 to all possible combinations of state (n = 4);
[(1+1+1+1) + 3] 
[(1+3) + 3] 
[(3+1) + 3]

3) Adding 5 to all possible combinations of state(n = 2) 
[ (1+1) + 5]

(Note how it sufficient to add only on the right-side – all the add-from-left-side cases are covered, either in the same state, or another, e.g. [ 1+(1+1+1+3)]  is not needed in state (n=6) because it’s covered by state (n = 4) [(1+1+1+1) + 3])

Now, think carefully and satisfy yourself that the above three cases are covering all possible ways to form a sum total of 7;
Therefore, we can say that result for 
state(7) = state (6) + state (4) + state (2) 
OR
state(7) = state (7-1) + state (7-3) + state (7-5)
In general, 
state(n) = state(n-1) + state(n-3) + state(n-5)

//JS code that returns the number of arrangements to 
// form 'n' 
function solve(n) 
{ 

// base case 
if (n < 0) 
	return 0; 
if (n == 0) 
	return 1; 
return solve(n-1) + solve(n-3) + solve(n-5); 
} 

// This code is contributed by ishankhandelwals.


Time Complexity: O(3n), As at every stage we need to take three decisions and the height of the tree will be of the order of n.
Auxiliary Space: O(n), The extra space is used due to the recursion call stack.

The above code seems exponential as it is calculating the same state again and again. So, we just need to add memoization.

4) Adding memoization or tabulation for the state
The simplest portion of a solution based on dynamic programming is this. Simply storing the state solution will allow us to access it from memory the next time that state is needed.

Adding memoization to the above code:

// Initialize to -1 
let dp = []; 
for (let i = 0; i < MAXN; i++) { 
	dp.push(0); 
} 

// This function returns the number of 
// arrangements to form 'n' 
function solve(n) { 
	// base case 
	if (n < 0) 
		return 0; 
	if (n == 0) 
		return 1; 

	// Checking if already calculated 
	if (dp[n] != -1) 
		return dp[n]; 

	// Storing the result and returning 
	return dp[n] = solve(n - 1) + solve(n - 3) 
		+ solve(n - 5); 
} 
// contributed by akashish__


Time Complexity: O(n), As we just need to make 3n function calls and there will be no repetitive calculations as we are returning previously calculated results.
Auxiliary Space: O(n), The extra space is used due to the recursion call stack.

How to solve Dynamic Programming problems through Example?

Problem: Let’s find the Fibonacci sequence up to the nth term. A Fibonacci series is the sequence of numbers in which each number is the sum of the two preceding ones. For example, 0, 1, 1, 2, 3, and so on. Here, each number is the sum of the two preceding numbers.

Naive Approach: The basic way to find the nth Fibonacci number is to use recursion.

Below is the implementation for the above approach:

// Function to find nth fibonacci number 
function fib(n) 
{ 
	if (n <= 1) { 
		return n; 
	} 
	let x = fib(n - 1); 
	let y = fib(n - 2); 

	return x + y; 
} 

// Drivers code 
let n = 5; 

// Function Call 
console.log(fib(n)); 

// This code is contributed by akashish__ 

Saída : 5

Complexity Analysis: 

Time Complexity: O(2n)

* Here, for every n, we are required to make a recursive call to fib(n – 1) and fib(n – 2). For fib(n – 1), we will again make the recursive call to fib(n – 2) and fib(n – 3). Similarly, for fib(n – 2), recursive calls are made on fib(n – 3) and fib(n – 4) until we reach the base case.
* During each recursive call, we perform constant work(k) (adding previous outputs to obtain the current output). We perform 2nK work at every level (where n = 0, 1, 2, …). Since n is the number of calls needed to reach 1, we are performing 2n-1k at the final level. Total work can be calculated as:
* If we draw the recursion tree of the Fibonacci recursion then we found the maximum height of the tree will be n and hence the space complexity of the Fibonacci recursion will be O(n).

Efficient approach: As it is a very terrible complexity(Exponential), thus we need to optimize it with an efficient method. (Memoization)

Let’s look at the example below for finding the 5th Fibonacci number.

Observations:

The entire program repeats recursive calls. As in the above figure, for calculating fib(4), we need the value of fib(3) (first recursive call over fib(3)), and for calculating fib(5), we again need the value of fib(3)(second similar recursive call over fib(3)). 
Both of these recursive calls are shown above in the outlining circle. 
Similarly, there are many others for which we are repeating the recursive calls. 
Recursion generally involves repeated recursive calls, which increases the program’s time complexity. 
By storing the output of previously encountered values (preferably in arrays, as these can be traversed and extracted most efficiently), we can overcome this problem. The next time we make a recursive call over these values, we will use their already stored outputs instead of calculating them all over again. 
In this way, we can improve the performance of our code. Memoization is the process of storing each recursive call’s output for later use, preventing the code from calculating it again. 

Way to memoize: To achieve this in our example we will simply take an answer array initialized to -1. As we make a recursive call, we will first check if the value stored in the answer array corresponding to that position is -1. The value -1 indicates that we haven’t calculated it yet and have to recursively compute it. The output must be stored in the answer array so that, next time, if the same value is encountered, it can be directly used from the answer array.   


Now in this process of memoization, considering the above Fibonacci numbers example, it can be observed that the total number of unique calls will be at most (n + 1) only.

Below is the implementation for the above approach:

<script> 

// Javascript code for the above approach: 

// Helper Function 
function fibo_helper(n, ans) { 
	// Base case 
	if (n <= 1) { 
		return n; 
	} 

	// To check if output already exists 
	if (ans[n] != -1) { 
		return ans[n]; 
	} 

	// Calculate output 
	let x = fibo_helper(n - 1, ans); 
	let y = fibo_helper(n - 2, ans); 

	// Saving the output for future use 
	ans[n] = x + y; 

	// Returning the final output 
	return ans[n]; 
} 

function fibo(n) { 
	let ans = []; 

	// Initializing with -1 
	for (let i = 0; i <= n; i++) { 
		ans.push(-1); 
	} 
	return fibo_helper(n, ans); 
} 

// Drivers code 
let n = 5; 

// Function Call 
console.log(fibo(n)); 

// contributed by akashish__ 

</script>

Output
5

Complexity analysis:

Time complexity: O(n)
Auxiliary Space: O(n)
Optimized approach: Following a bottom-up approach to reach the desired index. This approach of converting recursion into iteration is known as Dynamic programming(DP).

Observations:

Finally, what we do is recursively call each response index field and calculate its value using previously saved outputs. 
Recursive calls terminate via the base case, which means we are already aware of the answers which should be stored in the base case indexes. 
In the case of Fibonacci numbers, these indices are 0 and 1 as f(ib0) = 0 and f(ib1) = 1. So we can directly assign these two values ​​into our answer array and then use them to calculate f(ib2), which is f(ib1) + f(ib0), and so on for each subsequent index. 
This can easily be done iteratively by running a loop from i = (2 to n). Finally, we get our answer at the 5th index of the array because we already know that the ith index contains the answer to the ith value.
Simply, we first try to find out the dependence of the current value on previous values ​​and then use them to calculate our new value. Now, we are looking for those values which do not depend on other values, which means they are independent(base case values, since these, are the smallest problems
which we are already aware of).

Below is the implementation for the above approach:

<script> 
// Javascript code for the above approach: 
// Function for calculating the nth 
// Fibonacci number 
function fibo(n) 
{ 
	let ans = new Array(n + 1).fill(0); 

	// Storing the independent values in the 
	// answer array 
	ans[0] = 0; 
	ans[1] = 1; 

	// Using the bottom-up approach 
	for (let i = 2; i <= n; i++) { 
		ans[i] = ans[i - 1] + ans[i - 2]; 
	} 

	// Returning the final index 
	return ans[n]; 
} 

// Drivers code 
let n = 5; 

// Function Call 
console.log(fibo(n)); 

// contributed by akashish__ 
</script>

Output
5

Complexity analysis: 

Time complexity: O(n)
Auxiliary Space: O(n)
Optimization of above method

in above code we can see that the current state of any fibonacci number depend only on prev two number
so using this observation we can conclude that we did not need to store the whole table of size n but instead of that we can only store the prev two values
so this way we can optimize the space complexity in the above code O(n) to O(1)

// Function for calculating the nth Fibonacci number 
function fibo(n) { 
let prevPrev = 0, prev = 1, curr = 1; 
// Using the bottom-up approach 
for (let i = 2; i <= n; i++) { 
curr = prev + prevPrev; 
prevPrev = prev; 
prev = curr; 
} 
// Returning the final answer 
return curr; 
} 

// Drivers code 
let n = 5; 
// Function Call 
console.log(fibo(n));


Output
5


FAQs about Dynamic Programming Algorithm:
1) Is dynamic programming just recursion?
Dynamic programming and recursion are things completely different. While dynamic programming can use recursion techniques, recursion itself doesn’t have anything similar to dynamic programming. . Dynamic programming involves breaking down a problem into smaller subproblems, storing the solutions to these subproblems to avoid redundant computation, and using these solutions to construct the overall solution. Recursion, on the other hand, is a technique for solving problems by breaking them down into smaller subproblems and solving them recursively.

2) How does dynamic programming works?
Dynamic Programming (DP) is a technique that solves some particular type of problems in Polynomial Time. Dynamic Programming solutions are faster than the exponential brute method and can be easily proved their correctness. Dynamic programming works by breaking down a problem into smaller subproblems, solving each subproblem independently, and using the solutions to these subproblems to construct the overall solution. The solutions to the subproblems are stored in a table or array (memoization) or in a bottom-up manner (tabulation) to avoid redundant computation.

3) How greedy algorithms are similar to Dynamic programming?
Greedy Algorithms are similar to dynamic programming in the sense that they are both tools for optimization. Both dynamic programming and greedy algorithms are used for optimization problems. However, while dynamic programming breaks down a problem into smaller subproblems and solves them independently, greedy algorithms make a locally optimal choice at each step with the hope of finding a globally optimal solution.

4) What are the basics of Dynamic programming?
You can solve subproblems faster by using dynamic programming, which is nothing more than recursion and memoization, thereby reducing the complexity of your code and making it faster. Following are the basic points:

Breaking down a problem into smaller subproblems.
Solving each subproblem independently.
Storing the solutions to subproblems to avoid redundant computation.
Using the solutions to the subproblems to construct the overall solution.
Using the principle of optimality to ensure that the solution is optimal.
5) What are the advantages of Dynamic programming?
Dynamic programming has the advantage of being able to find both a local and a global optimal solution. Additionally, practical experience can be exploited to benefit from dynamic programming’s better efficiency. However, there isn’t a single, accepted paradigm for dynamic programming, and other conditions could show up as the problem is being solved. Dynamic programming algorithms are guaranteed to find the optimal solution among a set of possible solutions, provided that the problem satisfies the principle of optimality. The solutions to subproblems can be stored in a table, which can be reused for similar problems. Dynamic programming can be applied to a wide range of problems, including optimization, sequence alignment, and resource allocation.

Conclusion:
In conclusion, dynamic programming is a powerful problem-solving technique that is used for optimization problems. Dynamic programming is a superior form of recursion that overcomes its limitations. It involves breaking down a problem into smaller subproblems, solving each subproblem independently, and using the solutions to these subproblems to construct the overall solution. The key characteristics of a dynamic programming algorithm include overlapping subproblems, optimal substructure, memoization or tabulation, and the use of either iterative or recursive methods.

Dynamic programming has several advantages over other problem-solving techniques, including efficiency, simplicity, flexibility, optimality, clarity, and code reusability. It is not just recursion, although it can be implemented using a recursive algorithm. Dynamic programming is different from greedy algorithms in that it breaks down the problem into smaller subproblems, solves each subproblem independently, and uses the solutions to the subproblems to construct the overall solution.

The basics of dynamic programming include breaking down a problem into smaller subproblems, solving each subproblem independently, storing the solutions to subproblems to avoid redundant computation, using the solutions to the subproblems to construct the overall solution and using the principle of optimality to ensure that the solution is optimal.  However, DP can occasionally be challenging to comprehend, making it a well-liked option for coding interviews. Understanding how DP functions work can be useful to everyone, whether they are a professional or a student getting ready for the placements. 

Overall, dynamic programming is a valuable tool for solving complex optimization problems and can lead to more efficient and effective solutions.

### Tabulation vs Memoization

Tabulation and memoization are two techniques used in dynamic programming to optimize the execution of a function that has repeated and expensive computations. Although both techniques have similar goals, there are some differences between them.

Memoization is a top-down approach where we cache the results of function calls and return the cached result if the function is called again with the same inputs. It is used when we can divide the problem into subproblems and the subproblems have overlapping subproblems. Memoization is typically implemented using recursion and is well-suited for problems that have a relatively small set of inputs.

Tabulation is a bottom-up approach where we store the results of the subproblems in a table and use these results to solve larger subproblems until we solve the entire problem. It is used when we can define the problem as a sequence of subproblems and the subproblems do not overlap. Tabulation is typically implemented using iteration and is well-suited for problems that have a large set of inputs.

Memoization:


Top-down approach
Caches the results of function calls
Recursive implementation
Well-suited for problems with a relatively small set of inputs
Used when the subproblems have overlapping subproblems

Tabulation:
Bottom-up approach
Stores the results of subproblems in a table
Iterative implementation

Well-suited for problems with a large set of inputs
Used when the subproblems do not overlap
Here’s an example of using memoization and tabulation to solve the same problem – calculating the nth number in the Fibonacci sequence:

Memoization implementation:

// Define a JavaScript object (equivalent to an unordered_map in C++) to store cached Fibonacci values
const cache = new Map();

// Function to calculate the nth Fibonacci number using memoization
function fibonacci(n) {
	// If the result for 'n' is already in the cache, return it
	if (cache.has(n)) {
		return cache.get(n);
	}

	let result;
	// Base cases
	if (n === 0) {
		result = 0;
	} else if (n === 1) {
		result = 1;
	} else {
		// Recursively calculate Fibonacci(n-1) and Fibonacci(n-2) and store the result
		result = fibonacci(n - 1) + fibonacci(n - 2);
	}

	// Cache the result for future use
	cache.set(n, result);
	return result;
}

// Example usage:
const n = 10; // Replace with the desired value of 'n'
const result = fibonacci(n);
console.log(`Fibonacci(${n}) = ${result}`);


Tabulation implementation:

function fibonacci(n) {
if (n === 0) {
	return 0;
} else if (n === 1) {
	return 1;
} else {
	let table = Array(n + 1).fill(0);
	table[0] = 0;
	table[1] = 1;
	for (let i = 2; i <= n; i++) {
	table[i] = table[i - 1] + table[i - 2];
	}
	return table[n];
}
}


In the memoization implementation, we use a dictionary object called cache to store the results of function calls, and we use recursion to compute the results.

In the tabulation implementation, we use an array called table to store the results of subproblems, and we use iteration to compute the results.

Both implementations achieve the same result, but the approach used is different. Memoization is a top-down approach that uses recursion, while tabulation is a bottom-up approach that uses iteration.

Prerequisite – Dynamic Programming, How to solve Dynamic Programming problems? 
There are two different ways to store the values so that the values of a sub-problem can be reused. Here, will discuss two patterns of solving dynamic programming (DP) problems: 
 

Tabulation: Bottom Up
Memoization: Top Down
Before getting to the definitions of the above two terms consider the following statements: 
 

Version 1: I will study the theory of DP from GeeksforGeeks, then I will practice some problems on classic DP and hence I will master DP.
Version 2: To Master DP, I would have to practice Dynamic problems and practice problems – Firstly, I would have to study some theories of DP from GeeksforGeeks
Both versions say the same thing, the difference simply lies in the way of conveying the message and that’s exactly what Bottom-Up and Top-Down DP do. Version 1 can be related to Bottom-Up DP and Version-2 can be related as Top-Down DP. 
 
Tabulation Method – Bottom Up Dynamic Programming 

As the name itself suggests starting from the bottom and accumulating answers to the top. Let’s discuss in terms of state transition. 
Let’s describe a state for our DP problem to be dp[x] with dp[0] as base state and dp[n] as our destination state. So,  we need to find the value of destination state i.e dp[n]. 
If we start our transition from our base state i.e dp[0] and follow our state transition relation to reach our destination state dp[n], we call it the Bottom-Up approach as it is quite clear that we started our transition from the bottom base state and reached the topmost desired state. 
Now, Why do we call it the tabulation method? 
To know this let’s first write some code to calculate the factorial of a number using a bottom-up approach. Once, again as our general procedure to solve a DP we first define a state. In this case, we define a state as dp[x], where dp[x] is to find the factorial of x. 
Now, it is quite obvious that dp[x+1] = dp[x] * (x+1) 
 

// Tabulated version to find factorial x.
int dp[MAXN];
// base case
int dp[0] = 1;
for (int i = 1; i< =n; i++)
{
    dp[i] = dp[i-1] * i;
}


The above code clearly follows the bottom-up approach as it starts its transition from the bottom-most base case dp[0] and reaches its destination state dp[n]. Here, we may notice that the DP table is being populated sequentially and we are directly accessing the calculated states from the table itself and hence, we call it the tabulation method. 
 
 Memoization Method – Top-Down Dynamic Programming 

Once, again let’s describe it in terms of state transition. If we need to find the value for some state say dp[n] and instead of starting from the base state that i.e dp[0] we ask our answer from the states that can reach the destination state dp[n] following the state transition relation, then it is the top-down fashion of DP. 
Here, we start our journey from the top most destination state and compute its answer by taking in count the values of states that can reach the destination state, till we reach the bottom-most base state. 
Once again, let’s write the code for the factorial problem in the top-down fashion 
 

// Memoized version to find factorial x.
// To speed up we store the values
// of calculated states
// initialized to -1
int dp[MAXN]
// return fact x!
int solve(int x)
{
    if (x==0)
        return 1;
    if (dp[x]!=-1)
        return dp[x];
    return (dp[x] = x * solve(x-1));
}


As we can see we are storing the most recent cache up to a limit so that if next time we got a call from the same state we simply return it from the memory. So, this is why we call it memoization as we are storing the most recent state values. 
In this case, the memory layout is linear that’s why it may seem that the memory is being filled in a sequential manner like the tabulation method, but you may consider any other top-down DP having 2D memory layout like Min Cost Path, here the memory is not filled in a sequential manner. 




## Backtracking

Backtracking is like trying different paths, and when you hit a dead end, you backtrack to the last choice and try a different route. In this article, we’ll explore the basics of backtracking, how it works, and how it can help solve all sorts of challenging problems. It’s like a method for finding the right way through a complex choices.

What is Backtracking?
Backtracking is a problem-solving algorithmic technique that involves finding a solution incrementally by trying different options and undoing them if they lead to a dead end. It is commonly used in situations where you need to explore multiple possibilities to solve a problem, like searching for a path in a maze or solving puzzles like Sudoku. When a dead end is reached, the algorithm backtracks to the previous decision point and explores a different path until a solution is found or all possibilities have been exhausted.

Backtracking can be defined as a general algorithmic technique that considers searching every possible combination in order to solve a computational problem.



Basic Terminologies
Candidate: A candidate is a potential choice or element that can be added to the current solution.
Solution: The solution is a valid and complete configuration that satisfies all problem constraints.
Partial Solution: A partial solution is an intermediate or incomplete configuration being constructed during the backtracking process.
Decision Space: The decision space is the set of all possible candidates or choices at each decision point.
Decision Point: A decision point is a specific step in the algorithm where a candidate is chosen and added to the partial solution.
Feasible Solution: A feasible solution is a partial or complete solution that adheres to all constraints.
Dead End: A dead end occurs when a partial solution cannot be extended without violating constraints.
Backtrack: Backtracking involves undoing previous decisions and returning to a prior decision point.
Search Space: The search space includes all possible combinations of candidates and choices.
Optimal Solution: In optimization problems, the optimal solution is the best possible solution.
Types of Backtracking Problems
Problems associated with backtracking can be categorized into 3 categories:

Decision Problems: Here, we search for a feasible solution.
Optimization Problems: For this type, we search for the best solution.
Enumeration Problems: We find set of all possible feasible solutions to the problems of this type.


Determining Backtracking Problems:
Generally every constraint satisfaction problem can be solved using backtracking but, Is it optimal to use backtracking every time? Turns out NO, there are a vast number of problem that can be solved using Greedy or Dynamic programming in logarithmic or polynomial time complexity which is far better than exponential complexity of Backtracking. However many problems still exists that can only be solved using Backtracking.

To understand whether a problem is Backtracking based or not, let us take a simple problem:
Problem: Imagine you have 3 closed boxes, among which 2 are empty and 1 has a gold coin. Your task is to get the gold coin.

Why dynamic programming fails to solve this question: Does opening or closing one box has any effect on the other box? Turns out NO, each and every box is independent of each other and opening/closing state of one box can not determine the transition for other boxes. Hence DP fails.

Why greedy fails to solve this question: Greedy algorithm chooses a local maxima in order to get global maxima, but in this problem each and every box has equal probability of having a gold coin i.e 1/3 hence there is no criteria to make a greedy choice.

Why Backtracking works: As discussed already, backtracking algorithm is simply brute forcing each and every choice, hence we can one by one choose every box to find the gold coin, If a box is found empty we can close it back which acts as a Backtracking step.

Technically, for backtracking problems:

The algorithm builds a solution by exploring all possible paths created by the choices in the problem, this solution begins with an empty set S={}
Each choice creates a new sub-tree ‘s’ which we add into are set.
Now there exist two cases:
S+s is valid set
S+s is not valid set
In case the set is valid then we further make choices and repeat the process until a solution is found, otherwise we backtrack our decision of including ‘s’ and explore other paths until a solution is found or all the possible paths are exhausted.

Pseudocode for Backtracking
The best way to implement backtracking is through recursion, and all backtracking code can be summarised as per the given Pseudocode:

void FIND_SOLUTIONS( parameters):

if (valid solution):

store the solution

Return

for (all choice):

if (valid choice):

APPLY (choice)

FIND_SOLUTIONS (parameters)

BACKTRACK (remove choice)

Return

Complexity Analysis of Backtracking
Since backtracking algorithm is purely brute force therefore in terms of time complexity, it performs very poorly. Generally backtracking can be seen having below mentioned time complexities:

Exponential (O(K^N))
Factorial (O(N!))
These complexities are due to the fact that at each state we have multiple choices due to which the number of paths increases and sub-trees expand rapidly.

How Backtracking is different from Recursion?
Recursion and Backtracking are related concepts in computer science and programming, but they are not the same thing. Let’s explore the key differences between them:

Recursion                                                                   Backtracking

Recursion does not always need backtracking                                 Backtracking always uses recursion to solve problems

Solving problems by breaking them into smaller, similar subproblems and solving them recursively.
                                                                            Solving problems with multiple choices and exploring options systematically, backtracking when needed.

Controlled by function calls and call stack.                                Managed explicitly with loops and state.

Applications of Recursion: Tree and Graph Traversal, Towers of Hanoi, Divide and Conquer Algorithms, Merge Sort, Quick Sort, and Binary Search.
                                                                            Application of Backtracking: N Queen problem, Rat in a Maze problem, Knight’s Tour Problem, Sudoku solver, and Graph coloring problems.


Applications of Backtracking
Creating smart bots to play Board Games such as Chess.
Solving mazes and puzzles such as N-Queen problem.
Network Routing and Congestion Control.
Decryption
Text Justification


## Dividir e Conquistar

Divide and Conquer Algorithm is a problem-solving technique used to solve problems by dividing the main problem into subproblems, solving them individually and then merging them to find solution to the original problem. In this article, we are going to discuss how Divide and Conquer Algorithm is helpful and how we can use it to solve problems.

Divide and Conquer Algorithm involves breaking a larger problem into smaller subproblems, solving them independently, and then combining their solutions to solve the original problem. The basic idea is to recursively divide the problem into smaller subproblems until they become simple enough to be solved directly. Once the solutions to the subproblems are obtained, they are then combined to produce the overall solution.

Working of Divide and Conquer Algorithm:
Divide and Conquer Algorithm can be divided into three steps: Divide, Conquer and Merge .

1. Divide:
Break down the original problem into smaller subproblems.
Each subproblem should represent a part of the overall problem.
The goal is to divide the problem until no further division is possible.

2. Conquer:
Solve each of the smaller subproblems individually.
If a subproblem is small enough (often referred to as the “base case”), we solve it directly without further recursion.
The goal is to find solutions for these subproblems independently.

3. Merge:
Combine the sub-problems to get the final solution of the whole problem.
Once the smaller subproblems are solved, we recursively combine their solutions to get the solution of larger problem.
The goal is to formulate a solution for the original problem by merging the results from the subproblems.

Characteristics of Divide and Conquer Algorithm:
Divide and Conquer Algorithm involves breaking down a problem into smaller, more manageable parts, solving each part individually, and then combining the solutions to solve the original problem. The characteristics of Divide and Conquer Algorithm are:

Dividing the Problem: The first step is to break the problem into smaller, more manageable subproblems. This division can be done recursively until the subproblems become simple enough to solve directly.
Independence of Subproblems: Each subproblem should be independent of the others, meaning that solving one subproblem does not depend on the solution of another. This allows for parallel processing or concurrent execution of subproblems, which can lead to efficiency gains.
Conquering Each Subproblem: Once divided, the subproblems are solved individually. This may involve applying the same divide and conquer approach recursively until the subproblems become simple enough to solve directly, or it may involve applying a different algorithm or technique.
Combining Solutions: After solving the subproblems, their solutions are combined to obtain the solution to the original problem. This combination step should be relatively efficient and straightforward, as the solutions to the subproblems should be designed to fit together seamlessly.

Examples of Divide and Conquer Algorithm:

1. Finding the maximum element in the array:
We can use Divide and Conquer Algorithm to find the maximum element in the array by dividing the array into two equal sized subarrays, finding the maximum of those two individual halves by again dividing them into two smaller halves. This is done till we reach subarrays of size 1. After reaching the elements, we return the maximum element and combine the subarrays by returning the maximum in each subarray.

// Function to find the maximum number
// in a given array.
function findMax(a, lo, hi) {
    // If lo becomes greater than hi, then return minimum
    // integer possible
    if (lo > hi)
        return Number.MIN_VALUE;
    // If the subarray has only one element, return the
    // element
    if (lo === hi)
        return a[lo];
    const mid = Math.floor((lo + hi) / 2);
    // Get the maximum element from the left half
    const leftMax = findMax(a, lo, mid);
    // Get the maximum element from the right half
    const rightMax = findMax(a, mid + 1, hi);
    // Return the maximum element from the left and right
    // half
    return Math.max(leftMax, rightMax);
}


2. Finding the minimum element in the array:
Similarly, we can use Divide and Conquer Algorithm to find the minimum element in the array by dividing the array into two equal sized subarrays, finding the minimum of those two individual halves by again dividing them into two smaller halves. This is done till we reach subarrays of size 1. After reaching the elements, we return the minimum element and combine the subarrays by returning the minimum in each subarray.

3. Merge Sort:
We can use Divide and Conquer Algorithm to sort the array in ascending or descending order by dividing the array into smaller subarrays, sorting the smaller subarrays and then merging the sorted arrays to sort the original array.

Complexity Analysis of Divide and Conquer Algorithm:
T(n) = aT(n/b) + f(n), where n = size of input a = number of subproblems in the recursion n/b = size of each subproblem. All subproblems are assumed to have the same size. f(n) = cost of the work done outside the recursive call, which includes the cost of dividing the problem and cost of merging the solutions

Applications of Divide and Conquer Algorithm:
The following are some standard algorithms that follow Divide and Conquer algorithm:

Quicksort is a sorting algorithm that picks a pivot element and rearranges the array elements so that all elements smaller than the picked pivot element move to the left side of the pivot, and all greater elements move to the right side. Finally, the algorithm recursively sorts the subarrays on the left and right of the pivot element.
Merge Sort is also a sorting algorithm. The algorithm divides the array into two halves, recursively sorts them, and finally merges the two sorted halves.
Closest Pair of Points The problem is to find the closest pair of points in a set of points in the x-y plane. The problem can be solved in O(n^2) time by calculating the distances of every pair of points and comparing the distances to find the minimum. The Divide and Conquer algorithm solves the problem in O(N log N) time.
Strassen’s Algorithm is an efficient algorithm to multiply two matrices. A simple method to multiply two matrices needs 3 nested loops and is O(n^3). Strassen’s algorithm multiplies two matrices in O(n^2.8974) time.
Cooley–Tukey Fast Fourier Transform (FFT) algorithm is the most common algorithm for FFT. It is a divide and conquer algorithm which works in O(N log N) time.
Karatsuba algorithm for fast multiplication does the multiplication of two binary strings in O(n1.59) where n is the length of binary string.

Advantages of Divide and Conquer Algorithm:

* Solving difficult problems: Divide and conquer technique is a tool for solving difficult problems conceptually. e.g. Tower of Hanoi puzzle. It requires a way of breaking the problem into sub-problems, and solving all of them as an individual cases and then combining sub- problems to the original problem.
* Algorithm efficiency: The divide-and-conquer algorithm often helps in the discovery of efficient algorithms. It is the key to algorithms like Quick Sort and Merge Sort, and fast Fourier transforms.
* Parallelism: Normally Divide and Conquer algorithms are used in multi-processor machines having shared-memory systems where the communication of data between processors does not need to be planned in advance, because distinct sub-problems can be executed on different processors.
* Memory access: These algorithms naturally make an efficient use of memory caches. Since the subproblems are small enough to be solved in cache without using the main memory that is slower one. Any algorithm that uses cache efficiently is called cache oblivious.

Disadvantages of Divide and Conquer Algorithm:
* Overhead: The process of dividing the problem into subproblems and then combining the solutions can require additional time and resources. This overhead can be significant for problems that are already relatively small or that have a simple solution.
* Complexity: Dividing a problem into smaller subproblems can increase the complexity of the overall solution. This is particularly true when the subproblems are interdependent and must be solved in a specific order.
* Difficulty of implementation: Some problems are difficult to divide into smaller subproblems or require a complex algorithm to do so. In these cases, it can be challenging to implement a divide and conquer solution.
* Memory limitations: When working with large data sets, the memory requirements for storing the intermediate results of the subproblems can become a limiting factor.



## Branch and Bound - Filial e Limite

Branch and bound algorithms are used to find the optimal solution for combinatory, discrete, and general mathematical optimization problems.

A branch and bound algorithm provide an optimal solution to an NP-Hard problem by exploring the entire search space. Through the exploration of the entire search space, a branch and bound algorithm identify possible candidates for solutions step-by-step.

There are many optimization problems in computer science, many of which have a finite number of the feasible shortest path in a graph or minimum spanning tree that can be solved in polynomial time. Typically, these problems require a worst-case scenario of all possible permutations. The branch and bound algorithm create branches and bounds for the best solution.

Different search techniques in branch and bound:
The Branch  algorithms incorporate different search techniques to traverse a state space tree. Different search techniques used in B&B are listed below:

LC search
BFS
DFS
1. LC search (Least Cost Search):

It uses a heuristic cost function to compute the bound values at each node. Nodes are added to the list of live nodes as soon as they get generated.
The node with the least value of a cost function selected as a next E-node.

2.BFS(Breadth First Search):
It is also known as a FIFO search.
It maintains the list of live nodes in first-in-first-out order i.e, in a queue, The live nodes are searched in the FIFO order to make them next E-nodes.

3. DFS (Depth First Search):
It is also known as a LIFO search.
It maintains the list of live nodes in last-in-first-out order i.e. in a stack.

The live nodes are searched in the LIFO order to make them next E-nodes.

When to apply Branch and Bound Algorithm?
Branch and bound is an effective solution to some problems, which we have already discussed. We’ll discuss all such cases where branching and binding are appropriate in this section.

It is appropriate to use a branch and bound approach if the given problem is discrete optimization. Discrete optimization refers to problems in which the variables belong to the discrete set. Examples of such problems include 0-1 Integer Programming and Network Flow problems.
When it comes to combinatory optimization problems, branch and bound work well. An optimization problem is optimized by combinatory optimization by finding its maximum or minimum based on its objective function. The combinatory optimization problems include Boolean Satisfiability and Integer Linear Programming.
Basic Concepts of Branch and Bound:
▸ Generation of a state space tree:

As in the case of backtracking, B&B generates a state space tree to efficiently search the solution space of a given problem instance.

In B&B, all children of an E-node in a state space tree are produced before any live node gets converted in an E-node. Thus, the E-node remains an E-node until i becomes a dead node.

Evaluation of a candidate solution:
Unlike backtracking, B&B needs additional factors evaluate a candidate solution:

A way to assign a bound on the best values of the given criterion functions to each node in a state space tree: It is produced by the addition of further components to the partial solution given by that node.
The best values of a given criterion function obtained so far: It describes the upper bound for the maximization problem and the lower bound for the minimization problem.
A feasible solution is defined by the problem states that satisfy all the given constraints.
An optimal solution is a feasible solution, which produces the best value of a given objective function.
Bounding function :
It optimizes the search for a solution vector in the solution space of a given problem instance.

It is a heuristic function that evaluates the lower and upper bounds on the possible solutions at each node. The bound values are used to search the partial solutions leading to an optimal solution. If a node does not produce a solution better than the best solution obtained thus far, then it is abandoned without further exploration.

The algorithm then branches to another path to get a better solution. The desired solution to the problem is the value of the best solution produced so far.

▸ The reasons to dismiss a search path at the current node :

(i) The bound value of the node is lower than the upper bound in the case of the maximization problem and higher than the lower bound in the case of the minimization problem. (i.e. the bound value of the ade is not better than the value of the best solution obtained until that node).

(ii) The node represents infeasible solutions, de violation of the constraints of the problem.

(iii) The node represents a subset of a feasible solution containing a single point. In this case, if the latest solution is better than the best solution obtained so far the best solution is modified to the value of a feasible solution at that node.

Types of Branch and Bound Solutions:
The solution of the Branch and the bound problem can be represented in two ways:

Variable size solution: Using this solution, we can find the subset of the given set that gives the optimized solution to the given problem. For example, if we have to select a combination of elements from {A, B, C, D} that optimizes the given problem, and it is found that A and B together give the best solution, then the solution will be {A, B}.
Fixed-size solution: There are 0s and 1s in this solution, with the digit at the ith position indicating whether the ith element should be included, for the above example, the solution will be given by {1, 1, 0, 0}, here 1 represent that we have select the element which at ith position and 0 represent we don’t select the element at ith position.
Classification of Branch and Bound Problems:
The Branch and Bound method can be classified into three types based on the order in which the state space tree is searched. 

FIFO Branch and Bound
LIFO Branch and Bound
Least Cost-Branch and Bound
We will now discuss each of these methods in more detail. To denote the solutions in these methods, we will use the variable solution method.

1. FIFO Branch and Bound
First-In-First-Out is an approach to the branch and bound problem that uses the queue approach to create a state-space tree. In this case, the breadth-first search is performed, that is, the elements at a certain level are all searched, and then the elements at the next level are searched, starting with the first child of the first node at the previous level.

2. LIFO Branch and Bound
The Last-In-First-Out approach for this problem uses stack in creating the state space tree. When nodes are added to a state space tree, they are added to a stack. After all nodes of a level have been added, we pop the topmost element from the stack and explore it.

3. Least Cost-Branch and Bound
To explore the state space tree, this method uses the cost function. The previous two methods also calculate the cost function at each node but the cost is not been used for further exploration.

In this technique, nodes are explored based on their costs, the cost of the node can be defined using the problem and with the help of the given problem, we can define the cost function. Once the cost function is defined, we can define the cost of the node.
Now, Consider a node whose cost has been determined. If this value is greater than U0, this node or its children will not be able to give a solution. As a result, we can kill this node and not explore its further branches. As a result, this method prevents us from exploring cases that are not worth it, which makes it more efficient for us. 

Advantages of Branch and Bound Algorithm:
* We don’t explore all the nodes in a branch and bound algorithm. Due to this, the branch and the bound algorithm have a lower time complexity than other algorithms.
* Whenever the problem is small and the branching can be completed in a reasonable amount of time, the algorithm finds an optimal solution.
* By using the branch and bound algorithm, the optimal solution is reached in a minimal amount of time. When exploring a tree, it does not repeat nodes.

Disadvantages of Branch and Bound Algorithm:
* It takes a long time to run the branch and bound algorithm. 
* In the worst-case scenario, the number of nodes in the tree may be too large based on the size of the problem.

Conclusion
The branch and bound algorithms are one of the most popular algorithms used in optimization problems that we have discussed in our tutorial. We have also explained when a branch and bound algorithm is appropriate for a user to use. In addition, we presented an algorithm based on branches and bounds for assigning jobs. Lastly, we discussed some advantages and disadvantages of branch and bound algorithms.
