## Graph and its representations ---

What is Graph Data Structure?
A Graph is a non-linear data structure consisting of vertices and edges. 
The vertices are sometimes also referred to as nodes and the edges are lines or arcs that connect 
any two nodes in the graph. 
More formally a Graph is composed of a set of vertices( V ) and a set of edges( E ). The graph is denoted by G(V, E).

Representations of Graph
Here are the two most common ways to represent a graph :

* Adjacency Matrix
* Adjacency List

### Adjacency Matrix

An adjacency matrix is a way of representing a graph as a matrix of boolean (0’s and 1’s).
Let’s assume there are n vertices in the graph. 
So, create a 2D matrix `adjMat[n][n]` having dimension n x n.

If there is an edge from vertex i to j, mark adjMat[i][j] as 1.
If there is no edge from vertex i to j, mark adjMat[i][j] as 0.

### Representation of Undirected Graph to Adjacency Matrix:

The below figure shows an undirected graph. Initially, the entire Matrix is ​​initialized to 0. 
If there is an edge from source to destination, we insert 1 to both cases 
(adjMat[destination] and adjMat[destination]) because we can go either way.


Representation of Directed Graph to Adjacency Matrix:
The below figure shows a directed graph. Initially, the entire Matrix is ​​initialized to 0. If there is an edge from source to destination, we insert 1 for that particular adjMat[destination].

### Adjacency List

An array of Lists is used to store edges between two vertices. 
The size of array is equal to the number of vertices (i.e, n). 
Each index in this array represents a specific vertex in the graph. 
The entry at the index i of the array contains a linked list containing the vertices that are adjacent to vertex i.

Let’s assume there are n vertices in the graph So, create an array of list of size n as adjList[n].

adjList[0] will have all the nodes which are connected (neighbour) to vertex 0.
adjList[1] will have all the nodes which are connected (neighbour) to vertex 1 and so on.

The below undirected graph has 3 vertices. So, an array of list will be created of size 3, 
where each indices represent the vertices. Now, vertex 0 has two neighbours (i.e, 1 and 2). 
So, insert vertex 1 and 2 at indices 0 of array. Similarly, For vertex 1, it has two neighbour (i.e, 2 and 0) 
So, insert vertices 2 and 0 at indices 1 of array. Similarly, for vertex 2, insert its neighbours in array of list.

Graph-Representation-of-Undirected-graph-to-Adjacency-List
Undirected Graph to Adjacency list

Representation of Directed Graph to Adjacency list:
The below directed graph has 3 vertices. So, an array of list will be created of size 3, where each indices represent the vertices. Now, vertex 0 has no neighbours. For vertex 1, it has two neighbour (i.e, 0 and 2) So, insert vertices 0 and 2 at indices 1 of array. Similarly, for vertex 2, insert its neighbours in array of list.

Graph-Representation-of-Directed-graph-to-Adjacency-List
Directed Graph to Adjacency list

Types of Graphs with Examples
Last Updated : 21 Apr, 2024
A Graph is a non-linear data structure consisting of nodes and edges. The nodes are sometimes also referred to as vertices and the edges are lines or arcs that connect any two nodes in the graph. More formally a Graph can be defined as, A Graph consisting of a finite set of vertices(or nodes) and a set of edges that connect a pair of nodes

* Undirected Graphs: A graph in which edges have no direction, i.e., the edges do not have arrows indicating the direction of traversal. Example: A social network graph where friendships are not directional.
* Directed Graphs: A graph in which edges have a direction, i.e., the edges have arrows indicating the direction of traversal. Example: A web page graph where links between pages are directional.
* Weighted Graphs: A graph in which edges have weights or costs associated with them. Example: A road network graph where the weights can represent the distance between two cities.
* Unweighted Graphs: A graph in which edges have no weights or costs associated with them. Example: A social network graph where the edges represent friendships.
* Complete Graphs: A graph in which each vertex is connected to every other vertex. Example: A tournament graph where every player plays against every other player.
* Bipartite Graphs: A graph in which the vertices can be divided into two disjoint sets such that every edge connects a vertex in one set to a vertex in the other set. Example: A job applicant graph where the vertices can be divided into job applicants and job openings.
* Trees: A connected graph with no cycles. Example: A family tree where each person is connected to their parents.
* Cycles: A graph with at least one cycle. Example: A bike-sharing graph where the cycles represent the routes that the bikes take.
* Sparse Graphs: A graph with relatively few edges compared to the number of vertices. Example: A chemical reaction graph where each vertex represents a chemical compound and each edge represents a reaction between two compounds.
* Dense Graphs: A graph with many edges compared to the number of vertices. Example: A social network graph where each vertex represents a person and each edge represents a friendship.

### Types of Graphs:

1. Finite Graphs
 A graph is said to be finite if it has a finite number of vertices and a finite number of edges. A finite graph is a graph with a finite number of vertices and edges. In other words, both the number of vertices and the number of edges in a finite graph are limited and can be counted. Finite graphs are often used to model real-world situations, where there is a limited number of objects and relationships between the


2. Infinite Graph: 
A graph is said to be infinite if it has an infinite number of vertices as well as an infinite number of edges. 


3. Trivial Graph: 
A graph is said to be trivial if a finite graph contains only one vertex and no edge. 
A trivial graph is a graph with only one vertex and no edges. 
It is also known as a singleton graph or a single vertex graph. 
A trivial graph is the simplest type of graph and is often used as a starting point for building more complex graphs. 
In graph theory, trivial graphs are considered to be a degenerate case and are not typically studied in detail


4. Simple Graph:
A simple graph is a graph that does not contain more than one edge between the pair of vertices. A simple railway track connecting different cities is an example of a simple graph. 

 

5. Multi Graph:
Any graph which contains some parallel edges but doesn’t contain any self-loop is called a multigraph. For example a Road Map. 

Parallel Edges: If two vertices are connected with more than one edge then such edges are called parallel edges that are many routes but one destination.
Loop: An edge of a graph that starts from a vertex and ends at the same vertex is called a loop or a self-loop.


6. Null Graph:
A graph of order n and size zero is a graph where there are only isolated vertices with no edges connecting any pair of vertices.
A null graph is a graph with no edges. 
In other words, it is a graph with only vertices and no connections between them. 
A null graph can also be referred to as an edgeless graph, an isolated graph, or a discrete graph


7. Complete Graph:
A simple graph with n vertices is called a complete graph if the degree of each vertex is n-1, that is, 
one vertex is attached with n-1 edges or the rest of the vertices in the graph. 
A complete graph is also called Full Graph. 

 
8. Pseudo Graph:
A graph G with a self-loop and some multiple edges is called a pseudo graph. 
A pseudograph is a type of graph that allows for the existence of self-loops (edges that connect a vertex to itself) 
and multiple edges (more than one edge connecting two vertices). 
In contrast, a simple graph is a graph that does not allow for loops or multiple edges. 

9. Regular Graph:
A simple graph is said to be regular if all vertices of graph G are of equal degree. 
All complete graphs are regular but vice versa is not possible. 
A regular graph is a type of undirected graph where every vertex has the same number of edges or neighbors. 
In other words, if a graph is regular, then every vertex has the same degree. 


10. Bipartite Graph:
A graph G = (V, E) is said to be a bipartite graph if its vertex set V(G) can be partitioned into two non-empty disjoint subsets. 
V1(G) and V2(G) in such a way that each edge e of E(G) has one end in V1(G) and another end in V2(G). 
The partition V1 U V2 = V is called Bipartite of G. Here in the figure: V1(G)={V5, V4, V3} and V2(G)={V1, V2} 


11. Labeled Graph:
If the vertices and edges of a graph are labeled with name, date, or weight then it is called a labeled graph. It is also called Weighted Graph. 


12. Digraph Graph:
A graph G = (V, E) with a mapping f such that every edge maps onto some ordered pair of vertices (Vi, Vj) are called a Digraph. 
It is also called Directed Graph. 
The ordered pair (Vi, Vj) means an edge between Vi and Vj with an arrow directed from Vi to Vj. 
Here in the figure: e1 = (V1, V2) e2 = (V2, V3) e4 = (V2, V4) 


13. Subgraph:
A graph G1 = (V1, E1) is called a subgraph of a graph G(V, E) if V1(G) is a subset of V(G) 
and E1(G) is a subset of E(G) such that each edge of G1 has same end vertices as in G. 

 

14. Connected or Disconnected Graph:
Graph G is said to be connected if any pair of vertices (Vi, Vj) of a graph G is reachable from one another. 
Or a graph is said to be connected if there exists at least one path between each and every pair of vertices in graph G, otherwise, it is disconnected. 
A null graph with n vertices is a disconnected graph consisting of n components. 
Each component consists of one vertex and no edge. 



15. Cyclic Graph:
A graph G consisting of n vertices and n> = 3 that is V1, V2, V3- – – – Vn and edges (V1, V2), (V2, V3), (V3, V4)- – – – (Vn, V1) are called cyclic graph. 



16. Types of Subgraphs:

  * Vertex disjoint subgraph: Any two graph G1 = (V1, E1) and G2 = (V2, E2) are said to be vertex disjoint of a graph G = (V, E) 
  if V1(G1) intersection V2(G2) = null. In the figure, there is no common vertex between G1 and G2.
  
  * Edge disjoint subgraph: A subgraph is said to be edge-disjoint if E1(G1) intersection E2(G2) = null. In the figure, there is no common edge between G1 and G2.
Note: Edge disjoint subgraph may have vertices in common but a vertex disjoint graph cannot have a common edge, so the vertex disjoint subgraph will always be an edge-disjoint subgraph.

17. Spanning Subgraph
Consider the graph G(V,E) as shown below. 
A spanning subgraph is a subgraph that contains all the vertices of the original graph G that is G'(V’,E’) is spanning if V’=V and E’ is a subset of E.

So one of the spanning subgraph can be as shown below G'(V’,E’). It has all the vertices of the original graph G and some of the edges of G.

This is just one of the many spanning subgraphs of graph G. We can create various other spanning subgraphs by different combinations of edges. Note that if we consider a graph G'(V’,E’) where V’=V and E’=E, then graph G’ is a spanning subgraph of graph G(V,E).

**Advantages of graphs**:

* Graphs can be used to model and analyze complex systems and relationships.
* They are useful for visualizing and understanding data.
* Graph algorithms are widely used in computer science and other fields, such as social network analysis, logistics, and transportation.
* Graphs can be used to represent a wide range of data types, including social networks, road networks, and the internet.

**Disadvantages of graphs**:
* Large graphs can be difficult to visualize and analyze.
* Graph algorithms can be computationally expensive, especially for large graphs.
* The interpretation of graph results can be subjective and may require domain-specific knowledge.
* Graphs can be susceptible to noise and outliers, which can impact the accuracy of analysis results.

### Basic Properties of a Graph
Last Updated : 15 Mar, 2023
A Graph is a non-linear data structure consisting of nodes and edges. 
The nodes are sometimes also referred to as vertices and the edges are lines or arcs that connect any two nodes in the graph.

The basic properties of a graph include:

* Vertices (nodes): The points where edges meet in a graph are known as vertices or nodes. A vertex can represent a physical object, concept, or abstract entity.
* Edges: The connections between vertices are known as edges. They can be undirected (bidirectional) or directed (unidirectional).
* Weight: A weight can be assigned to an edge, representing the cost or distance between two vertices. A weighted graph is a graph where the edges have weights.
* Degree: The degree of a vertex is the number of edges that connect to it. In a directed graph, the in-degree of a vertex is the number of edges that point to it, and the out-degree is the number of edges that start from it.
* Path: A path is a sequence of vertices that are connected by edges. A simple path does not contain any repeated vertices or edges.
* Cycle: A cycle is a path that starts and ends at the same vertex. A simple cycle does not contain any repeated vertices or edges.
* Connectedness: A graph is said to be connected if there is a path between any two vertices. A disconnected graph is a graph that is not connected.
* Planarity: A graph is said to be planar if it can be drawn on a plane without any edges crossing each other.
* Bipartiteness: A graph is said to be bipartite if its vertices can be divided into two disjoint sets such that no two vertices in the same set are connected by an edge.

Properties of Graphs are basically used for the characterization of graphs depending on their structures. 
We defined these properties in specific terms that pertain to the domain of graph theory. 
In this article, we are going to discuss some properties of Graphs these are as follows:

Distance between two Vertices:

> It is basically the number of edges that are available in the shortest path between vertex A and vertex B.If there is more than one edge that is used to connect two vertices then we basically considered the shortest path as the distance between these two vertices.

Notation used :

$d(A, B)$

here function d is basically showing the distance between vertex A and vertex B.
Let us understand this using an example:


In the above diagram, let’s try to find the distance between vertices b and d.
d(b, d)

We can go from vertex b to vertex d in different ways such as
1.ba, af, fe, ed here the d(b, d) will be 4.
2.ba, af, fc, cd here the d(b, d) will be 4.
3.bc, cf, fe, ed here the d(b, d) will be 4.
4.bc, cd here the d(b, d) will be 2.
hence the minimum distance between vertex b and vertex d is 2.

> The eccentricity of a Vertex: Maximum distance from a vertex to all other vertices is considered as the Eccentricity of that vertex.

Notation used:
e(V)
here e(v) determines the eccentricity of vertex V.
Let us try to understand this using following example.


From the above diagram lets try to find the eccentricity of vertex b.
e(b)
d(b, a)=1
d(b, c)=1
d(b, d)=2
d(b, e)=3
d(b, f)=2
d(b, g)=2

Hence the eccentricity of vertex b is 3

> Radius of a Connected Graph: The minimum value of eccentricity from all vertices is basically considered as the radius of connected graph.

Notation used:
r(G)
here G is the connected graph.
Let us try to understand this using following example. 


From the above diagram:
r(G) is 2.

Because the minimum value of eccentricity from all vertices is 2.

> Diameter of A Connected Graph: Unlike the radius of the connected graph here we basically used the maximum value of eccentricity from all vertices to determine the diameter of the graph.

Notation used:
d(G)
where G is the connected graph.
Let us try to understand this using following example. 

From the above diagram:
d(G) is 3.
Because the maximum value of eccentricity from all vertices is 3.

> Central Point and Centre: The vertex having minimum eccentricity is considered as the central point of the graph.And the sets of all central point is considered as the centre of Graph.

if
e(V)=r(G)
then v is the central point.
Let us try to understand this using following example. 


In the above diagram the central point will be f.
because 
e(f)=r(G)=2
hence f is considered as the central point of graph.
Hence f is also the centre of the graph.

### Applications, Advantages and Disadvantages of Graph

Last Updated : 17 Apr, 2023

Graph is a non-linear data structure that contains nodes (vertices) and edges. 
A graph is a collection of set of vertices and edges (formed by connecting two vertices). 
A graph is defined as G = {V, E} where V is the set of vertices and E is the set of edges. 

Graphs can be used to model a wide variety of real-world problems, including social networks, transportation networks, and communication networks. They can be represented in various ways, such as by a set of vertices and a set of edges, or by a matrix or an adjacency list. The two most common types of graphs are directed and undirected graphs.

**Terminologies of Graphs**:

* An edge is one of the two primary units used to form graphs. Each edge has two ends, which are vertices to which it is attached.

* If two vertices are endpoints of the same edge, they are adjacent.

* A vertex’s outgoing edges are directed edges that point to the origin.

* A vertex’s incoming edges are directed edges that point to the vertex’s destination.

* The total number of edges occurring to a vertex in a graph is its degree.

* A vertex with an in-degree of zero is referred to as a source vertex, while one with an out-degree of zero is known as sink vertex.

* A path is a set of alternating vertices and edges, with each vertex connected by an edge.

* The path that starts and finishes at the same vertex is known as a cycle.

* A path with unique vertices is called a simple path.

* A spanning subgraph that is also a tree is known as a spanning tree.

* A connected component is the unconnected graph’s most connected subgraph.

* A bridge, which is an edge of removal, would sever the graph.

* Forest is a graph without a cycle.

**Graph Representation**:

Graph can be represented in the following ways:

* Set Representation: Set representation of a graph involves two sets: Set of vertices V = {V1, V2, V3, V4} and set of edges E = {{V1, V2}, {V2, V3}, {V3, V4}, {V4, V1}}. This representation is efficient for memory but does not allow parallel edges.

* Sequential Representation: This representation of a graph can be represented by means of matrices: Adjacency Matrix, Incidence matrix and Path matrix.

* Adjacency Matrix: This matrix includes information about the adjacent nodes. Here, aij = 1 if there is an edge from Vi to Vj otherwise 0. It is a matrix of order V×V.

* Incidence Matrix: This matrix includes information about the incidence of edges on the nodes. Here, aij = 1 if the jth edge Ej is incident on ith vertex Vi otherwise 0. It is a matrix of order V×E.

* Path Matrix: This matrix includes information about the simple path between two vertices. Here, Pij = 1 if there is a path from Vi to Vj otherwise 0. It is also called as reachability matrix of graph G.  

* Linked Representation: This representation gives the information about the nodes to which a specific node is connected i.e. adjacency lists. This representation gives the adjacency lists of the vertices with the help of array and linked lists. In the adjacency lists, the vertices which are connected with the specific vertex are arranged in the form of lists which is connected to that vertex.

**Real-Time Applications of Graph**:

* Social media analysis: Social media platforms generate vast amounts of data in real-time, which can be analyzed using graphs to identify trends, sentiment, and key influencers. This can be useful for marketing, customer service, and reputation management.

* Network monitoring: Graphs can be used to monitor network traffic in real-time, allowing network administrators to identify potential bottlenecks, security threats, and other issues. This is critical for ensuring the smooth operation of complex networks.

* Financial trading: Graphs can be used to analyze real-time financial data, such as stock prices and market trends, to identify patterns and make trading decisions. This is particularly important for high-frequency trading, where even small delays can have a significant impact on profits.

* Internet of Things (IoT) management: IoT devices generate vast amounts of data in real-time, which can be analyzed using graphs to identify patterns, optimize performance, and detect anomalies. This is important for managing large-scale IoT deployments.

* Autonomous vehicles: Graphs can be used to model the real-time environment around autonomous vehicles, allowing them to navigate safely and efficiently. This requires real-time data from sensors and other sources, which can be processed using graph algorithms.

* Disease surveillance: Graphs can be used to model the spread of infectious diseases in real-time, allowing health officials to identify outbreaks and implement effective containment strategies. This is particularly important during pandemics or other public health emergencies.

The best example of graphs in the real world is Facebook. Each person on Facebook is a node and is connected through edges. Thus, A is a friend of B. B is a friend of C, and so on.

**Advantages of Graph**:

* Representing complex data: Graphs are effective tools for representing complex data, especially when the relationships between the data points are not straightforward. They can help to uncover patterns, trends, and insights that may be difficult to see using other methods.

* Efficient data processing: Graphs can be processed efficiently using graph algorithms, which are specifically designed to work with graph data structures. This makes it possible to perform complex operations on large datasets quickly and effectively.

* Network analysis: Graphs are commonly used in network analysis to study relationships between individuals or organizations, as well as to identify important nodes and edges in a network. This is useful in a variety of fields, including social sciences, business, and marketing.

* Pathfinding: Graphs can be used to find the shortest path between two points, which is a common problem in computer science, logistics, and transportation planning.

* Visualization: Graphs are highly visual, making it easy to communicate complex data and relationships in a clear and concise way. This makes them useful for presentations, reports, and data analysis.

* Machine learning: Graphs can be used in machine learning to model complex relationships between variables, such as in recommendation systems or fraud detection.
Graphs are used in computer science to depict the flow of computation.

* Users on Facebook are referred to as vertices, and if they are friends, there is an edge connecting them. The Friend Suggestion system on Facebook is based on graph theory.

You come across the Resources Allocation Graph in the Operating System, where each process and resource are regarded vertically. Edges are drawn from resources to assigned functions or from the requesting process to the desired resources. A stalemate will develop if this results in the establishment of a cycle.
Web pages are referred to as vertices on the World Wide Web. Suppose there is a link from page A to page B that can represent an edge. this application is an illustration of a directed graph.
Graph transformation systems manipulate graphs in memory using rules, Graph databases store and query graph-structured data in a transaction-safe, perment manner.

**Disadvantages of Graph**:

* Limited representation: Graphs can only represent relationships between objects, and not their properties or attributes. This means that in order to fully understand the data, it may be necessary to supplement the graph with additional information.

* Difficulty in interpretation: Graphs can be difficult to interpret, especially if they are large or complex. This can make it challenging to extract meaningful insights from the data, and may require advanced analytical techniques or domain expertise.

* Scalability issues: As the number of nodes and edges in a graph increases, the processing time and memory required to analyze it also increases. This can make it difficult to work with large or complex graphs.

* Data quality issues: Graphs are only as good as the data they are based on, and if the data is incomplete, inconsistent, or inaccurate, the graph may not accurately reflect the relationships between objects.

* Lack of standardization: There are many different types of graphs, and each has its own strengths and weaknesses. This can make it difficult to compare graphs from different sources, or to choose the best type of graph for a given analysis.

* Privacy concerns: Graphs can reveal sensitive information about individuals or organizations, which can raise privacy concerns, especially in social network analysis or marketing.

___

### Transpose graph
Last Updated : 26 Feb, 2024
Transpose of a directed graph G is another directed graph on the same set of vertices with all of the edges reversed compared 
to the orientation of the corresponding edges in G. That is, if G contains an edge (u, v) 
then the converse/transpose/reverse of G contains an edge (v, u) and vice versa. Given a graph (represented as adjacency list), 
we need to find another graph which is the transpose of the given graph. 

Input : figure (i) is the input graph.
Output : figure (ii) is the transpose graph of the given graph.
We traverse the adjacency list and as we find a vertex v in the adjacency list of vertex u which indicates an edge from u to v in main graph, 
we just add an edge from v to u in the transpose graph i.e. add u in the adjacency list of vertex v of the new graph. 
Thus traversing lists of all vertices of main graph we can get the transpose graph. 
Thus the total time complexity of the algorithm is O(V+E) where V is number of vertices of graph and E is the number of edges of the graph. 
Note : It is simple to get the transpose of a graph which is stored in adjacency matrix format, you just need to get the transpose of that matrix. 

```javascript
<script>
// Javascript program to find transpose of a graph. 

// function to add an edge from vertex 
// source to vertex dest 
function addEdge(adj, src, dest) {
adj[src].push(dest)
}

// function to print adjacency list 
// of a graph 
function displayGraph(adj, v) {
for (let i = 0; i < v; i++) {
	document.write(i + "--> ")
	for (let j = 0; j < adj[i].length; j++) {
	document.write(adj[i][j] + " ")
	}
	document.write("<br>")
}
}

// function to get Transpose of a graph 
// taking adjacency list of given graph
// and that of Transpose graph 
function transposeGraph(adj, transpose, v) {

// traverse the adjacency list of given 
// graph and for each edge (u, v) add 
// an edge (v, u) in the transpose graph's
// adjacency list
for (let i = 0; i < v; i++)
	for (let j = 0; j < adj[i].length; j++)
	addEdge(transpose, adj[i][j], i)
}

// Driver Code
let v = 5
let adj = new Array(v).fill(0).map(() => new Array())
addEdge(adj, 0, 1)
addEdge(adj, 0, 4)
addEdge(adj, 0, 3)
addEdge(adj, 2, 0)
addEdge(adj, 3, 2)
addEdge(adj, 4, 1)
addEdge(adj, 4, 3)

// Finding transpose of graph represented 
// by adjacency list adj[] 
let transpose = new Array(v).fill(0).map(() => new Array())
transposeGraph(adj, transpose, v)

// displaying adjacency list of 
// transpose graph i.e. b 
displayGraph(transpose, v)

// This code is contributed by Saurabh Jaiswal

</script>
```

### Breadth First Search (BFS) for a Graph:

Breadth First Search (BFS) is a graph traversal algorithm that explores all the vertices in a graph at the current depth before moving on to the vertices at the next depth level. 

It starts at a specified vertex and visits all its neighbors before moving on to the next level of neighbors. 

BFS is commonly used in algorithms for pathfinding, connected components, and shortest path problems in graphs.

Relation between BFS for Graph and BFS for Tree:

Breadth-First Traversal (BFS) for a graph is similar to the Breadth-First Traversal of a tree.

The only catch here is, that, unlike trees, graphs may contain cycles, so we may come to the same node again. To avoid processing a node more than once, we divide the vertices into two categories:

Visited and
Not visited.
A boolean visited array is used to mark the visited vertices. 
For simplicity, it is assumed that all vertices are reachable from the starting vertex. BFS uses a queue data structure for traversal.

**Breadth First Search (BFS) for a Graph Algorithm**:

1. Initialization: Enqueue the starting node into a queue and mark it as visited.
2. Exploration: While the queue is not empty:
3. Dequeue a node from the queue and visit it (e.g., print its value).
4. For each unvisited neighbor of the dequeued node:
   + Enqueue the neighbor into the queue.
   + Mark the neighbor as visited.
5. Termination: Repeat step 2 until the queue is empty.

This algorithm ensures that all nodes in the graph are visited in a breadth-first manner, starting from the starting node.

**How Does the BFS Algorithm Work?**

Starting from the root, all the nodes at a particular level are visited first and then the nodes of the next level are traversed till all the nodes are visited.

To do this a queue is used. All the adjacent unvisited nodes of the current level are pushed into the queue and the nodes of the current level are marked visited and popped from the queue.

Step1: Initially queue and visited arrays are empty.
Queue and visited arrays are empty initially.

Step2: Push node 0 into queue and mark it visited.

Push node 0 into queue and mark it visited.

Step 3: Remove node 0 from the front of queue and visit the unvisited neighbours and push them into queue.

Remove node 0 from the front of queue and visited the unvisited neighbours and push into queue.

Step 4: Remove node 1 from the front of queue and visit the unvisited neighbours and push them into queue.

Remove node 1 from the front of queue and visited the unvisited neighbours and push

Step 5: Remove node 2 from the front of queue and visit the unvisited neighbours and push them into queue.

Remove node 2 from the front of queue and visit the unvisited neighbours and push them into queue.

Step 6: Remove node 3 from the front of queue and visit the unvisited neighbours and push them into queue. 
As we can see that every neighbours of node 3 is visited, so move to the next node that are in the front of the queue.

Remove node 3 from the front of queue and visit the unvisited neighbours and push them into queue. 

Steps 7: Remove node 4 from the front of queue and visit the unvisited neighbours and push them into queue. 
As we can see that every neighbours of node 4 are visited, so move to the next node that is in the front of the queue.

Remove node 4 from the front of queue and visit the unvisited neighbours and push them into queue.


Now, Queue becomes empty, So, terminate these process of iteration.

```javascript
// Class to represent a graph using adjacency list
class Graph {
    constructor() {
        this.adjList = {};
    }

    // Function to add an edge to the graph
    addEdge(u, v) {
        if (!this.adjList[u]) this.adjList[u] = [];
        this.adjList[u].push(v);
    }

    // Function to perform Breadth First Search on a graph represented using adjacency list
    bfs(startNode) {
        // Create a queue for BFS
        const queue = [];
        const visited = new Array(Object.keys(this.adjList).length).fill(false);

        // Mark the current node as visited and enqueue it
        visited[startNode] = true;
        queue.push(startNode);

        // Iterate over the queue
        while (queue.length !== 0) {
            // Dequeue a vertex from queue and print it
            const currentNode = queue.shift();
            console.log(currentNode + " ");

            // Get all adjacent vertices of the dequeued vertex currentNode
            // If an adjacent has not been visited, then mark it visited and enqueue it
            for (const neighbor of this.adjList[currentNode] || []) {
                if (!visited[neighbor]) {
                    visited[neighbor] = true;
                    queue.push(neighbor);
                }
            }
        }
    }
}

// Create a graph
const graph = new Graph();

// Add edges to the graph
graph.addEdge(0, 1);
graph.addEdge(0, 2);
graph.addEdge(1, 3);
graph.addEdge(1, 4);
graph.addEdge(2, 4);

// Perform BFS traversal starting from vertex 0
console.log("Breadth First Traversal starting from vertex 0: ");
graph.bfs(0);
```


### Depth First Search or DFS for a Graph

Last Updated : 16 Feb, 2024

Depth First Traversal (or DFS) for a graph is similar to Depth First Traversal of a tree. 

The only catch here is, that, unlike trees, graphs may contain cycles (a node may be visited twice). 

To avoid processing a node more than once, use a boolean visited array. A graph can have more than one DFS traversal.

```javascript
// Javascript program to print DFS
// traversal from a given 
// graph

// This class represents a
// directed graph using adjacency
// list representation
class Graph
{
	
	// Constructor
	constructor(v)
	{
		this.V = v;
		this.adj = new Array(v);
		for(let i = 0; i < v; i++)
			this.adj[i] = [];
	}
	
	// Function to add an edge into the graph
	addEdge(v, w)
	{
		
		// Add w to v's list.
		this.adj[v].push(w); 
	}
	
	// A function used by DFS
	DFSUtil(v, visited)
	{
		
		// Mark the current node as visited and print it
		visited[v] = true;
		console.log(v + " ");

		// Recur for all the vertices adjacent to this
		// vertex
		for(let i of this.adj[v].values())
		{
			let n = i
			if (!visited[n])
				this.DFSUtil(n, visited);
		}
	}
	
	// The function to do DFS traversal.
	// It uses recursive
	// DFSUtil()
	DFS(v)
	{
		
		// Mark all the vertices as
		// not visited(set as
		// false by default in java)
		let visited = new Array(this.V);
		for(let i = 0; i < this.V; i++)
			visited[i] = false;

		// Call the recursive helper
		// function to print DFS
		// traversal
		this.DFSUtil(v, visited);
	}
}

// Driver Code
g = new Graph(4);

g.addEdge(0, 1);
g.addEdge(0, 2);
g.addEdge(1, 2);
g.addEdge(2, 0);
g.addEdge(2, 3);
g.addEdge(3, 3);

console.log("Following is Depth First Traversal " + 
			"(starting from vertex 2)");

g.DFS(2);

// This code is contributed by avanitrachhadiya2155
```

### Applications, Advantages and Disadvantages of Depth First Search (DFS)

Depth First Search is a widely used algorithm for traversing a graph. 
Here we have discussed some applications, advantages, and disadvantages of the algorithm.

**Applications of Depth First Search**:

1. Detecting cycle in a graph: A graph has a cycle if and only if we see a back edge during DFS. So we can run DFS for the graph and check for back edges.

2. Path Finding: We can specialize the DFS algorithm to find a path between two given vertices u and z. 

Call DFS(G, u) with u as the start vertex.
 
Use a stack S to keep track of the path between the start vertex and the current vertex. 

As soon as destination vertex z is encountered, return the path as the contents of the stack

3. Topological Sorting: Topological Sorting is mainly used for scheduling jobs from the given dependencies among jobs. In computer science, applications of this type arise in instruction scheduling, ordering of formula cell evaluation when recomputing formula values in spreadsheets, logic synthesis, determining the order of compilation tasks to perform in makefiles, data serialization, and resolving symbol dependencies in linkers.

4. To test if a graph is bipartite: We can augment either BFS or DFS when we first discover a new vertex, color it opposite its parents, and for each other edge, check it doesn’t link two vertices of the same color. The first vertex in any connected component can be red or black.

5. Finding Strongly Connected Components of a graph: A directed graph is called strongly connected if there is a path from each vertex in the graph to every other vertex. (See this for DFS-based algo for finding Strongly Connected Components)

6. Solving puzzles with only one solution: such as mazes. (DFS can be adapted to find all solutions to a maze by only including nodes on the current path in the visited set.).

7. Web crawlers: Depth-first search can be used in the implementation of web crawlers to explore the links on a website.

8. Maze generation: Depth-first search can be used to generate random mazes.

9. Model checking: Depth-first search can be used in model checking, which is the process of checking that a model of a system meets a certain set of properties.

10. Backtracking: Depth-first search can be used in backtracking algorithms.

**Advantages of Depth First Search**:

* Memory requirement is only linear with respect to the search graph. This is in contrast with breadth-first search which requires more space. The reason is that the algorithm only needs to store a stack of nodes on the path from the root to the current node.

* The time complexity of a depth-first Search to depth d and branching factor b (the number of children at each node, the outdegree) is O(bd) since it generates the same set of nodes as breadth-first search, but simply in a different order. Thus practically depth-first search is time-limited rather than space-limited.

* If depth-first search finds solution without exploring much in a path then the time and space it takes will be very less.

* DFS requires less memory since only the nodes on the current path are stored. By chance DFS may find a solution without examining much of the search space at all.

**Disadvantages of Depth First Search**:

* The disadvantage of Depth-First Search is that there is a possibility that it may down the left-most path forever. Even a finite graph can generate an infinite solution to this problem is to impose a cutoff depth on the search. Although ideal cutoff is the solution depth d and this value is rarely known in advance of actually solving the problem. If the chosen cutoff depth is less than d, the algorithm will fail to find a solution, whereas if the cutoff depth is greater than d, a large price is paid in execution time, and the first solution found may not be an optimal one.
* Depth-First Search is not guaranteed to find the solution.
* And there is no guarantee to find a minimal solution, if more than one solution.
 
### Applications, Advantages and Disadvantages of Breadth First Search (BFS)

We have earlier discussed Breadth First Traversal Algorithm for Graphs. Here in this article, we will see the applications, advantages, and disadvantages of the Breadth First Search.

**Applications of Breadth First Search**:

1. Shortest Path and Minimum Spanning Tree for unweighted graph: In an unweighted graph, the shortest path is the path with the least number of edges. With Breadth First, we always reach a vertex from a given source using the minimum number of edges. Also, in the case of unweighted graphs, any spanning tree is Minimum Spanning Tree and we can use either Depth or Breadth first traversal for finding a spanning tree. 

2. Minimum Spanning Tree for weighted graphs: We can also find Minimum Spanning Tree for weighted graphs using BFT, but the condition is that the weight should be non-negative and the same for each pair of vertices.

3. Peer-to-Peer Networks: In Peer-to-Peer Networks like BitTorrent, Breadth First Search is used to find all neighbor nodes. 

4. Crawlers in Search Engines: Crawlers build an index using Breadth First. The idea is to start from the source page and follow all links from the source and keep doing the same. Depth First Traversal can also be used for crawlers, but the advantage of Breadth First Traversal is, the depth or levels of the built tree can be limited.

5. Social Networking Websites: In social networks, we can find people within a given distance ‘k’ from a person using Breadth First Search till ‘k’ levels.

6. GPS Navigation systems: Breadth First Search is used to find all neighboring locations.

7. Broadcasting in Network: In networks, a broadcasted packet follows Breadth First Search to reach all nodes.

8. In Garbage Collection: Breadth First Search is used in copying garbage collection using Cheney’s algorithm. Breadth First Search is preferred over Depth First Search because of a better locality of reference.

9. Cycle detection in undirected graph: In undirected graphs, either Breadth First Search or Depth First Search can be used to detect a cycle. We can use BFS to detect cycle in a directed graph also.

10. Ford–Fulkerson algorithm In Ford – Fulkerson algorithm, we can either use Breadth First or Depth First Traversal to find the maximum flow. Breadth First Traversal is preferred as it reduces the worst-case time complexity to O(VE2).

11. To test if a graph is Bipartite: We can either use Breadth First or Depth First Traversal.

12. Path Finding: We can either use Breadth First or Depth First Traversal to find if there is a path between two vertices. 

13. Finding all nodes within one connected component: We can either use Breadth First or Depth First Traversal to find all nodes reachable from a given node. 

14. AI: In AI, BFS is used in traversing a game tree to find the best move.

15. Network Security: In the field of network security, BFS is used in traversing a network to find all the devices connected to it.

16. Connected Component: We can find all connected components in an undirected graph.

17. Topological sorting: BFS can be used to find a topological ordering of the nodes in a directed acyclic graph (DAG).

18. Image processing: BFS can be used to flood-fill an image with a particular color or to find connected components of pixels.

19. Recommender systems: BFS can be used to find similar items in a large dataset by traversing the items’ connections in a similarity graph.

20. Other usages: Many algorithms like Prim’s Minimum Spanning Tree and Dijkstra’s Single Source Shortest Path use structures similar to Breadth First Search. 

**Advantages of Breadth First Search**:

BFS will never get trapped exploring the useful path forever.

If there is a solution, BFS will definitely find it.

If there is more than one solution then BFS can find the minimal one that requires less number of steps.

Low storage requirement – linear with depth.

Easily programmable.

**Disadvantages of Breadth First Search**:

The main drawback of BFS is its memory requirement. Since each level of the graph must be saved in order to generate the next level and the amount of memory is proportional to the number of nodes stored the space complexity of BFS is O(bd ), where b is the branching factor(the number of children at each node, the outdegree) and d is the depth. As a result, BFS is severely space-bound in practice so will exhaust the memory available on typical computers in a matter of minutes.

### Iterative Depth First Traversal of Graph
Last Updated : 29 Dec, 2022

Depth First Traversal (or Search) for a graph is similar to Depth First Traversal (DFS) of a tree. The only catch here is, unlike trees, graphs may contain cycles, so a node might be visited twice. To avoid processing a node more than once, use a boolean visited array. 

The recursive implementation of DFS is already discussed: previous post. 
Solution:

Approach: Depth-first search is an algorithm for traversing or searching tree or graph data structures. The algorithm starts at the root node (selecting some arbitrary node as the root node in the case of a graph) and explores as far as possible along each branch before backtracking. So the basic idea is to start from the root or any arbitrary node and mark the node and move to the adjacent unmarked node and continue this loop until there is no unmarked adjacent node. Then backtrack and check for other unmarked nodes and traverse them. Finally print the nodes in the path. 
The only difference between iterative DFS and recursive DFS is that the recursive stack is replaced by a stack of nodes.
Algorithm: 
1. Created a stack of nodes and visited array.
2. Insert the root in the stack.
3. Run a loop till the stack is not empty.
4. Pop the element from the stack and print the element.
5. For every adjacent and unvisited node of current node, mark the node and insert it in the stack.

```javascript
<script>

// An Iterative Javascript program to 
// do DFS traversal from a given source
// vertex. DFS(int s) traverses vertices
// reachable from s.

// This class represents a directed graph
// using adjacency list representation
class Graph{
	
constructor(V)
{
	this.V = V;
	this.adj = new Array(V);
	
	for(let i = 0; i < this.adj.length; i++)
		this.adj[i] = [];
}

// To add an edge to graph
addEdge(v, w)
{
	
	// Add w to v’s list.
	this.adj[v].push(w); 
}

// Prints all not yet visited 
// vertices reachable from s
DFS(s)
{
	
	// Initially mark all vertices as not visited
	let visited = [];
	for(let i = 0; i < this.V; i++)
		visited.push(false);

	// Create a stack for DFS
	let stack = [];
	
	// Push the current source node
	stack.push(s);
	
	while(stack.length != 0)
	{
		
		// Pop a vertex from stack and print it
		s = stack.pop();
		
		// Stack may contain same vertex twice. So
		// we need to print the popped item only
		// if it is not visited.
		if (visited[s] == false)
		{
			document.write(s + " ");
			visited[s] = true;
		}
		
		// Get all adjacent vertices of the
		// popped vertex s. If a adjacent has 
		// not been visited, then push it
		// to the stack.
		for(let node = 0; 
				node < this.adj[s].length;
				node++)
		{
			if (!visited[this.adj[s][node]])
				stack.push(this.adj[s][node])
		}
	}
}
}

// Driver code

// Total 5 vertices in graph
let g = new Graph(5);
g.addEdge(1, 0);
g.addEdge(0, 2);
g.addEdge(2, 1);
g.addEdge(0, 3);
g.addEdge(1, 4);

document.write("Following is the Depth " + 
			"First Traversal<br>");
g.DFS(0);

// This code is contributed by rag2127

</script>
```

Complexity Analysis: 
Time complexity: O(V + E), where V is the number of vertices and E is the number of edges in the graph.
Space Complexity: O(V). Since an extra visited array is needed of size V.

Modification of the above Solution: Note that the above implementation prints only vertices that are reachable from a given vertex. For example, if the edges 0-3 and 0-2 are removed, then the above program would only print 0. To print all vertices of a graph, call DFS for every unvisited vertex.


```javascript
<script>
//An Iterative Javascript program to do DFS traversal from
//a given source vertex. DFS() traverses vertices
//reachable from s.

// This class represents a directed graph using adjacency
	// list representation
class Graph
{
	//Constructor
	constructor(V)
	{
		this.V=V;
		this.adj = new Array(V);
		for (let i = 0; i < this.adj.length; i++)
				this.adj[i] = [];
	}
	
	//To add an edge to graph
	addEdge(v,w)
	{
		this.adj[v].push(w); // Add w to v’s list.
	}
	
	// prints all not yet visited vertices reachable from s
	DFSUtil(s,visited)
	{
		// Create a stack for DFS
			let stack = [];
			
			// Push the current source node
			stack.push(s);
			
			while(stack.length != 0)
			{
				// Pop a vertex from stack and print it
				s = stack.pop();
				
				
				// Stack may contain same vertex twice. So
				// we need to print the popped item only
				// if it is not visited.
				if(visited[s] == false)
				{
					document.write(s + " ");
					visited[s] = true;
				}
				
				// Get all adjacent vertices of the popped vertex s
				// If a adjacent has not been visited, then push it
				// to the stack.
				
				
				for (let itr=0;itr<this.adj[s].length;itr++)
				{
					let v = this.adj[s][itr];
					if(!visited[v])
						stack.push(v);
				}
				
			}
	}
	
	// prints all vertices in DFS manner
	DFS()
	{
		let visited = []
			// Mark all the vertices as not visited
			for (let i = 0; i < this.V; i++)
				visited.push(false);
	
			for (let i = 0; i < this.V; i++)
				if (!visited[i])
					this.DFSUtil(i, visited);
			
	}
	
}

// Driver program to test methods of graph class
let g = new Graph(5);
g.addEdge(1, 0);
g.addEdge(2, 1);
g.addEdge(3, 4);
g.addEdge(4, 0);

document.write("Following is Depth First Traversal<br>");
g.DFS();



// This code is contributed by avanitrachhadiya2155
</script>
```

Time complexity: O(V+E), The time complexity of DFS is O (V+E). Here V is the number of vertices and E is the number of edges. 
Auxiliary Space: O(V), The space complexity of DFS is O(V). The space is consumed by the recursion stack and the visited array.
 
 
BFS for Disconnected Graph
Last Updated : 14 Sep, 2023
In the previous post, BFS only with a particular vertex is performed i.e. it is assumed that all vertices are reachable from the starting vertex. But in the case of a disconnected graph or any vertex that is unreachable from all vertex, the previous implementation will not give the desired output, so in this post, a modification is done in BFS. 

Just to modify BFS, perform simple BFS from each 
unvisited vertex of given graph.
Following is the code when adjacency matrix representation is used for the graph.

```javascript

// Javascript implementation of modified BFS for adjacency matrix representation 

class Queue { 
	constructor() { 
	this.items = []; 
	} 

	// add element to the queue 
	push(element) { 
	return this.items.push(element); 
	} 

	// remove element from the queue 
	pop() { 
	if (this.items.length > 0) { 
		return this.items.shift(); 
	} 
	} 

	// view the first element 
	front() { 
	return this.items[0]; 
	} 

	// check if the queue is empty 
	empty() { 
	return this.items.length == 0; 
	} 
} 

function addEdge(edges, f, s) { 
	edges[f][s] = 1; 
} 
function printBFS(edges, V, start, visited) { 
	if (V == 0) return; 
	let BFS = new Queue(); 
	BFS.push(start); 
	visited[start] = 1; 
	while (!BFS.empty()) { 
	data = BFS.front(); 
	BFS.pop(); 
	console.log(data); 
	for (let i = 0; i < V; i++) { 
		if (edges[data][i] == 1) { 
		if (visited[i] == 0) { 
			BFS.push(i); 
			visited[i] = 1; 
		} 
		} 
	} 
	} 
} 

function BFSHelper(edges, V) { 
	if (V == 0) return; 
	let visited = new Array(V); 
	for (let i = 0; i < V; i++) { 
	visited[i] = 0; 
	} 
	for (let i = 0; i < V; i++) { 
	if (visited[i] == 0) { 
		printBFS(edges, V, i, visited); 
	} 
	} 
} 

let V = 5; 
let E = 6; 
if (E == 0) { 
	for (let i = 0; i < V; i++) { 
	console.log(i); 
	} 
} 

let edges = Array.from(Array(V), () => new Array(V)); 
for (let i = 0; i < V; i++) { 
	for (let j = 0; j < V; j++) { 
	edges[i][j] = 0; 
	} 
} 

addEdge(edges, 0, 4); 
addEdge(edges, 1, 2); 
addEdge(edges, 1, 3); 
addEdge(edges, 1, 4); 
addEdge(edges, 2, 3); 
addEdge(edges, 3, 4); 

BFSHelper(edges, V);
```

The time complexity of this algorithm is O(V + E), where V is the number of vertices and E is the number of edges. This is because we traverse each vertex and each edge once. 

The space complexity is O(V), since we use an array to store the visited vertices.

Following is the code when adjacency list representation is used for the graph.

```javascript
// JavaScript implementation of modified BFS 
class Graph { 
constructor() { 
	this.graph = new Map(); // Implementing graph using Map 
} 

// utility function to add edge in an undirected graph 
addEdge(a, b) { 
	if (this.graph.has(a)) { 
	let l = this.graph.get(a); 
	l.push(b); 
	this.graph.set(a, l); 
	} else { 
	this.graph.set(a, [b]); 
	} 
} 

// Helper function for BFS 
bfshelp(s, visited) { 
	// Create a queue for BFS 
	let q = []; 
	// Mark the current node as visited and enqueue it 
	q.push(s); 
	visited[s] = true; 

	while (q.length > 0) { 
	// Dequeue a vertex from queue and print it 
	let f = q.shift(); 
	console.log(f + " "); 

	// Check whether the current node is connected to any other node or not 
	if (this.graph.has(f)) { 
		let l = this.graph.get(f); 
		for (let n of l) { 
		// Get all adjacent vertices of the dequeued vertex f. 
		// If an adjacent has not been visited, then mark it visited and enqueue it 
		if (!visited[n]) { 
			visited[n] = true; 
			q.push(n); 
		} 
		} 
	} 
	} 
} 

// BFS function to check each node 
bfs(vertex) { 
	let visited = Array(vertex).fill(false); 
	// Marking each node as unvisited 
	for (let i = 0; i < vertex; i++) { 
	// Checking whether the node is visited or not 
	if (!visited[i]) { 
		this.bfshelp(i, visited); 
	} 
	} 
} 
} 

// Driver Code-The main function 
let g = new Graph(); 
let v = 5; 
g.addEdge(0, 4); 
g.addEdge(1, 2); 
g.addEdge(1, 3); 
g.addEdge(1, 4); 
g.addEdge(2, 3); 
g.addEdge(3, 4); 
g.bfs(v); 


//This code is contributed by shivamsharma215
```

The time complexity of the given BFS algorithm is O(V + E), where V is the number of vertices and E is the number of edges in the graph. 

The space complexity is also O(V + E) since we need to store the adjacency list and the visited array.


### Transitive Closure of a Graph using DFS
Last Updated : 18 Mar, 2024
Given a directed graph, find out if a vertex v is reachable from another vertex u for all vertex pairs (u, v) in the given graph. Here reachable means that there is a path from vertex u to v. The reach-ability matrix is called transitive closure of a graph.

We have discussed an O(V3) solution for this here. The solution was based on Floyd Warshall Algorithm. In this post, DFS solution is discussed. So for dense graph, it would become O(V3) and for sparse graph, it would become O(V2).

Below are the abstract steps of the algorithm. 

Create a matrix tc[V][V] that would finally have transitive closure of the given graph. Initialize all entries of tc[][] as 0.
Call DFS for every node of the graph to mark reachable vertices in tc[][]. In recursive calls to DFS, we don’t call DFS for an adjacent vertex if it is already marked as reachable in tc[][].
Below is the implementation of the above idea. The code uses adjacency list representation of input graph and builds a matrix tc[V][V] such that tc[u][v] would be true if v is reachable from u. 

Example:

 Input:
        A
       / \
      B   C
     /   / \
    D   E   F
Output: 

A, B, C, D, E, F

```javascript
<script>
/* Javascript program to print transitive
 closure of a graph*/
 
    class Graph
    {
        // Constructor
        constructor(v)
        {
            this.V = v;
            this.adj = new Array(v);
            this.tc = Array.from(Array(v), () => new Array(v).fill(0));
            for(let i = 0; i < v; i++)
                this.adj[i] = [];
        }

        // function to add an edge to graph
        addEdge(v, w)
        {
            this.adj[v].push(w);
        }

        // A recursive DFS traversal function that finds
        // all reachable vertices for s.
        DFSUtil(s, v)
        {
            // Mark reachability from s to v as true.
            this.tc[s][v] = 1;

            // Find all the vertices reachable through v
            for(let i of this.adj[v].values())
            {
                if(this.tc[s][i] == 0)
                    this.DFSUtil(s, i);
            }
        }

        // The function to find transitive closure. It uses
        // recursive DFSUtil()
        transitiveClosure()
        {
            // Call the recursive helper function to print DFS
            // traversal starting from all vertices one by one
            for(let i = 0; i < this.V; i++)
                this.DFSUtil(i, i); // Every vertex is reachable from self

            document.write("Transitive closure matrix is<br />")
            for(let i=0; i < this.V; i++)
            {    
                for(let j=0; j < this.V; j++)
                    document.write(this.tc[i][j] + " ");
                document.write("<br />")
            }
        }

    };

    // driver code
    g = new Graph(4);
    g.addEdge(0, 1);
    g.addEdge(0, 2);
    g.addEdge(1, 2);
    g.addEdge(2, 0);
    g.addEdge(2, 3);
    g.addEdge(3, 3);

    g.transitiveClosure();
    
    // This code is contributed by cavi4762.
</script>
```

Time Complexity : O(V^3) where V is the number of vertexes . For dense graph, it would become O(V3) and for sparse graph, it would become O(V2).
Auxiliary Space: O(V^2) where V is number of vertices.

Difference between BFS and DFS
Last Updated : 29 May, 2024
Breadth-First Search (BFS) and Depth-First Search (DFS) are two fundamental algorithms used for traversing or searching graphs and trees. This article covers the basic difference between Breadth-First Search and Depth-First Search.

Breadth-First Search (BFS):
BFS, Breadth-First Search, is a vertex-based technique for finding the shortest path in the graph. It uses a Queue data structure that follows first in first out. In BFS, one vertex is selected at a time when it is visited and marked then its adjacent are visited and stored in the queue. It is slower than DFS. 

```javascript
// This class represents a directed graph using adjacency list representation
class Graph {
    constructor(V) {
        this.V = V; // No. of vertices
        this.adj = new Array(V).fill(null).map(() => []); // Array of adjacency lists
    }

    // Function to add an edge to graph
    addEdge(v, w) {
        this.adj[v].push(w); // Add w to v’s list.
    }

    // Function to perform BFS traversal from a given source s
    BFS(s) {
        // Mark all the vertices as not visited
        let visited = new Array(this.V).fill(false);

        // Create a queue for BFS
        let queue = [];

        // Mark the current node as visited and enqueue it
        visited[s] = true;
        queue.push(s);

        // Mapping from integers to characters
        let map = ['A', 'B', 'C', 'D', 'E', 'F'];

        while (queue.length > 0) {
            // Dequeue a vertex from queue and print it
            s = queue.shift();
            console.log(map[s] + " "); // Use the mapping to print the original label

            // Get all adjacent vertices of the dequeued vertex s
            // If an adjacent has not been visited, then mark it visited
            // and enqueue it
            for (let i of this.adj[s]) {
                if (!visited[i]) {
                    queue.push(i);
                    visited[i] = true;
                }
            }
        }
    }
}

// Main function
function main() {
    // Create a graph given in the diagram
    /*     A
          / \
         B   C
        /   / \
       D   E   F
    */
    let g = new Graph(6);
    g.addEdge(0, 1);
    g.addEdge(0, 2);
    g.addEdge(1, 3);
    g.addEdge(2, 4);
    g.addEdge(2, 5);

    console.log("Breadth First Traversal is: ");
    g.BFS(0); // Start BFS from A (0)
}

// Run the main function
main();
```

Output
Breadth First Traversal is: A B C D E F 

Depth First Search (DFS):
DFS, Depth First Search, is an edge-based technique. It uses the Stack data structure and performs two stages, first visited vertices are pushed into the stack, and second if there are no vertices then visited vertices are popped. 
Example: 

  Input:
        A
       / \
      B   D
     /   / \
    C   E   F
Output: 

A, B, C, D, E, F

Difference Between BFS and DFS:

|Parameters	|           BFS           |             DFS             |
|:--------------|:------------------------|:----------------------------|
|Stands for	|BFS stands for Breadth First Search.	|DFS stands for Depth First Search.|
|Data Structure	|BFS(Breadth First Search) uses Queue data structure for finding the shortest path.	|DFS(Depth First Search) uses Stack data structure.|
|Definition	|BFS is a traversal approach in which we first walk through all nodes on the same level before moving on to the next level.  	|DFS is also a traversal approach in which the traverse begins at the root node and proceeds through the nodes as far as possible until we reach the node with no unvisited nearby nodes.|
|Conceptual Difference	|BFS builds the tree level by level.|	DFS builds the tree sub-tree by sub-tree.|
|Approach used	|It works on the concept of FIFO (First In First Out).|	It works on the concept of LIFO (Last In First Out).|
|Suitable for	|BFS is more suitable for searching vertices closer to the given source.|DFS is more suitable when there are solutions away from source.|
|Applications	|BFS is used in various applications such as bipartite graphs, shortest paths, etc.|DFS is used in various applications such as acyclic graphs and finding strongly connected components etc.|

Please also see BFS vs DFS for Binary Tree for the differences for a Binary Tree Traversal. 

___

### Detect Cycle in a Directed Graph

Given the root of a Directed graph, The task is to check whether the graph contains a cycle or not. 

Examples:

Input: N = 4, E = 6

Example of graph
Example of graph

Output: Yes
Explanation: The diagram clearly shows a cycle 0 -> 2 -> 0


Input: N = 4, E = 4

Detect Cycle in a Directed Graph 2

Output: No
Explanation: The diagram clearly shows no cycle

Recommended Practice
Detect cycle in a directed graph
Try It!

Detect Cycle in a Directed Graph using DFS:
The problem can be solved based on the following idea:

To find cycle in a directed graph we can use the Depth First Traversal (DFS) technique. It is based on the idea that there is a cycle in a graph only if there is a back edge [i.e., a node points to one of its ancestors in a DFS tree] present in the graph.

To detect a back edge, we need to keep track of the nodes visited till now and the nodes that are in the current recursion stack [i.e., the current path that we are visiting]. If during recursion, we reach a node that is already in the recursion stack, there is a cycle present in the graph.

Note: If the graph is disconnected then get the DFS forest and check for a cycle in individual trees by checking back edges.

Follow the below steps to Implement the idea:

* Create a recursive dfs function that has the following parameters – current vertex, visited array, and recursion stack.

* Mark the current node as visited and also mark the index in the recursion stack.
* Iterate a loop for all the vertices and for each vertex, call the recursive function if it is not yet visited (This step is done to make sure that if there is a forest of graphs, we are checking each forest):

* In each recursion call, Find all the adjacent vertices of the current vertex which are not visited:

* If an adjacent vertex is already marked in the recursion stack then return true.

* Otherwise, call the recursive function for that adjacent vertex.

* While returning from the recursion call, unmark the current node from the recursion stack, to represent that the current node is no longer a part of the path being traced.
* If any of the functions returns true, stop the future function calls and return true as the answer.



Below is the implementation of the above approach:

```javascript
// A JavaScript Program to detect cycle in a graph

let V;
let adj=[];
function Graph(v)
{
    V=v;
    for (let i = 0; i < V; i++)
        adj.push([]);
}

// Function to check if cycle exists
function isCyclicUtil(i,visited,recStack)
{
    // Mark the current node as visited and
    // part of recursion stack
        if (recStack[i])
            return true;
 
        if (visited[i])
            return false;
             
        visited[i] = true;
 
        recStack[i] = true;
        let children = adj[i];
         
        for (let c=0;c< children.length;c++)
            if (isCyclicUtil(children[c], visited, recStack))
                return true;
                 
        recStack[i] = false;
 
        return false;
}

function addEdge(source,dest)
{
    adj [source].push(dest);
}

// Returns true if the graph contains a
// cycle, else false.
function isCyclic()
{
    // Mark all the vertices as not visited and
        // not part of recursion stack
        let visited = new Array(V);
        let recStack = new Array(V);
        for(let i=0;i<V;i++)
        {
            visited[i]=false;
            recStack[i]=false;
        }
        
         
        // Call the recursive helper function to
        // detect cycle in different DFS trees
        for (let i = 0; i < V; i++)
            if (isCyclicUtil(i, visited, recStack))
                return true;
 
        return false;
}

// Driver code
Graph(4);
addEdge(0, 1);
addEdge(0, 2);
addEdge(1, 2);
addEdge(2, 0);
addEdge(2, 3);
addEdge(3, 3);

if(isCyclic())
    console.log("Graph contains cycle");
else
    console.log("Graph doesn't "
                   + "contain cycle");


// This code is contributed by patel2127
```

Output

Graph contains cycle

Time Complexity: O(V + E), the Time Complexity of this method is the same as the time complexity of DFS traversal which is O(V+E).

Auxiliary Space: O(V). To store the visited and recursion stack O(V) space is needed.

In the below article, another O(V + E) method is discussed : 

### Detect Cycle in a directed graph using colors

Last Updated : 30 Jun, 2022

Given a directed graph, check whether the graph contains a cycle or not. Your function should return true if the given graph contains at least one cycle, else return false.

Example: 

Input: n = 4, e = 6 
0 -> 1, 0 -> 2, 1 -> 2, 2 -> 0, 2 -> 3, 3 -> 3 
Output: Yes 
Explanation: 
 

Detect Cycle in a directed graph using colors 1



This diagram clearly shows a cycle 0 -> 2 -> 0.

Input:n = 4, e = 3 
0 -> 1, 0 -> 2, 1 -> 2, 2 -> 3 
Output:No 
Explanation: 
 

Detect Cycle in a directed graph using colors 2
This diagram clearly shows no cycle. 

Solution

Approach: Depth First Traversal can be used to detect cycle in a Graph. DFS for a connected graph produces a tree. There is a cycle in a graph only if there is a back edge present in the graph. A back edge is an edge that is from a node to itself (selfloop) or one of its ancestor in the tree produced by DFS. In the following graph, there are 3 back edges, marked with cross sign. It can be observed that these 3 back edges indicate 3 cycles present in the graph.

Depth First Traversal to detect cycle in a Graph

For a disconnected graph, we get the DFS forest as output. To detect cycle, we can check for cycle in individual trees by checking back edges.

In the previous post, we have discussed a solution that stores visited vertices in a separate array which stores vertices of the current recursion call stack.

In this post, a different solution is discussed. The solution is from CLRS book. The idea is to do DFS of a given graph and while doing traversal, assign one of the below three colours to every vertex. 

WHITE : Vertex is not processed yet. Initially, all vertices are WHITE.

GRAY: Vertex is being processed (DFS for this vertex has started, but not finished which means that all descendants (in DFS tree) of this vertex are not processed yet (or this vertex is in the function call stack)

BLACK : Vertex and all its descendants are processed. While doing DFS, if an edge is encountered from current vertex to a GRAY vertex, then this edge is back edge and hence there is a cycle. 
 
**Algorithm**:  

* Create a recursive function that takes the edge and color array (this can be also kept as a global variable)

* Mark the current node as GREY.

* Traverse all the adjacent nodes and if any node is marked GREY then return true as a loop is bound to exist.

* If any adjacent vertex is WHITE then call the recursive function for that node. If the function returns true. 

* Return true.

* If no adjacent node is grey or has not returned true then mark the current Node as BLACK and return false.


Implementation:  

```javascript
<script>

// A Javascript program to detect cycle in
// an undirected graph using BFS.

// A DFS based approach to find if 
// there is a cycle in a directed graph. 
// This approach strictly follows the 
// algorithm given in CLRS book. 
var WHITE = 0, GRAY = 1, BLACK = 2;

// Graph class represents a directed graph 
// using adjacency list representation 
class Graph 
{
	
	// Constructor 
	constructor(ver)
	{
		this.V = ver;
		this.adjList = Array.from(
			Array(this.V), () => Array(this.V));
	}
}

// Utility function to add an edge 
function addEdge(g, u, v)
{
	
	// Push v to u's list. 
	g.adjList[u].push(v); 
}

// Recursive function to find if there is back edge 
// in DFS subtree tree rooted with 'u' 
function DFSUtil(g, u, color) 
{
	
	// GRAY : This vertex is being processed (DFS 
	// for this vertex has started, but not 
	// ended (or this vertex is in function 
	// call stack) 
	color[u] = GRAY;
	
	// Iterate through all adjacent vertices
	for(var iN of g.adjList[u]) 
	{
		
		// If there is
		if (color[iN] == GRAY)
			return true;
			
		// If v is not processed and there is a back 
		// edge in subtree rooted with v 
		if (color[iN] == WHITE && 
			DFSUtil(g, iN, color) == true)
			return true;
	}
	
	// Mark this vertex as processed 
	color[u] = BLACK;
	return false;
}

// Returns true if there is a cycle in graph
function isCyclic(g)
{
	
	// Initialize color of all vertices as WHITE
	var color = Array(g.V);
	for(var i = 0; i < g.V; i++)
	{
		color[i] = WHITE;
	}
	
	// Do a DFS traversal beginning with all 
	// vertices 
	for(var i = 0; i < g.V; i++) 
	{
		if (color[i] == WHITE)
		{
			if (DFSUtil(g, i, color) == true) 
				return true;
		} 
	}
	return false;
}

// Driver Code

// Create a graph given in the above diagram
var g = new Graph(4);
addEdge(g, 0, 1);
addEdge(g, 0, 2);
addEdge(g, 1, 2);
addEdge(g, 2, 0);
addEdge(g, 2, 3);
addEdge(g, 3, 3);

if (isCyclic(g))
	document.write("Graph contains cycle");
else
	document.write("Graph doesn't contain cycle");
	
// This code is contributed by rrrtnx

</script>
```

Output

Graph contains cycle

Complexity Analysis: 

Time complexity: O(V + E), where V is the number of vertices and E is the number of edges in the graph.

Space Complexity :O(V). 

Since an extra color array is needed of size V.


### Detect Cycle in a Directed Graph using Topological Sorting:
Here we are using Kahn’s algorithm for topological sorting, if it successfully removes all vertices from the graph, it’s a DAG with no cycles. If there are remaining vertices with in-degrees greater than 0, it indicates the presence of at least one cycle in the graph. Hence, if we are not able to get all the vertices in topological sorting then there must be at least one cycle.

Below is the implementation of the above approach:

```javascript
class Graph {
    constructor(V) {
        this.V = V; // number of vertices
        this.adj = new Array(V).fill(null).map(() => []); // adjacency list
    }

    addEdge(v, w) {
        this.adj[v].push(w);
    }

    isCyclic() {
        const inDegree = new Array(this.V).fill(0); // stores in-degree of each vertex
        const q = []; // queue to store vertices with 0 in-degree
        let visited = 0; // count of visited vertices

        // calculate in-degree of each vertex
        for (let u = 0; u < this.V; u++) {
            for (let v of this.adj[u]) {
                inDegree[v]++;
            }
        }

        // enqueue vertices with 0 in-degree
        for (let u = 0; u < this.V; u++) {
            if (inDegree[u] === 0) {
                q.push(u);
            }
        }

        // BFS traversal
        while (q.length > 0) {
            const u = q.shift();
            visited++;

            // reduce in-degree of adjacent vertices
            for (let v of this.adj[u]) {
                inDegree[v]--;
                // if in-degree becomes 0, enqueue the vertex
                if (inDegree[v] === 0) {
                    q.push(v);
                }
            }
        }

        return visited !== this.V; // if not all vertices are visited, there is a cycle
    }
}

// Driver code to test above methods
function main() {
    const g = new Graph(6);
    g.addEdge(0, 1);
    g.addEdge(0, 2);
    g.addEdge(1, 3);
    g.addEdge(4, 1);
    g.addEdge(4, 5);
    g.addEdge(5, 3);

    if (g.isCyclic()) {
        console.log("Graph contains a cycle.");
    } else {
        console.log("Graph does not contain a cycle.");
    }
}

main();
```

Output

Graph does not contain cycle.

Time Complexity: O(V + E), the time complexity of this method is the same as the time complexity of DFS traversal which is O(V+E).

Auxiliary Space: O(V). To store the visited and recursion stack O(V) space is needed.


### Detect cycle in an undirected graph

Last Updated : 19 Jun, 2024

Given an undirected graph, The task is to check if there is a cycle in the given graph.

Examples:

Input: N = 4, E = 4

Input-Undirected-Graph
Output: Yes 
Explanation: The diagram clearly shows a cycle 0 to 2 to 1 to 0

Input: N = 4, E = 3

Input-Undirected-Graph-2
Output: No 
Explanation: There is no cycle in the given graph.

Recommended Practice
Detect cycle in an undirected graph
Try It!
Find cycle in Undirected Graph using DFS:
Use DFS from every unvisited node. Depth First Traversal can be used to detect a cycle in a Graph. There is a cycle in a graph only if there is a back edge present in the graph. A back edge is an edge that is indirectly joining a node to itself (self-loop) or one of its ancestors in the tree produced by DFS. 

To find the back edge to any of its ancestors keep a visited array and if there is a back edge to any visited node then there is a loop and return true.

**Follow the below steps to implement the above approach**:

* Iterate over all the nodes of the graph and Keep a visited array visited[] to track the visited nodes.
* Run a Depth First Traversal on the given subgraph connected to the current node and pass the parent of the current node. In each recursive 
* Set visited[root] as 1.
* Iterate over all adjacent nodes of the current node in the adjacency list 
* If it is not visited then run DFS on that node and return true if it returns true.
* Else if the adjacent node is visited and not the parent of the current node then return true.
* Return false.


```javascript
class Graph{

    constructor(vertices){
        
        // No. of vertices
        this.V = vertices;
        
        // Default dictionary to store graph
        this.graph = new Array(vertices);
        for(let i = 0; i < vertices; i++){
            this.graph[i] = new Array();
        }
    }
        

    // Function to add an edge to graph
    addEdge(v, w){
        
        // Add w to v_s list
        this.graph[v].push(w);

        // Add v to w_s list
        this.graph[w].push(v);      
    }



    // A recursive function that uses
    // visited[] and parent to detect
    // cycle in subgraph reachable from vertex v.
    isCyclicUtil(v, visited, parent){
 
        // Mark the current node as visited
        visited[v] = true;

        // Recur for all the vertices
        // adjacent to this vertex
        for(let i = 0; i < this.graph[v].length; i++){

            // If the node is not
            // visited then recurse on it
            if(visited[this.graph[v][i]] == false){
                if(this.isCyclicUtil(this.graph[v][i], visited, v) == true){
                    return true;
                }
            }
            // If an adjacent vertex is
            // visited and not parent
            // of current vertex,
            // then there is a cycle
            else if(parent != this.graph[v][i]){
                return true;
            }
        }
        return false;
    }



    // Returns true if the graph
    // contains a cycle, else false.
    isCyclic(){

        // Mark all the vertices
        // as not visited
        let visited = new Array(this.V).fill(false);

        // Call the recursive helper
        // function to detect cycle in different
        // DFS trees
        for(let i = 0; i < this.V; i++){
            // Don't recur for u if it
            // is already visited
            if(visited[i] == false){
                if(this.isCyclicUtil(i, visited, -1) == true){
                    return true;
                }
            }
                
        }

        return false;
    }

}

// Create a graph given in the above diagram
let g = new Graph(5);
g.addEdge(1, 0);
g.addEdge(1, 2);
g.addEdge(2, 0);
g.addEdge(0, 3);
g.addEdge(3, 4);

if (g.isCyclic() == true){
    console.log("Graph contains cycle");
} 
else{
    console.log("Graph doesn't contain cycle ");
}

let g1 = new Graph(3);
g1.addEdge(0, 1);
g1.addEdge(1, 2);


if(g1.isCyclic() == true){
    console.log("Graph contains cycle");
}   
else{
    console.log("Graph doesn't contain cycle "); 
}
    
```

Output

Graph contains cycle

Graph doesn't contain cycle

Time Complexity: O(V+E), The program does a simple DFS Traversal of the graph which is represented using an adjacency list. So the time complexity is O(V+E).

Auxiliary Space: O(V), To store the visited array O(V) space is required.

### Detect a negative cycle in a Graph | (Bellman Ford)

Last Updated : 04 Sep, 2023

Given a directed weighted graph, the task is to find whether the given graph contains any negative-weight cycle or not.

Note: A negative-weight cycle is a cycle in a graph whose edges sum to a negative value.

**Algorithm to Find Negative Cycle in a Directed Weighted Graph Using Bellman-Ford**

* Initialize distance array dist[] for each vertex ‘v‘ as dist[v] = INFINITY.
* Assume any vertex (let’s say ‘0’) as source and assign dist = 0.
* Relax all the edges(u,v,weight) N-1 times as per the below condition:
	* `dist[v] = minimum(dist[v], distance[u] + weight)`
* Now, Relax all the edges one more time i.e. the Nth time and based on the below two cases we can detect the negative cycle:
	* Case 1 (Negative cycle exists): For any edge(u, v, weight), if dist[u] + weight < dist[v]
	* Case 2 (No Negative cycle) : case 1 fails for all the edges.


Working of Bellman-Ford Algorithm to Detect the Negative cycle in the graph:

Let’s suppose we have a graph which is given below and we want to find whether there exists a negative cycle or not using Bellman-Ford.

Bellman-Ford-To-Detect-A-Negative-Cycle-In-A-Graph
Initial Graph

Step-1: Initialize a distance array Dist[] to store the shortest distance for each vertex from the source vertex. Initially distance of source will be 0 and Distance of other vertices will be INFINITY.

file
Initialize a distance array

Step 2: Start relaxing the edges, during 1st Relaxation:

Current Distance of B > (Distance of A) + (Weight of A to B) i.e. Infinity > 0 + 5
Therefore, Dist[B] = 5
file
1st Relaxation

Step 3: During 2nd Relaxation:

Current Distance of D > (Distance of B) + (Weight of B to D) i.e. Infinity > 5 + 2
Dist[D] = 7
Current Distance of C > (Distance of B) + (Weight of B to C) i.e. Infinity > 5 + 1
Dist[C] = 6
file
2nd Relaxation

Step 4: During 3rd Relaxation:


Current Distance of F > (Distance of D ) + (Weight of D to F) i.e. Infinity > 7 + 2
Dist[F] = 9
Current Distance of E > (Distance of C ) + (Weight of C to E) i.e. Infinity > 6 + 1
Dist[E] = 7
file
3rd Relaxation

Step 5: During 4th Relaxation:

Current Distance of D > (Distance of E) + (Weight of E to D) i.e. 7 > 7 + (-1)
Dist[D] = 6
Current Distance of E > (Distance of F ) + (Weight of F to E) i.e. 7 > 9 + (-3)
Dist[E] = 6
file
4th Relaxation

Step 6: During 5th Relaxation:

Current Distance of F > (Distance of D) + (Weight of D to F) i.e. 9 > 6 + 2
Dist[F] = 8
Current Distance of D > (Distance of E ) + (Weight of E to D) i.e. 6 > 6 + (-1)
Dist[E] = 5
Since the graph h 6 vertices, So during the 5th relaxation the shortest distance for all the vertices should have been calculated.
file
5th Relaxation

Step 7: Now the final relaxation i.e. the 6th relaxation should indicate the presence of negative cycle if there is any changes in the distance array of 5th relaxation.

During the 6th relaxation, following changes can be seen:

Current Distance of E > (Distance of F) + (Weight of F to E) i.e. 6 > 8 + (-3)
Dist[E]=5
Current Distance of F > (Distance of D ) + (Weight of D to F) i.e. 8 > 5 + 2
Dist[F]=7
Since we observer changes in the Distance array Hence ,we can conclude the presence of a negative cycle in the graph.

file
6th Relaxation

Result: A negative cycle (D->F->E) exists in the graph.

```javascript

<script>
// A Javascript program for Bellman-Ford's single source
// shortest path algorithm.
	
	// A structure to represent a weighted
	// edge in graph
	class Edge
	{
		constructor()
		{
			let src, dest, weight;
		}
	}
	
	// A structure to represent a connected,
	// directed and weighted graph
	class Graph
	{
		constructor()
		{
			// V-> Number of vertices,
			// E-> Number of edges
			let V, E;
			
			// Graph is represented as
			// an array of edges.
			let edge=[];
		}
	}
	
	// Creates a graph with V vertices and E edges
	function createGraph(V,E)
	{
		let graph = new Graph();
		graph.V = V;
		graph.E = E;
		graph.edge = new Array(graph.E);

	for(let i = 0; i < graph.E; i++)
	{
		graph.edge[i] = new Edge();
	}

	return graph;
	}

// The main function that finds shortest distances
// from src to all other vertices using Bellman-
// Ford algorithm. The function also detects
// negative weight cycle
function isNegCycleBellmanFord(graph,src,dist)
{
	let V = graph.V;
	let E = graph.E;
	
	// Step 1: Initialize distances from src
	// to all other vertices as INFINITE
	for(let i = 0; i < V; i++)
		dist[i] = Number.MAX_VALUE;
		
	dist[src] = 0;
	
	// Step 2: Relax all edges |V| - 1 times.
	// A simple shortest path from src to any
	// other vertex can have at-most |V| - 1
	// edges
	for(let i = 1; i <= V - 1; i++)
	{
		for(let j = 0; j < E; j++)
		{
			let u = graph.edge[j].src;
			let v = graph.edge[j].dest;
			let weight = graph.edge[j].weight;
			
			if (dist[u] != Number.MAX_VALUE &&
				dist[u] + weight < dist[v])
				dist[v] = dist[u] + weight;
		}
	}
	
	// Step 3: check for negative-weight cycles.
	// The above step guarantees shortest distances
	// if graph doesn't contain negative weight cycle.
	// If we get a shorter path, then there
	// is a cycle.
	for(let i = 0; i < E; i++)
	{
		let u = graph.edge[i].src;
		let v = graph.edge[i].dest;
		let weight = graph.edge[i].weight;
		
		if (dist[u] != Number.MAX_VALUE &&
			dist[u] + weight < dist[v])
			return true;
	}
	
	return false;
}

// Returns true if given graph has negative weight
// cycle.
function isNegCycleDisconnected(graph)
{
	let V = graph.V;
	
	// To keep track of visited vertices
	// to avoid recomputations.
	let visited = new Array(V);
	for(let i=0;i<V;i++)
	{
		visited[i]=false;
	}
	
	// This array is filled by Bellman-Ford
	let dist = new Array(V);

	// Call Bellman-Ford for all those vertices
	// that are not visited
	for(let i = 0; i < V; i++)
	{
		if (visited[i] == false)
		{
			
			// If cycle found
			if (isNegCycleBellmanFord(graph, i, dist))
				return true;
	
			// Mark all vertices that are visited
			// in above call.
			for(let j = 0; j < V; j++)
				if (dist[j] != Number.MAX_VALUE)
					visited[j] = true;
		}
	}
	return false;
}

// Driver Code

let V = 5, E = 8;
let graph = createGraph(V, E);

// Add edge 0-1 (or A-B in above figure)
graph.edge[0].src = 0;
graph.edge[0].dest = 1;
graph.edge[0].weight = -1;

// Add edge 0-2 (or A-C in above figure)
graph.edge[1].src = 0;
graph.edge[1].dest = 2;
graph.edge[1].weight = 4;

// Add edge 1-2 (or B-C in above figure)
graph.edge[2].src = 1;
graph.edge[2].dest = 2;
graph.edge[2].weight = 3;

// Add edge 1-3 (or B-D in above figure)
graph.edge[3].src = 1;
graph.edge[3].dest = 3;
graph.edge[3].weight = 2;

// Add edge 1-4 (or A-E in above figure)
graph.edge[4].src = 1;
graph.edge[4].dest = 4;
graph.edge[4].weight = 2;

// Add edge 3-2 (or D-C in above figure)
graph.edge[5].src = 3;
graph.edge[5].dest = 2;
graph.edge[5].weight = 5;

// Add edge 3-1 (or D-B in above figure)
graph.edge[6].src = 3;
graph.edge[6].dest = 1;
graph.edge[6].weight = 1;

// Add edge 4-3 (or E-D in above figure)
graph.edge[7].src = 4;
graph.edge[7].dest = 3;
graph.edge[7].weight = -3;

if (isNegCycleDisconnected(graph))
	document.write("Yes");
else
	document.write("No");
	

// This code is contributed by patel2127
</script>

```

Output

No

Time Complexity: O(V*E), , where V and E are the number of vertices in the graph and edges respectively.

Auxiliary Space: O(V), where V is the number of vertices in the graph.


### Cycles of length n in an undirected and connected graph

Last Updated : 27 Jan, 2023

Given an undirected and connected graph and a number n, count total number of cycles of length n in the graph. A cycle of length n simply means that the cycle contains n vertices and n edges. And we have to count all such cycles that exist. 

Example : 

Input :  n = 4

Output : Total cycles = 3
Explanation : Following 3 unique cycles 
   0 -> 1 -> 2 -> 3 -> 0
   0 -> 1 -> 4 -> 3 -> 0
   1 -> 2 -> 3 -> 4 -> 1
Note* : There are more cycles but
these 3 are unique as 0 -> 3 -> 2 -> 1
-> 0 and 0 -> 1 -> 2 -> 3 -> 0 are 
same cycles and hence will be counted as 1.


To solve this Problem, DFS(Depth First Search) can be effectively used. Using DFS we find every possible path of length (n-1) for a particular source (or starting point). Then we check if this path ends with the vertex it started with, if yes then we count this as the cycle of length n. Notice that we looked for path of length (n-1) because the nth edge will be the closing edge of cycle.

Every possible path of length (n-1) can be searched using only V – (n – 1) vertices (where V is the total number of vertices). 
For above example, all the cycles of length 4 can be searched using only 5-(4-1) = 2 vertices. The reason behind this is quite simple, because we search for all possible path of length (n-1) = 3 using these 2 vertices which include the remaining 3 vertices. So, these 2 vertices cover the cycles of remaining 3 vertices as well, and using only 3 vertices we can’t form a cycle of length 4 anyways. 

One more thing to notice is that, every vertex finds 2 duplicate cycles for every cycle that it forms. For above example 0th vertex finds two duplicate cycle namely 0 -> 3 -> 2 -> 1 -> 0 and 0 -> 1 -> 2 -> 3 -> 0. Hence the total count must be divided by 2 because every cycle is counted twice.

<script>

// JavaScript program to calculate cycles of
// length n in a given graph

// Number of vertices
var V = 5;
var count = 0;

function DFS(graph, marked, n, vert, start) 
{
	
	// mark the vertex vert as visited
	marked[vert] = true;
	
	// if the path of length (n-1) is found
	if (n == 0) 
	{
		
		// mark vert as un-visited to 
		// make it usable again
		marked[vert] = false;
		
		// Check if vertex vert end 
		// with vertex start
		if (graph[vert][start] == 1)
		{
			count++;
			return;
		} 
		else
			return;
	}
	
	// For searching every possible 
	// path of length (n-1)
	for (var i = 0; i < V; i++)
		if (!marked[i] && graph[vert][i] == 1)
		
			// DFS for searching path by
			// decreasing length by 1
			DFS(graph, marked, n - 1, i, start);
	
	// marking vert as unvisited to make it
	// usable again
	marked[vert] = false;
}

// Count cycles of length N in an 
// undirected and connected graph.
function countCycles(graph, n) 
{
	
	// all vertex are marked un-visited
	// initially.
	var marked = Array(V).fill(false);
	
	// Searching for cycle by using 
	// v-n+1 vertices
	for (var i = 0; i < V - (n - 1); i++) 
	{
		DFS(graph, marked, n - 1, i, i);
		
		// ith vertex is marked as visited
		// and will not be visited again
		marked[i] = true;
	}
	
	return parseInt(count / 2); 
}

// Driver code
var graph = [[0, 1, 0, 1, 0],
				[1, 0, 1, 0, 1],
				[0, 1, 0, 1, 0],
				[1, 0, 1, 0, 1],
				[0, 1, 0, 1, 0]];

var n = 4;

document.write("Total cycles of length "+
				n + " are "+ 
				countCycles(graph, n));

</script>


Output
Total cycles of length 4 are 3
Time Complexity: O(V*V)
Space Complexity: O(V)

Detecting negative cycle using Floyd Warshall
Last Updated : 13 Oct, 2023
We are given a directed graph. We need compute whether the graph has negative cycle or not. A negative cycle is one in which the overall sum of the cycle comes negative.

Negative weights are found in various applications of graphs. For example, instead of paying cost for a path, we may get some advantage if we follow the path.

Examples: 



Input : 4 4
        0 1 1
        1 2 -1
        2 3 -1
        3 0 -1

Output : Yes
The graph contains a negative cycle.

We have discussed Bellman Ford Algorithm based solution for this problem.
In this post, Floyd Warshall Algorithm based solution is discussed that works for both connected and disconnected graphs.
Distance of any node from itself is always zero. But in some cases, as in this example, when we traverse further from 4 to 1, the distance comes out to be -2, i.e. distance of 1 from 1 will become -2. This is our catch, we just have to check the nodes distance from itself and if it comes out to be negative, we will detect the required negative cycle.

Implementation:

<script>

// JavaScript Program to check if there
// is a negative weight cycle
// using Floyd Warshall Algorithm
// Number of vertices in the graph
var V = 4;

/* Define Infinite as a large enough value. This 
value will be used for vertices not connected 
to each other */
var INF = 99999;

// Returns true if graph has negative weight cycle
// else false.
function negCyclefloydWarshall(graph)
{
	
	/* dist[][] will be the output matrix that will 
	finally have the shortest 
	distances between every pair of vertices */
	var dist = Array.from(Array(V), ()=>Array(V));
	var i, j, k;

	/* Initialize the solution matrix same as input
	graph matrix. Or we can say the initial values 
	of shortest distances are based on shortest 
	paths considering no intermediate vertex. */
	for (i = 0; i < V; i++)
		for (j = 0; j < V; j++)
			dist[i][j] = graph[i][j];

	/* Add all vertices one by one to the set of 
	intermediate vertices.
	---> Before start of a iteration, we have shortest
		distances between all pairs of vertices such 
		that the shortest distances consider only the
		vertices in set {0, 1, 2, .. k-1} as intermediate 
		vertices.
	----> After the end of a iteration, vertex no. k is 
		added to the set of intermediate vertices and 
		the set becomes {0, 1, 2, .. k} */
	for (k = 0; k < V; k++)
	{
		
		// Pick all vertices as source one by one
		for (i = 0; i < V; i++)
		{
			
			// Pick all vertices as destination for the
			// above picked source
			for (j = 0; j < V; j++)
			{
				
				// If vertex k is on the shortest path from
				// i to j, then update the value of dist[i][j]
				if (dist[i][k] + dist[k][j] < dist[i][j])
						dist[i][j] = dist[i][k] + dist[k][j];
			}
		}
	}

	// If distance of any vertex from itself
	// becomes negative, then there is a negative
	// weight cycle.
	for (i = 0; i < V; i++)
		if (dist[i][i] < 0)
			return true;
	return false; 
}
	
// Driver code

/* Let us create the following weighted graph
			1
	(0)----------->(1)
	/|\		 |
	 |		 |
-1       |		 | -1
	 |   	        \|/
	(3)<-----------(2)
	-1	 */
	
var graph = [ [0, 1, INF, INF],
				[INF, 0, -1, INF],
				[INF, INF, 0, -1],
				[-1, INF, INF, 0]];

if (negCyclefloydWarshall(graph))
	document.write("Yes");
else
	document.write("No"); 


</script>


Output
Yes
The time complexity of the Floyd Warshall algorithm is O(V^3) where V is the number of vertices in the graph. This is because the algorithm uses a nested loop structure, where the outermost loop runs V times, the middle loop runs V times and the innermost loop also runs V times. Therefore, the total number of iterations is V * V * V which results in O(V^3) time complexity.

The space complexity of the Floyd Warshall algorithm is O(V^2) where V is the number of vertices in the graph. This is because the algorithm uses a 2D array of size V x V to store the shortest distances between every pair of vertices. Therefore, the total space required is V * V which results in O(V^2) space complexity.

Clone a Directed Acyclic Graph
Last Updated : 09 Mar, 2023
A directed acyclic graph (DAG) is a graph which doesn’t contain a cycle and has directed edges. We are given a DAG, we need to clone it, i.e., create another graph that has copy of its vertices and edges connecting them.

Examples:  

Input :
 
0 - - - > 1 - - - -> 4
|        /  \        ^   
|       /    \       |  
|      /      \      |
|     /        \     |  
|    /          \    |
|   /            \   |
v  v              v  |
2 - - - - - - - - -> 3


Output : Printing the output of the cloned graph gives: 
0-1
1-2
2-3
3-4
1-3
1-4
0-2
To clone a DAG without storing the graph itself within a hash (or dictionary in Python). To clone, it we basically do a depth-first traversal of the nodes, taking original node’s value and initializing new neighboring nodes with the same value, recursively doing, till the original graph is fully traversed. Below is the recursive approach to cloning a DAG (in Python). We make use of dynamic lists in Python, append operation to this list happens in constant time, hence, fast and efficient initialization of the graph.

Abordagem:

1. Initialize an empty hash map to keep track of the visited nodes and their clones.
2. Perform a DFS traversal of the original graph.
3. For each visited node, create a clone of the node and add it to the hash map.
4. For each outgoing edge of the visited node, check if the destination node is already in the hash map. If it is, add the corresponding clone to the clone of the visited node. If it is not, perform a DFS on the destination node and repeat the previous steps.
5. Once the DFS traversal is complete, return the clone of the starting node.

// Javascript program to clone a directed acyclic graph.

	// Class to create a new graph node
	class Node {
		constructor(key) {
		// key is the value of the node
		// adj will be holding a dynamic
		// list of all Node type neighboring
		// nodes
		this.key = key;
		this.adj = [];
		}
	}

	// Function to print a graph,
	// depth-wise, recursively
	function printGraph(startNode, visited) {
		// Visit only those nodes who have any
		// neighboring nodes to be traversed

		if (startNode.adj.length != 0) {
		// Loop through the neighboring nodes
		// of this node. If source node not already
		// visited, print edge from source to
		// neighboring nodes. After visiting all
		// neighbors of source node, mark its visited
		// flag to true
		for (i in startNode.adj) {
			if (!visited[startNode.key]) {
			console.log(
				"edge " +
				startNode +
				"-" +
				startNode.adj[i] +
				":" +
				startNode.key +
				"-" +
				startNode.adj[i].key
			);

			if (!visited[i.key]) {
				printGraph(startNode.adj[i], visited);
				visited[i.key] = true;
			}
			}
		}
		}
	}

	// Function to clone a graph. To do this, we
	// start reading the original graph depth-wise,
	// recursively. If we encounter an unvisited
	// node in original graph, we initialize a
	// new instance of Node for cloned graph with
	// key of original node
	function cloneGraph(oldSource, newSource, visited) {
		clone = null;

		if (!visited[oldSource.key] && !(oldSource.adj.length == 0)) {
		for (let old in oldSource.adj) {
			// Below check is for backtracking, so new
			// nodes don't get initialized everytime
			if (
			clone == null ||
			(clone != null && clone.key != oldSource.adj[old].key)
			)
			clone = new Node(oldSource.adj[old].key);

			newSource.adj.push(clone);
			cloneGraph(oldSource.adj[old], clone, visited);

			// Once, all neighbors for that particular node
			// are created in cloned graph, code backtracks
			// and exits from that node, mark the node as
			// visited in original graph, and traverse the
			// next unvisited
			visited[oldSource.adj[old].key] = true;
		}
		}
		return newSource;
	}

	// Driver Code

	n0 = new Node(0);
	n1 = new Node(1);
	n2 = new Node(2);
	n3 = new Node(3);
	n4 = new Node(4);

	n0.adj.push(n1);
	n0.adj.push(n2);
	n1.adj.push(n2);
	n1.adj.push(n3);
	n1.adj.push(n4);
	n2.adj.push(n3);
	n3.adj.push(n4);

	// Flag to check if a node is already visited.
	// Stops indefinite looping during recursion

	visited = [false, false, false, false, false];
	console.log("Graph Before Cloning:");
	printGraph(n0, visited);
	visited = [false, false, false, false, false];

	console.log("Graph Before Starts:");
	clonedGraphHead = cloneGraph(n0, new Node(n0.key), visited);
	console.log("Cloning Process Completes.");

	visited = [false, false, false, false, false];
	console.log("Graph After Cloning:");
	printGraph(clonedGraphHead, visited);



Output
Graph Before Cloning:-
edge 0x1017e70-0x1017ea0:0-1
edge 0x1017ea0-0x1017ed0:1-2
edge 0x1017ed0-0x1017f00:2-3
edge 0x1017f00-0x1017f30:3-4
edge 0x1017ea0-0x1017f00:1-3
edge 0x1017ea0-0x1017f30:1-4
edge 0x1017e70-0x1017ed0:0-2

Graph Before Starts:-
Cloning Process Completes.

Graph After Cloning:-
edge 0x1019020-0x1019050:0-1
edge 0x1019050-0x10190a0:1-2
edge 0x10190a0-0x10190f0:2-3
edge 0x10190f0-0x1019140:3-4
edge 0x1019050-0x1019190:1-3
edge 0x1019050-0x10191e0:1-4
edge 0x1019020-0x1019240:0-2
Creating the DAG by appending adjacent edges to the vertex happens in O(1) time. Cloning of the graph takes O(E+V) time. 

Time Complexity : O(V+E)
Space Complexity : O(V+E)



Union By Rank and Path Compression in Union-Find Algorithm

<script>

// Naive implementation of find
function find(parent, i)
{
	if (parent[i] == -1)
		return i;
		
	return find(parent, parent[i]);
}

// Naive implementation of union()
function Union(parent, x, y)
{
	let xset = find(parent, x);
	let yset = find(parent, y);
	parent[xset] = yset;
}

<script>


The above union() and find() are naive and the worst case time complexity is linear. The trees created to represent subsets can be skewed and can become like a linked list. Following is an example worst case scenario. 

Let there be 4 elements 0, 1, 2, 3

Initially, all elements are single element subsets.
0 1 2 3 

Do Union(0, 1)
   1   2   3  
  /
 0

Do Union(1, 2)
     2   3   
    /
   1
 /
0

Do Union(2, 3)
         3    
        /
      2
     /
   1
 /
0
The above operations can be optimized to O(Log n) in the worst case. The idea is to always attach a smaller depth tree under the root of the deeper tree. This technique is called union by rank. The term rank is preferred instead of height because if the path compression technique (we have discussed it below) is used, then the rank is not always equal to height. Also, the size (in place of height) of trees can also be used as rank. Using size as rank also yields worst-case time complexity as O(Logn).

Let us see the above example with union by rank
Initially, all elements are single element subsets.
0 1 2 3 

Do Union(0, 1)
   1   2   3  
  /
 0

Do Union(1, 2)
   1    3
 /  \
0    2

Do Union(2, 3)
    1    
 /  |  \
0   2   3
The second optimization to naive method is Path Compression. The idea is to flatten the tree when find() is called. When find() is called for an element x, root of the tree is returned. The find() operation traverses up from x to find root. The idea of path compression is to make the found root as parent of x so that we don’t have to traverse all intermediate nodes again. If x is root of a subtree, then path (to root) from all nodes under x also compresses.


Let the subset {0, 1, .. 9} be represented as below and find() is called
for element 3.
             9
         /   |   \  
        4    5    6
       /         /  \
      0         7    8
     /        
    3
   / \         
  1   2
When find() is called for 3, we traverse up and find 9 as representative
of this subset. With path compression, we also make 3 and 0 as the child of 9 so 
that when find() is called next time for 0, 1, 2 or 3, the path to root is reduced.

        --------9-------
      /   /    /  \      \
     0   4    5    6       3 
                  /  \    /  \
                 7    8   1   2
The two techniques -path compression with the union by rank/size, the time complexity will reach nearly constant time. It turns out, that the final amortized time complexity is O(α(n)), where α(n) is the inverse Ackermann function, which grows very steadily (it does not even exceed for n<10600  approximately).

Following is union by rank and path compression-based implementation to find a cycle in a graph. 


<script>
// A union by rank and path compression
// based program to detect cycle in a graph

let V, E;
let edge;

function Graph(nV,nE)
{
	V = nV;
		E = nE;
		edge = new Array(E);
		for (let i = 0; i < E; i++)
		{
			edge[i] = new Edge();
		}
}

// class to represent edge
class Edge
{
	constructor()
	{
		this.src=0;
		this.dest=0;
	}
}

// class to represent Subset
class subset
{
	constructor()
	{
		this.parent=0;
		this.rank=0;
	}
}

// A utility function to find
	// set of an element i (uses
	// path compression technique)
function find(subsets,i)
{
	if (subsets[i].parent != i)
			subsets[i].parent
				= find(subsets, subsets[i].parent);
		return subsets[i].parent;
}

// A function that does union
	// of two sets of x and y
	// (uses union by rank)
function Union(subsets,x,y)
{
	let xroot = find(subsets, x);
		let yroot = find(subsets, y);

		if (subsets[xroot].rank < subsets[yroot].rank)
			subsets[xroot].parent = yroot;
		else if (subsets[yroot].rank < subsets[xroot].rank)
			subsets[yroot].parent = xroot;
		else {
			subsets[xroot].parent = yroot;
			subsets[yroot].rank++;
		}
}

// The main function to check whether
	// a given graph contains cycle or not
function isCycle()
{
	

		let subsets = new Array(V);
		for (let v = 0; v < V; v++) {

			subsets[v] = new subset();
			subsets[v].parent = v;
			subsets[v].rank = 0;
		}

		for (let e = 0; e < E; e++) {
			let x = find(subsets, edge[e].src);
			let y = find(subsets, edge[e].dest);
			if (x == y)
				return 1;
			Union(subsets, x, y);
		}
		return 0;
}

// Driver Code
/* Let us create the following graph
			0
			| \
			| \
			1-----2 */

		V = 3, E = 3;
		Graph(V, E);

		// add edge 0-1
		edge[0].src = 0;
		edge[0].dest = 1;

		// add edge 1-2
		edge[1].src = 1;
		edge[1].dest = 2;

		// add edge 0-2
		edge[2].src = 0;
		edge[2].dest = 2;

		if (isCycle() == 1)
			document.write("Graph contains cycle");
		else
			document.write(
				"Graph doesn't contain cycle");


// This code is contributed by avanitrachhadiya2155
</script>


Output
Graph contains cycle
Time complexity: O(ElogV) where E is the number of edges in the graph and V is the number of vertices. 

Space complexity: O(V), where V is the number of vertices. This is because we are using an array of subsets to store the representative elements of each vertex, and the size of this array is proportional to the number of vertices.



Introduction to Disjoint Set (Union-Find Algorithm)

What is a Disjoint set data structure?
Two sets are called disjoint sets if they don’t have any element in common, the intersection of sets is a null set.

A data structure that stores non overlapping or disjoint subset of elements is called disjoint set data structure. The disjoint set data structure supports following operations:

Adding new sets to the disjoint set.
Merging disjoint sets to a single disjoint set using Union operation.
Finding representative of a disjoint set using Find operation.
Check if two sets are disjoint or not. 
Consider a situation with a number of persons and the following tasks to be performed on them:

Add a new friendship relation, i.e. a person x becomes the friend of another person y i.e adding new element to a set.
Find whether individual x is a friend of individual y (direct or indirect friend)

Exemplo:

We are given 10 individuals say, a, b, c, d, e, f, g, h, i, j

Following are relationships to be added:
a <-> b  
b <-> d
c <-> f
c <-> i
j <-> e
g <-> j

Given queries like whether a is a friend of d or not. We basically need to create following 4 groups and maintain a quickly accessible connection among group items:
G1 = {a, b, d}
G2 = {c, f, i}
G3 = {e, g, j}
G4 = {h}

Find whether x and y belong to the same group or not, i.e. to find if x and y are direct/indirect friends.
Partitioning the individuals into different sets according to the groups in which they fall. This method is known as a Disjoint set Union which maintains a collection of Disjoint sets and each set is represented by one of its members.

To answer the above question two key points to be considered are:

How to Resolve sets? Initially, all elements belong to different sets. After working on the given relations, we select a member as a representative. There can be many ways to select a representative, a simple one is to select with the biggest index.
Check if 2 persons are in the same group? If representatives of two individuals are the same, then they’ll become friends.
Data Structures used are: 
Array: An array of integers is called Parent[]. If we are dealing with N items, i’th element of the array represents the i’th item. More precisely, the i’th element of the Parent[] array is the parent of the i’th item. These relationships create one or more virtual trees.

Tree: It is a Disjoint set. If two elements are in the same tree, then they are in the same Disjoint set. The root node (or the topmost node) of each tree is called the representative of the set. There is always a single unique representative of each set. A simple rule to identify a representative is if ‘i’ is the representative of a set, then Parent[i] = i. If i is not the representative of his set, then it can be found by traveling up the tree until we find the representative.

Operations on Disjoint Set Data Structures:
Find
Union
1. Find:
Can be implemented by recursively traversing the parent array until we hit a node that is the parent of itself.

<script> 
// Finds the representative of the set 
// that i is an element of 

function find(i) 
{ 

	// If i is the parent of itself 
	if (parent[i] == i) { 

		// Then i is the representative of 
		// this set 
		return i; 
	} 
	else { 

		// Else if i is not the parent of 
		// itself, then i is not the 
		// representative of his set. So we 
		// recursively call Find on its parent 
		return find(parent[i]); 
	} 
} 
// The code is contributed by Nidhi goel 
</script>


Time complexity: This approach is inefficient and can take O(n) time in worst case.

2. Union: 
It takes two elements as input and finds the representatives of their sets using the Find operation, and finally puts either one of the trees (representing the set) under the root node of the other tree.

// JavaScript code for the approach 

// Unites the set that includes i 
// and the set that includes j 
function union(parent, rank, i, j) 
{ 

// Find the representatives 
// (or the root nodes) for the set 
// that includes i 
let irep = find(parent, i); 

// And do the same for the set 
// that includes j 
let jrep = find(parent, j); 

// Make the parent of i’s representative 
// be j’s representative effectively 
// moving all of i’s set into j’s set) 

parent[irep] = jrep; 
} 


Time complexity: This approach is inefficient and could lead to tree of length O(n) in worst case.

Optimizations (Union by Rank/Size and Path Compression):
The efficiency depends heavily on which tree get attached to the other. There are 2 ways in which it can be done. First is Union by Rank, which considers height of the tree as the factor and Second is Union by Size, which considers size of the tree as the factor while attaching one tree to the other . This method along with Path Compression gives complexity of nearly constant time.

Path Compression (Modifications to Find()):
It speeds up the data structure by compressing the height of the trees. It can be achieved by inserting a small caching mechanism into the Find operation. Take a look at the code for more details:


// Finds the representative of the set that i 
// is an element of. 


function find(i) 
{ 

	// If i is the parent of itself 
	if (Parent[i] == i) { 

		// Then i is the representative 
		return i; 
	} 
	else { 

		// Recursively find the representative. 
		let result = find(Parent[i]); 

		// We cache the result by moving i’s node 
		// directly under the representative of this 
		// set 
		Parent[i] = result; 
		
		// And then we return the result 
		return result; 
	} 
} 

// The code is contributed by Arushi Jindal.


Time Complexity: O(log n) on average per call.

Union by Rank:
First of all, we need a new array of integers called rank[]. The size of this array is the same as the parent array Parent[]. If i is a representative of a set, rank[i] is the height of the tree representing the set. 
Now recall that in the Union operation, it doesn’t matter which of the two trees is moved under the other. Now what we want to do is minimize the height of the resulting tree. If we are uniting two trees (or sets), let’s call them left and right, then it all depends on the rank of left and the rank of right. 

If the rank of left is less than the rank of right, then it’s best to move left under right, because that won’t change the rank of right (while moving right under left would increase the height). In the same way, if the rank of right is less than the rank of left, then we should move right under left.
If the ranks are equal, it doesn’t matter which tree goes under the other, but the rank of the result will always be one greater than the rank of the trees.


// JavaScript Program for the above approach 
unionbyrank(i, j) { 
let irep = this.find(i); // Find representative of set including i 
let jrep = this.find(j); // Find representative of set including j 

if (irep === jrep) { 
return; // Elements are already in the same set 
} 

let irank = this.rank[irep]; // Rank of set including i 
let jrank = this.rank[jrep]; // Rank of set including j 

if (irank < jrank) { 
this.parent[irep] = jrep; // Make j's representative parent of i's representative 
} else if (jrank < irank) { 
this.parent[jrep] = irep; // Make i's representative parent of j's representative 
} else { 
this.parent[irep] = jrep; // Make j's representative parent of i's representative 
this.rank[jrep]++;	 // Increment the rank of the resulting set 
}


Union by Size:
Again, we need a new array of integers called size[]. The size of this array is the same as the parent array Parent[]. If i is a representative of a set, size[i] is the number of the elements in the tree representing the set. 
Now we are uniting two trees (or sets), let’s call them left and right, then in this case it all depends on the size of left and the size of right tree (or set).

If the size of left is less than the size of right, then it’s best to move left under right and increase size of right by size of left. In the same way, if the size of right is less than the size of left, then we should move right under left. and increase size of left by size of right.
If the sizes are equal, it doesn’t matter which tree goes under the other.

unionbysize(i, j) { 
		let irep = this.find(i); // Find the representative of the set containing i. 
		let jrep = this.find(j); // Find the representative of the set containing j. 

		if (irep === jrep) { 
			return; // Elements are already in the same set. 
		} 

		let isize = this.size[irep]; // Size of the set including i. 
		let jsize = this.size[jrep]; // Size of the set including j. 

		if (isize < jsize) { 
			// If i's size is less than j's size, make i's representative 
			// a child of j's representative. 
			this.parent[irep] = jrep; 
			this.size[jrep] += this.size[irep]; // Increment j's size by i's size. 
		} else { 
			// If j's size is less than or equal to i's size, make j's representative 
			// a child of i's representative. 
			this.parent[jrep] = irep; 
			this.size[irep] += this.size[jrep]; // Increment i's size by j's size. 
			if (isize === jsize) { 
				// If sizes are equal, increment the rank of i's representative. 
				this.rank[irep]++; 
			} 
		} 
	}


Output
Element 0: Representative = 0
Element 1: Representative = 0
Element 2: Representative = 2
Element 3: Representative = 2
Element 4: Representative = 0


Time complexity: O(log n) without Path Compression.

-- Below is the complete implementation of disjoint set with path compression and union by rank. --

class DisjSet { 
	constructor(n) { 
		this.rank = new Array(n); 
		this.parent = new Array(n); 
		this.n = n; 
		this.makeSet(); 
	} 

	makeSet() { 
		for (let i = 0; i < this.n; i++) { 
			this.parent[i] = i; 
		} 
	} 

	find(x) { 
		if (this.parent[x] !== x) { 
			this.parent[x] = this.find(this.parent[x]); 
		} 
		return this.parent[x]; 
	} 

	Union(x, y) { 
		let xset = this.find(x); 
		let yset = this.find(y); 

		if (xset === yset) return; 

		if (this.rank[xset] < this.rank[yset]) { 
			this.parent[xset] = yset; 
		} else if (this.rank[xset] > this.rank[yset]) { 
			this.parent[yset] = xset; 
		} else { 
			this.parent[yset] = xset; 
			this.rank[xset] = this.rank[xset] + 1; 
		} 
	} 
} 

// usage example 
let obj = new DisjSet(5); 
obj.Union(0, 2); 
obj.Union(4, 2); 
obj.Union(3, 1); 

if (obj.find(4) === obj.find(0)) { 
console.log("Yes"); 
} else { 
console.log("No"); 
} 
if (obj.find(1) === obj.find(0)) { 
console.log("Yes"); 
} else { 
console.log("No"); 
} 


Output
Yes
No



Time complexity: O(n) for creating n single item sets . The two techniques -path compression with the union by rank/size, the time complexity will reach nearly constant time. It turns out, that the final amortized time complexity is O(α(n)), where α(n) is the inverse Ackermann function, which grows very steadily (it does not even exceed for n<10600  approximately).

Space complexity: O(n) because we need to store n elements in the Disjoint Set Data Structure.



How to find Shortest Paths from Source to all Vertices using Dijkstra’s Algorithm
Last Updated : 04 Jun, 2024
Given a weighted graph and a source vertex in the graph, find the shortest paths from the source to all the other vertices in the given graph.

Note: The given graph does not contain any negative edge.

Examples:

Input: src = 0, the graph is shown below.

Output: 0 4 12 19 21 11 9 8 14
Explanation: The distance from 0 to 1 = 4.
The minimum distance from 0 to 2 = 12. 0->1->2
The minimum distance from 0 to 3 = 19. 0->1->2->3
The minimum distance from 0 to 4 = 21. 0->7->6->5->4
The minimum distance from 0 to 5 = 11. 0->7->6->5
The minimum distance from 0 to 6 = 9. 0->7->6
The minimum distance from 0 to 7 = 8. 0->7
The minimum distance from 0 to 8 = 14. 0->1->2->8

Dijkstra’s Algorithm using Adjacency Matrix:
The idea is to generate a SPT (shortest path tree) with a given source as a root. Maintain an Adjacency Matrix with two sets, 

one set contains vertices included in the shortest-path tree, 
other set includes vertices not yet included in the shortest-path tree. 
At every step of the algorithm, find a vertex that is in the other set (set not yet included) and has a minimum distance from the source.

Algorithm:

* Create a set sptSet (shortest path tree set) that keeps track of vertices included in the shortest path tree, i.e., whose minimum distance from the source is calculated and finalized. Initially, this set is empty. 
* Assign a distance value to all vertices in the input graph. Initialize all distance values as INFINITE. Assign the distance value as 0 for the source vertex so that it is picked first. 
* While sptSet doesn’t include all vertices 
	* Pick a vertex u that is not there in sptSet and has a minimum distance value. 
	* Include u to sptSet. 
	* Then update the distance value of all adjacent vertices of u. 
		* To update the distance values, iterate through all adjacent vertices. 
		* For every adjacent vertex v, if the sum of the distance value of u (from source) and weight of edge u-v, is less than the distance value of v, then update the distance value of v. 
		
Note: We use a boolean array sptSet[] to represent the set of vertices included in SPT. If a value sptSet[v] is true, then vertex v is included in SPT, otherwise not. Array dist[] is used to store the shortest distance values of all vertices.

Illustration of Dijkstra Algorithm:
To understand the Dijkstra’s Algorithm lets take a graph and find the shortest path from source to all nodes.

Consider below graph and src = 0

1-(2)
Step 1:

The set sptSet is initially empty and distances assigned to vertices are {0, INF, INF, INF, INF, INF, INF, INF} where INF indicates infinite. 
Now pick the vertex with a minimum distance value. The vertex 0 is picked, include it in sptSet. So sptSet becomes {0}. After including 0 to sptSet, update distance values of its adjacent vertices. 
Adjacent vertices of 0 are 1 and 7. The distance values of 1 and 7 are updated as 4 and 8. 
The following subgraph shows vertices and their distance values, only the vertices with finite distance values are shown. The vertices included in SPT are shown in green colour.

6

Step 2:

Pick the vertex with minimum distance value and not already included in SPT (not in sptSET). The vertex 1 is picked and added to sptSet. 
So sptSet now becomes {0, 1}. Update the distance values of adjacent vertices of 1. 
The distance value of vertex 2 becomes 12.
4

Step 3: 

Pick the vertex with minimum distance value and not already included in SPT (not in sptSET). Vertex 7 is picked. So sptSet now becomes {0, 1, 7}. 
Update the distance values of adjacent vertices of 7. The distance value of vertex 6 and 8 becomes finite (15 and 9 respectively). 
5

Step 4:

Pick the vertex with minimum distance value and not already included in SPT (not in sptSET). Vertex 6 is picked. So sptSet now becomes {0, 1, 7, 6}. 
Update the distance values of adjacent vertices of 6. The distance value of vertex 5 and 8 are updated.
3-(1)

We repeat the above steps until sptSet includes all vertices of the given graph. Finally, we get the following Shortest Path Tree (SPT).

2-(2)
Below is the implementation of the above approach:

// A Javascript program for Dijkstra's single 
// source shortest path algorithm. 
// The program is for adjacency matrix 
// representation of the graph     
let V = 9;

// A utility function to find the 
// vertex with minimum distance 
// value, from the set of vertices 
// not yet included in shortest 
// path tree 
function minDistance(dist,sptSet)
{
    
    // Initialize min value 
    let min = Number.MAX_VALUE;
    let min_index = -1;
    
    for(let v = 0; v < V; v++)
    {
        if (sptSet[v] == false && dist[v] <= min) 
        {
            min = dist[v];
            min_index = v;
        }
    }
    return min_index;
}

// A utility function to print 
// the constructed distance array 
function printSolution(dist)
{
    console.log("Vertex \t\t Distance from Source<br>");
    for(let i = 0; i < V; i++)
    {
        console.log(i + " \t\t " + 
                 dist[i] + "<br>");
    }
}

// Function that implements Dijkstra's 
// single source shortest path algorithm 
// for a graph represented using adjacency 
// matrix representation 
function dijkstra(graph, src)
{
    let dist = new Array(V);
    let sptSet = new Array(V);
    
    // Initialize all distances as 
    // INFINITE and stpSet[] as false 
    for(let i = 0; i < V; i++)
    {
        dist[i] = Number.MAX_VALUE;
        sptSet[i] = false;
    }
    
    // Distance of source vertex 
    // from itself is always 0 
    dist[src] = 0;
    
    // Find shortest path for all vertices 
    for(let count = 0; count < V - 1; count++)
    {
        
        // Pick the minimum distance vertex 
        // from the set of vertices not yet 
        // processed. u is always equal to 
        // src in first iteration. 
        let u = minDistance(dist, sptSet);
        
        // Mark the picked vertex as processed 
        sptSet[u] = true;
        
        // Update dist value of the adjacent 
        // vertices of the picked vertex. 
        for(let v = 0; v < V; v++)
        {
            
            // Update dist[v] only if is not in 
            // sptSet, there is an edge from u 
            // to v, and total weight of path 
            // from src to v through u is smaller 
            // than current value of dist[v] 
            if (!sptSet[v] && graph[u][v] != 0 && 
                   dist[u] != Number.MAX_VALUE &&
                   dist[u] + graph[u][v] < dist[v])
            {
                dist[v] = dist[u] + graph[u][v];
            }
        }
    }
    
    // Print the constructed distance array
    printSolution(dist);
}

// Driver code
let graph = [ [ 0, 4, 0, 0, 0, 0, 0, 8, 0 ],
              [ 4, 0, 8, 0, 0, 0, 0, 11, 0 ],
              [ 0, 8, 0, 7, 0, 4, 0, 0, 2 ],
              [ 0, 0, 7, 0, 9, 14, 0, 0, 0],
              [ 0, 0, 0, 9, 0, 10, 0, 0, 0 ],
              [ 0, 0, 4, 14, 10, 0, 2, 0, 0],
              [ 0, 0, 0, 0, 0, 2, 0, 1, 6 ],
              [ 8, 11, 0, 0, 0, 0, 1, 0, 7 ],
              [ 0, 0, 2, 0, 0, 0, 6, 7, 0 ] ]
dijkstra(graph, 0);

// This code is contributed by rag2127

Output
Vertex      Distance from Source
0                 0
1                 4
2                 12
3                 19
4                 21
5                 11
6                 9
7                 8
8                 14

Time Complexity: O(V2)
Auxiliary Space: O(V)

Notes: 

The code calculates the shortest distance but doesn’t calculate the path information. Create a parent array, update the parent array when distance is updated and use it to show the shortest path from source to different vertices.
The time Complexity of the implementation is O(V2). If the input graph is represented using adjacency list, it can be reduced to O(E * log V) with the help of a binary heap. Please see Dijkstra’s Algorithm for Adjacency List Representation for more details.
Dijkstra’s algorithm doesn’t work for graphs with negative weight cycles.
Why Dijkstra’s Algorithms fails for the Graphs having Negative Edges ?
The problem with negative weights arises from the fact that Dijkstra’s algorithm assumes that once a node is added to the set of visited nodes, its distance is finalized and will not change. However, in the presence of negative weights, this assumption can lead to incorrect results.

Consider the following graph for the example:

In the above graph, A is the source node, among the edges A to B and A to C , A to B is the smaller weight and Dijkstra assigns the shortest distance of B as 2, but because of existence of a negative edge from C to B, the actual shortest distance reduces to 1 which Dijkstra fails to detect.

Note: We use Bellman Ford’s Shortest path algorithm in case we have negative edges in the graph.

Dijkstra’s Algorithm using Adjacency List in O(E logV):
For Dijkstra’s algorithm, it is always recommended to use Heap (or priority queue) as the required operations (extract minimum and decrease key) match with the speciality of the heap (or priority queue). However, the problem is, that priority_queue doesn’t support the decrease key. To resolve this problem, do not update a key, but insert one more copy of it. So we allow multiple instances of the same vertex in the priority queue. This approach doesn’t require decreasing key operations and has below important properties.

Whenever the distance of a vertex is reduced, we add one more instance of a vertex in priority_queue. Even if there are multiple instances, we only consider the instance with minimum distance and ignore other instances.
The time complexity remains O(E * LogV) as there will be at most O(E) vertices in the priority queue and O(logE) is the same as O(logV)

// javascript Program to find Dijkstra's shortest path using
// priority_queue in STL
const INF = 2147483647;

// This class represents a directed graph using
// adjacency list representation
class Graph {
    
    constructor(V){
        
        // No. of vertices
        this.V = V;
        
        // In a weighted graph, we need to store vertex
        // and weight pair for every edge
        this.adj = new Array(V);
        for(let i = 0; i < V; i++){
            this.adj[i] = new Array();
        }
    }

    addEdge(u, v, w)
    {
        this.adj[u].push([v, w]);
        this.adj[v].push([u, w]);
    }

    // Prints shortest paths from src to all other vertices
    shortestPath(src)
    {
        // Create a priority queue to store vertices that
        // are being preprocessed. This is weird syntax in C++.
        // Refer below link for details of this syntax
        // https://www.geeksforgeeks.org/implement-min-heap-using-stl/
        let pq = [];

        // Create a vector for distances and initialize all
        // distances as infinite (INF)
        let dist = new Array(V).fill(INF);

        // Insert source itself in priority queue and initialize
        // its distance as 0.
        pq.push([0, src]);
        dist[src] = 0;

        /* Looping till priority queue becomes empty (or all
        distances are not finalized) */
        while (pq.length > 0) {
            // The first vertex in pair is the minimum distance
            // vertex, extract it from priority queue.
            // vertex label is stored in second of pair (it
            // has to be done this way to keep the vertices
            // sorted distance (distance must be first item
            // in pair)
            let u = pq[0][1];
            pq.shift();

            // 'i' is used to get all adjacent vertices of a
            // vertex
            for(let i = 0; i < this.adj[u].length; i++){
                
                // Get vertex label and weight of current
                // adjacent of u.
                let v = this.adj[u][i][0];
                let weight = this.adj[u][i][1];

                // If there is shorted path to v through u.
                if (dist[v] > dist[u] + weight) {
                    // Updating distance of v
                    dist[v] = dist[u] + weight;
                    pq.push([dist[v], v]);
                    pq.sort((a, b) =>{
                        if(a[0] == b[0]) return a[1] - b[1];
                        return a[0] - b[0];
                    });
                }
            }
        }

        // Print shortest distances stored in dist[]
        console.log("Vertex Distance from Source");
        for (let i = 0; i < V; ++i)
            console.log(i, "        ", dist[i]);
    }
}

// Driver's code
// create the graph given in above figure
let V = 9;
let g = new Graph(V);

// making above shown graph
g.addEdge(0, 1, 4);
g.addEdge(0, 7, 8);
g.addEdge(1, 2, 8);
g.addEdge(1, 7, 11);
g.addEdge(2, 3, 7);
g.addEdge(2, 8, 2);
g.addEdge(2, 5, 4);
g.addEdge(3, 4, 9);
g.addEdge(3, 5, 14);
g.addEdge(4, 5, 10);
g.addEdge(5, 6, 2);
g.addEdge(6, 7, 1);
g.addEdge(6, 8, 6);
g.addEdge(7, 8, 7);

// Function call
g.shortestPath(0);

// The code is contributed by Nidhi goel. 


Output
Vertex Distance from Source
0          0
1          4
2          12
3          19
4          21
5          11
6          9
7          8
8          14

Time Complexity: O(E * logV), Where E is the number of edges and V is the number of vertices.
Auxiliary Space: O(V)

Applications of Dijkstra’s Algorithm:
Google maps uses Dijkstra algorithm to show shortest distance between source and destination.
In computer networking, Dijkstra’s algorithm forms the basis for various routing protocols, such as OSPF (Open Shortest Path First) and IS-IS (Intermediate System to Intermediate System).
Transportation and traffic management systems use Dijkstra’s algorithm to optimize traffic flow, minimize congestion, and plan the most efficient routes for vehicles.
Airlines use Dijkstra’s algorithm to plan flight paths that minimize fuel consumption, reduce travel time.
Dijkstra’s algorithm is applied in electronic design automation for routing connections on integrated circuits and very-large-scale integration (VLSI) chips.


Bellman–Ford Algorithm
Last Updated : 04 Apr, 2024
Imagine you have a map with different cities connected by roads, each road having a certain distance. The Bellman–Ford algorithm is like a guide that helps you find the shortest path from one city to all other cities, even if some roads have negative lengths. It’s like a GPS for computers, useful for figuring out the quickest way to get from one point to another in a network. In this article, we’ll take a closer look at how this algorithm works and why it’s so handy in solving everyday problems.

Bellman-Ford Algorithm
Bellman-Ford is a single source shortest path algorithm that determines the shortest path between a given source vertex and every other vertex in a graph. This algorithm can be used on both weighted and unweighted graphs.

A Bellman-Ford algorithm is also guaranteed to find the shortest path in a graph, similar to Dijkstra’s algorithm. Although Bellman-Ford is slower than Dijkstra’s algorithm, it is capable of handling graphs with negative edge weights, which makes it more versatile. The shortest path cannot be found if there exists a negative cycle in the graph. If we continue to go around the negative cycle an infinite number of times, then the cost of the path will continue to decrease (even though the length of the path is increasing). As a result, Bellman-Ford is also capable of detecting negative cycles, which is an important feature.

The idea behind Bellman Ford Algorithm:
The Bellman-Ford algorithm’s primary principle is that it starts with a single source and calculates the distance to each node. The distance is initially unknown and assumed to be infinite, but as time goes on, the algorithm relaxes those paths by identifying a few shorter paths. Hence it is said that Bellman-Ford is based on “Principle of Relaxation“.

Principle of Relaxation of Edges for Bellman-Ford:
It states that for the graph having N vertices, all the edges should be relaxed N-1 times to compute the single source shortest path.
In order to detect whether a negative cycle exists or not, relax all the edge one more time and if the shortest distance for any node reduces then we can say that a negative cycle exists. In short if we relax the edges N times, and there is any change in the shortest distance of any node between the N-1th and Nth relaxation than a negative cycle exists, otherwise not exist.
Why Relaxing Edges N-1 times, gives us Single Source Shortest Path?
In the worst-case scenario, a shortest path between two vertices can have at most N-1 edges, where N is the number of vertices. This is because a simple path in a graph with N vertices can have at most N-1 edges, as it’s impossible to form a closed loop without revisiting a vertex.

By relaxing edges N-1 times, the Bellman-Ford algorithm ensures that the distance estimates for all vertices have been updated to their optimal values, assuming the graph doesn’t contain any negative-weight cycles reachable from the source vertex. If a graph contains a negative-weight cycle reachable from the source vertex, the algorithm can detect it after N-1 iterations, since the negative cycle disrupts the shortest path lengths.

In summary, relaxing edges N-1 times in the Bellman-Ford algorithm guarantees that the algorithm has explored all possible paths of length up to N-1, which is the maximum possible length of a shortest path in a graph with N vertices. This allows the algorithm to correctly calculate the shortest paths from the source vertex to all other vertices, given that there are no negative-weight cycles.

Why Does the Reduction of Distance in the N’th Relaxation Indicates the Existence of a Negative Cycle?
As previously discussed, achieving the single source shortest paths to all other nodes takes N-1 relaxations. If the N’th relaxation further reduces the shortest distance for any node, it implies that a certain edge with negative weight has been traversed once more. It is important to note that during the N-1 relaxations, we presumed that each vertex is traversed only once. However, the reduction of distance during the N’th relaxation indicates revisiting a vertex.

Working of Bellman-Ford Algorithm to Detect the Negative cycle in the graph:
Let’s suppose we have a graph which is given below and we want to find whether there exists a negative cycle or not using Bellman-Ford.


Initial Graph

Step 1: Initialize a distance array Dist[] to store the shortest distance for each vertex from the source vertex. Initially distance of source will be 0 and Distance of other vertices will be INFINITY.


Initialize a distance array

Step 2: Start relaxing the edges, during 1st Relaxation:


PUBLICIDADE


Current Distance of B > (Distance of A) + (Weight of A to B) i.e. Infinity > 0 + 5
Therefore, Dist[B] = 5

1st Relaxation

Step 3: During 2nd Relaxation:
Current Distance of D > (Distance of B) + (Weight of B to D) i.e. Infinity > 5 + 2
Dist[D] = 7
Current Distance of C > (Distance of B) + (Weight of B to C) i.e. Infinity > 5 + 1
Dist[C] = 6

2nd Relaxation

Step 4: During 3rd Relaxation:

Current Distance of F > (Distance of D ) + (Weight of D to F) i.e. Infinity > 7 + 2
Dist[F] = 9
Current Distance of E > (Distance of C ) + (Weight of C to E) i.e. Infinity > 6 + 1
Dist[E] = 7

3rd Relaxation

Step 5: During 4th Relaxation:

Current Distance of D > (Distance of E) + (Weight of E to D) i.e. 7 > 7 + (-1)
Dist[D] = 6
Current Distance of E > (Distance of F ) + (Weight of F to E) i.e. 7 > 9 + (-3)
Dist[E] = 6

4th Relaxation

Step 6: During 5th Relaxation:

Current Distance of F > (Distance of D) + (Weight of D to F) i.e. 9 > 6 + 2
Dist[F] = 8
Current Distance of D > (Distance of E ) + (Weight of E to D) i.e. 6 > 6 + (-1)
Dist[D] = 5
Since the graph h 6 vertices, So during the 5th relaxation the shortest distance for all the vertices should have been calculated.

5th Relaxation

Step 7: Now the final relaxation i.e. the 6th relaxation should indicate the presence of negative cycle if there is any changes in the distance array of 5th relaxation.

During the 6th relaxation, following changes can be seen:

Current Distance of E > (Distance of F) + (Weight of F to E) i.e. 6 > 8 + (-3)
Dist[E]=5
Current Distance of F > (Distance of D ) + (Weight of D to F) i.e. 8 > 5 + 2
Dist[F]=7
Since, we observer changes in the Distance array Hence ,we can conclude the presence of a negative cycle in the graph.


6th Relaxation

Result: A negative cycle (D->F->E) exists in the graph.


Algorithm to Find Negative Cycle in a Directed Weighted Graph Using Bellman-Ford:

Initialize distance array dist[] for each vertex ‘v‘ as dist[v] = INFINITY.
Assume any vertex (let’s say ‘0’) as source and assign dist = 0.
Relax all the edges(u,v,weight) N-1 times as per the below condition:
	dist[v] = minimum(dist[v], distance[u] + weight)
Now, Relax all the edges one more time i.e. the Nth time and based on the below two cases we can detect the negative cycle:
	Case 1 (Negative cycle exists): For any edge(u, v, weight), if dist[u] + weight < dist[v]
	Case 2 (No Negative cycle) : case 1 fails for all the edges.
	

	
Handling Disconnected Graphs in the Algorithm:
The above algorithm and program might not work if the given graph is disconnected. It works when all vertices are reachable from source vertex 0.
To handle disconnected graphs, we can repeat the above algorithm for vertices having distance = INFINITY, or simply for the vertices that are not visited.


// a structure to represent a connected, directed and
// weighted graph
class Edge {
  constructor(src, dest, weight) {
    this.src = src;
    this.dest = dest;
    this.weight = weight;
  }
}

class Graph {
  constructor(V, E) {
    this.V = V;
    this.E = E;
    this.edge = [];
  }
}

function createGraph(V, E) {
  const graph = new Graph(V, E);
  for (let i = 0; i < E; i++) {
    graph.edge[i] = new Edge();
  }
  return graph;
}

function printArr(dist, V) {
  console.log("Vertex Distance from Source");
  for (let i = 0; i < V; i++) {
    console.log(`${i} \t\t ${dist[i]}`);
  }
}

function BellmanFord(graph, src) {
  const V = graph.V;
  const E = graph.E;
  const dist = [];

  for (let i = 0; i < V; i++) {
    dist[i] = Number.MAX_SAFE_INTEGER;
  }
  dist[src] = 0;

  for (let i = 1; i <= V - 1; i++) {
    for (let j = 0; j < E; j++) {
      const u = graph.edge[j].src;
      const v = graph.edge[j].dest;
      const weight = graph.edge[j].weight;
      if (dist[u] !== Number.MAX_SAFE_INTEGER && dist[u] + weight < dist[v]) {
        dist[v] = dist[u] + weight;
      }
    }
  }

  for (let i = 0; i < E; i++) {
    const u = graph.edge[i].src;
    const v = graph.edge[i].dest;
    const weight = graph.edge[i].weight;
    if (dist[u] !== Number.MAX_SAFE_INTEGER && dist[u] + weight < dist[v]) {
      console.log("Graph contains negative weight cycle");
      return;
    }
  }

  printArr(dist, V);
}

// Driver program to test methods of graph class
     
// Create a graph given in the above diagram

const V = 5;
const E = 8;
const graph = createGraph(V, E);

graph.edge[0] = new Edge(0, 1, -1);
graph.edge[1] = new Edge(0, 2, 4);
graph.edge[2] = new Edge(1, 2, 3);
graph.edge[3] = new Edge(1, 3, 2);
graph.edge[4] = new Edge(1, 4, 2);
graph.edge[5] = new Edge(3, 2, 5);
graph.edge[6] = new Edge(3, 1, 1);
graph.edge[7] = new Edge(4, 3, -3);

BellmanFord(graph, 0);

Output
Vertex   Distance from Source
0          0
1          -1
2          2
3          -2
4          1

Complexity Analysis of Bellman-Ford Algorithm:
Time Complexity when graph is connected:
Best Case: O(E), when distance array after 1st and 2nd relaxation are same , we can simply stop further processing
Average Case: O(V*E)
Worst Case: O(V*E)
Time Complexity when graph is disconnected:
All the cases: O(E*(V^2))

Auxiliary Space: O(V), where V is the number of vertices in the graph.

Bellman Ford’s Algorithm Applications:
* Network Routing: Bellman-Ford is used in computer networking to find the shortest paths in routing tables, helping data packets navigate efficiently across networks.
* GPS Navigation: GPS devices use Bellman-Ford to calculate the shortest or fastest routes between locations, aiding navigation apps and devices.
* Transportation and Logistics: Bellman-Ford’s algorithm can be applied to determine the optimal paths for vehicles in transportation and logistics, minimizing fuel consumption and travel time.
* Game Development: Bellman-Ford can be used to model movement and navigation within virtual worlds in game development, where different paths may have varying costs or obstacles.
* Robotics and Autonomous Vehicles: The algorithm aids in path planning for robots or autonomous vehicles, considering obstacles, terrain, and energy consumption.

* Drawback of Bellman Ford’s Algorithm:
Bellman-Ford algorithm will fail if the graph contains any negative edge cycle.



Floyd Warshall Algorithm
Last Updated : 04 Apr, 2024
The Floyd-Warshall algorithm, named after its creators Robert Floyd and Stephen Warshall, is a fundamental algorithm in computer science and graph theory. It is used to find the shortest paths between all pairs of nodes in a weighted graph. This algorithm is highly efficient and can handle graphs with both positive and negative edge weights, making it a versatile tool for solving a wide range of network and connectivity problems.

Initialize the solution matrix same as the input graph matrix as a first step. 
Then update the solution matrix by considering all vertices as an intermediate vertex. 
The idea is to pick all vertices one by one and updates all shortest paths which include the picked vertex as an intermediate vertex in the shortest path. 
When we pick vertex number k as an intermediate vertex, we already have considered vertices {0, 1, 2, .. k-1} as intermediate vertices. 
For every pair (i, j) of the source and destination vertices respectively, there are two possible cases. 
	k is not an intermediate vertex in shortest path from i to j. We keep the value of dist[i][j] as it is. 
	k is an intermediate vertex in shortest path from i to j. We update the value of dist[i][j] as dist[i][k] + dist[k][j], if dist[i][j] > dist[i][k] + dist[k][j]
	
	
Pseudo-Code of Floyd Warshall Algorithm :
For k = 0 to n – 1
For i = 0 to n – 1
For j = 0 to n – 1
Distance[i, j] = min(Distance[i, j], Distance[i, k] + Distance[k, j])

where i = source Node, j = Destination Node, k = Intermediate Node

Step 1: Initialize the Distance[][] matrix using the input graph such that Distance[i][j]= weight of edge from i to j, also Distance[i][j] = Infinity if there is no edge from i to j.

step1drawio
Step 2: Treat node A as an intermediate node and calculate the Distance[][] for every {i,j} node pair using the formula:

= Distance[i][j] = minimum (Distance[i][j], (Distance from i to A) + (Distance from A to j ))
= Distance[i][j] = minimum (Distance[i][j], Distance[i][A] + Distance[A][j])

Step 3: Treat node B as an intermediate node and calculate the Distance[][] for every {i,j} node pair using the formula:

= Distance[i][j] = minimum (Distance[i][j], (Distance from i to B) + (Distance from B to j ))
= Distance[i][j] = minimum (Distance[i][j], Distance[i][B] + Distance[B][j])

Step 4: Treat node C as an intermediate node and calculate the Distance[][] for every {i,j} node pair using the formula:

= Distance[i][j] = minimum (Distance[i][j], (Distance from i to C) + (Distance from C to j ))
= Distance[i][j] = minimum (Distance[i][j], Distance[i][C] + Distance[C][j])

Step 5: Treat node D as an intermediate node and calculate the Distance[][] for every {i,j} node pair using the formula:

= Distance[i][j] = minimum (Distance[i][j], (Distance from i to D) + (Distance from D to j ))
= Distance[i][j] = minimum (Distance[i][j], Distance[i][D] + Distance[D][j])

Step 6: Treat node E as an intermediate node and calculate the Distance[][] for every {i,j} node pair using the formula:

= Distance[i][j] = minimum (Distance[i][j], (Distance from i to E) + (Distance from E to j ))
= Distance[i][j] = minimum (Distance[i][j], Distance[i][E] + Distance[E][j])

Step 7: Since all the nodes have been treated as an intermediate node, we can now return the updated Distance[][] matrix as our answer matrix.



// A JavaScript program for Floyd Warshall All
      // Pairs Shortest Path algorithm.

      var INF = 99999;
      class AllPairShortestPath {
        constructor() {
          this.V = 4;
        }

        floydWarshall(graph) {
          var dist = Array.from(Array(this.V), () => new Array(this.V).fill(0));
          var i, j, k;

          // Initialize the solution matrix
          // same as input graph matrix
          // Or we can say the initial
          // values of shortest distances
          // are based on shortest paths
          // considering no intermediate
          // vertex
          for (i = 0; i < this.V; i++) {
            for (j = 0; j < this.V; j++) {
              dist[i][j] = graph[i][j];
            }
          }

          /* Add all vertices one by one to
        the set of intermediate vertices.
        ---> Before start of a iteration,
            we have shortest distances
            between all pairs of vertices
            such that the shortest distances
            consider only the vertices in
            set {0, 1, 2, .. k-1} as
            intermediate vertices.
        ---> After the end of a iteration,
            vertex no. k is added
            to the set of intermediate
            vertices and the set
            becomes {0, 1, 2, .. k} */
          for (k = 0; k < this.V; k++) {
            // Pick all vertices as source
            // one by one
            for (i = 0; i < this.V; i++) {
              // Pick all vertices as destination
              // for the above picked source
              for (j = 0; j < this.V; j++) {
                // If vertex k is on the shortest
                // path from i to j, then update
                // the value of dist[i][j]
                if (dist[i][k] + dist[k][j] < dist[i][j]) {
                  dist[i][j] = dist[i][k] + dist[k][j];
                }
              }
            }
          }

          // Print the shortest distance matrix
          this.printSolution(dist);
        }

        printSolution(dist) {
          document.write(
            "Following matrix shows the shortest " +
              "distances between every pair of vertices<br>"
          );
          for (var i = 0; i < this.V; ++i) {
            for (var j = 0; j < this.V; ++j) {
              if (dist[i][j] == INF) {
                document.write("&emsp;INF ");
              } else {
                document.write("&emsp;&emsp;" + dist[i][j] + " ");
              }
            }

            document.write("<br>");
          }
        }
      }
      // Driver Code
      /* Let us create the following
        weighted graph
            10
        (0)------->(3)
        |         /|\
        5 |         |
        |         | 1
        \|/         |
        (1)------->(2)
            3             */
      var graph = [
        [0, 5, INF, 10],
        [INF, 0, 3, INF],
        [INF, INF, 0, 1],
        [INF, INF, INF, 0],
      ];

      var a = new AllPairShortestPath();

      // Print the solution
      a.floydWarshall(graph);
      
      // This code is contributed by rdtaank.
	
	
Johnson’s algorithm for All-pairs shortest paths
Last Updated : 10 Aug, 2023
The problem is to find the shortest paths between every pair of vertices in a given weighted directed Graph and weights may be negative. We have discussed Floyd Warshall Algorithm for this problem.  The time complexity of the Floyd Warshall Algorithm is Θ(V3). 

Using Johnson’s algorithm, we can find all pair shortest paths in O(V2log V + VE) time. Johnson’s algorithm uses both Dijkstra and Bellman-Ford as subroutines. If we apply Dijkstra’s Single Source shortest path algorithm for every vertex, considering every vertex as the source, we can find all pair shortest paths in O(V*VLogV) time. 

So using Dijkstra’s single-source shortest path seems to be a better option than Floyd Warshall’s Algorithm(https://www.geeksforgeeks.org/floyd-warshall-algorithm-dp-16/?ref=lbp) , but the problem with Dijkstra’s algorithm is, that it doesn’t work for negative weight edge. The idea of Johnson’s algorithm is to re-weight all edges and make them all positive, then apply Dijkstra’s algorithm for every vertex. 

How to transform a given graph into a graph with all non-negative weight edges? 

One may think of a simple approach of finding the minimum weight edge and adding this weight to all edges. Unfortunately, this doesn’t work as there may be a different number of edges in different paths (See this for an example). If there are multiple paths from a vertex u to v, then all paths must be increased by the same amount, so that the shortest path remains the shortest in the transformed graph. The idea of Johnson’s algorithm is to assign a weight to every vertex. Let the weight assigned to vertex u be h[u]. 

We reweight edges using vertex weights. For example, for an edge (u, v) of weight w(u, v), the new weight becomes w(u, v) + h[u] – h[v]. The great thing about this reweighting is, that all set of paths between any two vertices is increased by the same amount and all negative weights become non-negative. Consider any path between two vertices s and t, the weight of every path is increased by h[s] – h[t], and all h[] values of vertices on the path from s to t cancel each other. 

How do we calculate h[] values? 

Bellman-Ford algorithm is used for this purpose. Following is the complete algorithm. A new vertex is added to the graph and connected to all existing vertices. The shortest distance values from the new vertex to all existing vertices are h[] values. 

Algorithm: 

1. Let the given graph be G. Add a new vertex s to the graph, add edges from the new vertex to all vertices of G. Let the modified graph be G’. 
3. Run the Bellman-Ford algorithm on G’ with s as the source. Let the distances calculated by Bellman-Ford be h[0], h[1], .. h[V-1]. If we find a negative weight cycle, then return. Note that the negative weight cycle cannot be created by new vertex s as there is no edge to s. All edges are from s. 
3. Reweight the edges of the original graph. For each edge (u, v), assign the new weight as “original weight + h[u] – h[v]”. 
4. Remove the added vertex s and run Dijkstra’s algorithm for every vertex. 

How does the transformation ensure nonnegative weight edges? 

The following property is always true about h[] values as they are the shortest distances.

   h[v] <= h[u] + w(u, v) 

The property simply means that the shortest distance from s to v must be smaller than or equal to the shortest distance from s to u plus the weight of the edge (u, v). The new weights are w(u, v) + h[u] – h[v]. The value of the new weights must be greater than or equal to zero because of the inequality “h[v] <= h[u] + w(u, v)”. 

Example: Let us consider the following graph. 

const V = 4;

// A utility function to find the vertex with minimum distance value, from
// the set of vertices not yet included in shortest path tree
function minDistance(dist, sptSet) {
	// Initialize min value
	let min_val = Number.MAX_SAFE_INTEGER;
	let min_index = 0;

	for (let v = 0; v < V; v++) {
		if (sptSet[v] == false && dist[v] <= min_val) {
			min_val = dist[v];
			min_index = v;
		}
	}

	return min_index;
}

// A utility function to print the constructed distance array
function printSolution(dist) {
	console.log("Following matrix shows the shortest distances between every pair of vertices");
	for (let i = 0; i < V; i++) {
		for (let j = 0; j < V; j++) {
			if (dist[i][j] == Number.MAX_SAFE_INTEGER) {
				process.stdout.write("INF".padStart(7));
			} else {
				process.stdout.write(dist[i][j].toString().padStart(7));
			}
		}
		console.log();
	}
}

// Solves the all-pairs shortest path problem using Johnson's algorithm
function floydWarshall(graph) {
	let dist = new Array(V).fill().map(() => new Array(V).fill(0));

	// Initialize the solution matrix same as input graph matrix. Or
	// we can say the initial values of shortest distances are based
	// on shortest paths considering no intermediate vertex.
	for (let i = 0; i < V; i++) {
		for (let j = 0; j < V; j++) {
			dist[i][j] = graph[i][j];
		}
	}

	// Add all vertices one by one to the set of intermediate vertices.
	// Before start of a iteration, we have shortest distances between all
	// pairs of vertices such that the shortest distances consider only the
	// vertices in set {0, 1, 2, .. k-1} as intermediate vertices.
	// After the end of a iteration, vertex no. k is added to the set of
	// intermediate vertices and the set becomes {0, 1, 2, .. k}
	for (let k = 0; k < V; k++) {

		// Pick all vertices as source one by one
		for (let i = 0; i < V; i++) {

			// Pick all vertices as destination for the
			// above picked source
			for (let j = 0; j < V; j++) {

				// If vertex k is on the shortest path from
				// i to j, then update the value of dist[i][j]
				if (dist[i][k] + dist[k][j] < dist[i][j]) {
					dist[i][j] = dist[i][k] + dist[k][j];
				}
			}
		}
	}

	printSolution(dist);
}

if (require.main === module) {
	/** Let us create the following weighted graph 
	*	 10 
	* (0)------->(3) 
	*	 |		 /|\ 
	* 5 |		 | 
	*	 |		 | 1 
	* \|/		 | 
	* (1)------->(2) 
	*	 3		 */
	
	const graph = [
		[0, 5, Number.MAX_SAFE_INTEGER, 10],
		[Number.MAX_SAFE_INTEGER, 0, 3, Number.MAX_SAFE_INTEGER],
		[Number.MAX_SAFE_INTEGER, Number.MAX_SAFE_INTEGER, 0, 1],
		[Number.MAX_SAFE_INTEGER, Number.MAX_SAFE_INTEGER, Number.MAX_SAFE_INTEGER, 0]
	];

	floydWarshall(graph);
}


Output
Following matrix shows the shortest distances between every pair of vertices 
      0      5      8      9
    INF      0      3      4
    INF    INF      0      1
    INF    INF    INF      0
Time Complexity: The main steps in the algorithm are Bellman-Ford Algorithm called once and Dijkstra called V times. Time complexity of Bellman Ford is O(VE) and time complexity of Dijkstra is O(VLogV). So overall time complexity is O(V2log V + VE). 

The time complexity of Johnson’s algorithm becomes the same as Floyd Warshall’s Algorithm (https://www.geeksforgeeks.org/floyd-warshall-algorithm-dp-16/?ref=lbp)

when the graph is complete (For a complete graph E = O(V2). But for sparse graphs, the algorithm performs much better than Floyd Warshall’s Algorithm( https://www.geeksforgeeks.org/floyd-warshall-algorithm-dp-16/?ref=lbp ). 

Auxiliary Space: O(V2)



Shortest Path in Directed Acyclic Graph
Last Updated : 03 Feb, 2023
Given a Weighted Directed Acyclic Graph and a source vertex in the graph, find the shortest paths from given source to all other vertices.

For a general weighted graph, we can calculate single source shortest distances in O(VE) time using Bellman–Ford Algorithm. For a graph with no negative weights, we can do better and calculate single source shortest distances in O(E + VLogV) time using Dijkstra’s algorithm. Can we do even better for Directed Acyclic Graph (DAG)? We can calculate single source shortest distances in O(V+E) time for DAGs. The idea is to use Topological Sorting.

We initialize distances to all vertices as infinite and distance to source as 0, then we find a topological sorting of the graph. Topological Sorting of a graph represents a linear ordering of the graph (See below, figure (b) is a linear representation of figure (a) ). Once we have topological order (or linear representation), we one by one process all vertices in topological order. For every vertex being processed, we update distances of its adjacent using distance of current vertex.

Following is complete algorithm for finding shortest distances. 

1. Initialize dist[] = {INF, INF, ….} and dist[s] = 0 where s is the source vertex. 
2. Create a topological order of all vertices. 
3. Do following for every vertex u in topological order. 
………..Do following for every adjacent vertex v of u 
………………if (dist[v] > dist[u] + weight(u, v)) 
………………………dist[v] = dist[u] + weight(u, v) 
	
	
// Javascript program to find single source shortest
// paths for Directed Acyclic Graphs

	// program to implement stack data structure
	class stack {
		constructor() {
		this.items = [];
		}

		// add element to the stack
		push(element) {
		return this.items.push(element);
		}

		// remove element from the stack
		pop() {
		if (this.items.length > 0) {
			return this.items.pop();
		}
		}

		// view the last element
		top() {
		return this.items[this.items.length - 1];
		}

		// check if the stack is empty
		empty() {
		return this.items.length == 0;
		}

		// the size of the stack
		size() {
		return this.items.length;
		}

		// empty the stack
		clear() {
		this.items = [];
		}
	}

	let INF = Number.MAX_VALUE;

	// Graph is represented using adjacency list. Every node
	// of adjacency list contains vertex number of the vertex
	// to which edge connects. It also
	// contains weight of the edge
	class AdjListNode {
		constructor(_v, _w) {
		this.v = _v;
		this.weight = _w;
		}
		getV() {
		return this.v;
		}
		getWeight() {
		return this.weight;
		}
	}

	// Class to represent a graph using adjacency
	// list representation
	class Graph {
		// Constructor
		constructor(V) {
		this.V = V; // No. of vertices'
		// Pointer to an array containing adjacency lists
		this.adj = Array.from(Array(V), () => new Array());
		}

		// A function used by shortestPath
		topologicalSortUtil(v, visited, Stack) {
		// Mark the current node as visited
		visited[v] = true;

		// Recur for all the vertices adjacent to this vertex

		for (let j in this.adj[v]) {
			let i = this.adj[v][j];
			let node = i;
			if (!visited[node.getV()])
			this.topologicalSortUtil(node.getV(), visited, Stack);
		}

		// Push current vertex to stack which stores topological
		// sort
		Stack.push(v);
		}

		// function to add an edge to graph
		addEdge(u, v, weight) {
		let node = new AdjListNode(v, weight);
		this.adj[u].push(node); // Add v to u's list
		}

		// The function to find shortest paths from given vertex.
		// It uses recursive topologicalSortUtil() to get topological
		// sorting of given graph.
		shortestPath(s) {
		let Stack = new stack();
		let dist = new Array(this.V);

		// Mark all the vertices as not visited
		let visited = new Array(this.V);
		for (let i = 0; i < this.V; i++) {
			visited[i] = false;
		}

		// Call the recursive helper function to store Topological
		// Sort starting from all vertices one by one
		for (let i = 0; i < this.V; i++)
			if (visited[i] == false)
			this.topologicalSortUtil(i, visited, Stack);

		// Initialize distances to all vertices as infinite and
		// distance to source as 0
		for (let i = 0; i < this.V; i++) dist[i] = INF;
		dist[s] = 0;

		// Process vertices in topological order
		while (Stack.empty() == false) {
			// Get the next vertex from topological order
			let u = Stack.top();
			Stack.pop();

			// Update distances of all adjacent vertices

			if (dist[u] != INF) {
			for (let j in this.adj[u]) {
				let i = this.adj[u][j];
				if (dist[i.getV()] > dist[u] + i.getWeight())
				dist[i.getV()] = dist[u] + i.getWeight();
			}
			}
		}

		// Print the calculated shortest distances
		for (let i = 0; i < this.V; i++)
			dist[i] == INF ? console.log("INF ") : console.log(dist[i] + " ");
		}
	}

	// Driver program to test above functions

	// Create a graph given in the above diagram.
	// Here vertex numbers are 0, 1, 2, 3, 4, 5 with
	// following mappings: 0=r, 1=s, 2=t, 3=x, 4=y, 5=z
	let g = new Graph(6);
	g.addEdge(0, 1, 5);
	g.addEdge(0, 2, 3);
	g.addEdge(1, 3, 6);
	g.addEdge(1, 2, 2);
	g.addEdge(2, 4, 4);
	g.addEdge(2, 5, 2);
	g.addEdge(2, 3, 7);
	g.addEdge(3, 4, -1);
	g.addEdge(4, 5, -2);

	let s = 1;
	console.log("Following are shortest distances from source " + s);
	g.shortestPath(s);
	
	// This code is contributed by satwiksuman.



Output
Following are shortest distances from source 1 nINF 0 2 6 5 3 
Time Complexity: Time complexity of topological sorting is O(V+E). After finding topological order, the algorithm process all vertices and for every vertex, it runs a loop for all adjacent vertices. Total adjacent vertices in a graph is O(E). So the inner loop runs O(V+E) times. Therefore, overall time complexity of this algorithm is O(V+E).

Auxiliary Space : O(V+E)


Multistage Graph (Shortest Path)
Last Updated : 03 Jun, 2024
A Multistage graph is a directed, weighted graph in which the nodes can be divided into a set of stages such that all edges are from a stage to next stage only (In other words there is no edge between vertices of same stage and from a vertex of current stage to previous stage).

The vertices of a multistage graph are divided into n number of disjoint subsets S = { S1 , S2 , S3 ……….. Sn },  where S1 is the source and Sn is the sink ( destination ). The cardinality of S1 and Sn are equal to 1. i.e., |S1| = |Sn| = 1.
We are given a multistage graph, a source and a destination, we need to find shortest path from source to destination. By convention, we consider source at stage 1 and destination as last stage.

Now there are various strategies we can apply :-

The Brute force method of finding all possible paths between Source and Destination and then finding the minimum. That’s the WORST possible strategy.
Dijkstra’s Algorithm of Single Source shortest paths. This method will find shortest paths from source to all other nodes which is not required in this case. So it will take a lot of time and it doesn’t even use the SPECIAL feature that this MULTI-STAGE graph has.
Simple Greedy Method – At each node, choose the shortest outgoing path. If we apply this approach to the example graph given above we get the solution as 1 + 4 + 18 = 23. But a quick look at the graph will show much shorter paths available than 23. So the greedy method fails !
The best option is Dynamic Programming. So we need to find Optimal Sub-structure, Recursive Equations and Overlapping Sub-problems.

Optimal Substructure and Recursive Equation :- 
We define the notation :- M(x, y) as the minimum cost to T(target node) from Stage x, Node y. 
 

Shortest distance from stage 1, node 0 to 
destination, i.e., 7 is M(1, 0).
// From 0, we can go to 1 or 2 or 3 to
// reach 7.              
M(1, 0) = min(1 + M(2, 1),
              2 + M(2, 2),
              5 + M(2, 3))

This means that our problem of 0 —> 7 is now sub-divided into 3 sub-problems :-
 

So if we have total 'n' stages and target
as T, then the stopping condition  will be :-
M(n-1, i) = i ---> T + M(n, T) = i ---> T

Recursion Tree and Overlapping Sub-Problems:- 
So, the hierarchy of M(x, y) evaluations will look something like this :-
 

In M(i, j), i is stage number and
j is node number
                   M(1, 0)
           /          |         \                             
          /           |          \                            
       M(2, 1)      M(2, 2)        M(2, 3)
    /      \        /     \         /    \
M(3, 4)  M(3, 5)  M(3, 4)  M(3, 5) M(3, 6)  M(3, 6)
 .         .       .       .          .        .
 .         .       .       .          .        .
 .         .       .       .          .        .

So, here we have drawn a very small part of the Recursion Tree and we can already see Overlapping Sub-Problems. We can largely reduce the number of M(x, y) evaluations using Dynamic Programming.
Implementation details: 
The below implementation assumes that nodes are numbered from 0 to N-1 from first stage (source) to last stage (destination). We also assume that the input graph is multistage. 

We use top to bottom approach, and use dist[] array to store the value of overlapping sub-problem.

dist[i] will store the value of minimum distance from node i to node n-1 (target node).

Therefore, dist[0] will store minimum distance between from source node to target node.


// JavaScript program to find shortest distance
// in a multistage graph.

let N = 8;
let INF = Number.MAX_VALUE;

// Returns shortest distance from 0 to
    // N-1.
function shortestDist(graph)
{
    // dist[i] is going to store shortest
        // distance from node i to node N-1.
        let dist = new Array(N);
 
        dist[N - 1] = 0;
 
        // Calculating shortest path for
        // rest of the nodes
        for (let i = N - 2; i >= 0; i--)
        {
 
            // Initialize distance from i to
            // destination (N-1)
            dist[i] = INF;
 
            // Check all nodes of next stages
            // to find shortest distance from
            // i to N-1.
            for (let j = i; j < N; j++)
            {
                // Reject if no edge exists
                if (graph[i][j] == INF)
                {
                    continue;
                }
 
                // We apply recursive equation to
                // distance to target through j.
                // and compare with minimum distance
                // so far.
                dist[i] = Math.min(dist[i], graph[i][j]
                        + dist[j]);
            }
        }
 
        return dist[0];
}

let graph = [[INF, 1, 2, 5, INF, INF, INF, INF],
         [INF, INF, INF, INF, 4, 11, INF, INF],
         [INF, INF, INF, INF, 9, 5, 16, INF],
         [INF, INF, INF, INF, INF, INF, 2, INF],
         [INF, INF, INF, INF, INF, INF, INF, 18],
         [INF, INF, INF, INF, INF, INF, INF, 13],
         [INF, INF, INF, INF, INF, INF, INF, 2]];
console.log(shortestDist(graph));


// This code is contributed by rag2127


Output
9
Time Complexity : The time complexity of the given code is O(N^2), where N is the number of nodes in the graph. This is because the code involves two nested loops that iterate over all pairs of nodes in the graph, and each iteration performs a constant amount of work (i.e., comparing and updating distances). Since the graph is represented using an adjacency matrix, accessing an element takes constant time. Therefore, the overall time complexity of the algorithm is O(N^2).

Space Complexity : The space complexity of the given program is O(N), where N is the number of nodes in the graph. This is because the program uses an array of size N to store the shortest distance from each node to the destination node N-1.
 

Algorithm
Input: A weighted multistage graph G with s and t as source and target vertices, respectively.
Output: The shortest path from s to t in G.
Set d(t) = 0 and d(v) = ? for all other vertices v in G.
For i = k-1 to 1:
a. For each vertex v in stage i:
i. Set d(v) = min(w(v, u) + d(u)) for all vertices u in stage i+1.
Return d(s) as the shortest path from s to t.
In the above algorithm, we start by setting the shortest path distance to the target vertex t as 0 and all other vertices as infinity. 
We then work backwards from the target vertex t to the source vertex s.
Starting from the second-to-last stage (k-1), we loop over all the vertices in that stage and update their shortest path distance based on the
shortest path distances of the vertices in the next stage (i+1). We update the shortest path distance of a vertex v in stage i as the minimum of the sum of its 
weight w(v,u) and the shortest path distance d(u) of all vertices u in stage i+1 that are reachable from v.
After we have processed all stages and all vertices, the final shortest path distance d(s) will contain the shortest path from s to t.


function multistage_shortest_path(graph, source, target, k) {
    // Initialize the shortest path distances
    let d = Array(graph.length).fill(Infinity);
    d[target] = 0;

    // Loop over each stage from k-1 to 1
    for (let i = k - 1; i > 0; i--) {
        // Loop over all vertices in the current stage
        for (let v = 0; v < graph.length; v++) {
            // Skip vertices not in the current stage
            if (graph[v][0] != i) {
                continue;
            }

            // Update the shortest path distance of the current vertex
            for (let u in graph[v][1]) {
                d[v] = Math.min(d[v], graph[v][1][u] + d[u]);
            }
        }
    }

    // Return the shortest path distance from source to target
    return d[source];
}

// Example graph
let graph = [
    [0, {}],
    [1, {3: 2, 4: 9}],
    [1, {3: 6, 4: 3}],
    [2, {4: 1}],
    [2, {5: 4}],
    [3, {5: 7}],
    [3, {6: 2}],
    [4, {5: 1, 6: 5}],
    [4, {6: 6}],
    [5, {}],
    [5, {}],
    [6, {}],
    [6, {}],
];

// Find the shortest path from vertex 0 to vertex 12
let shortest_path_distance = multistage_shortest_path(graph, 0, 12, 7);
console.log("Shortest path distance from vertex 0 to vertex 12:", shortest_path_distance);


Output
Shortest path distance from vertex 0 to vertex 12: 2147483647
In the above code, the graph variable represents a multistage graph with 13 vertices and 7 stages. Each tuple in the graph list contains a vertex’s stage number and a dictionary of its adjacent vertices and their weights.

We call the multistage_shortest_path function with the graph variable, the source vertex index (0), the target vertex index (12), and the number of stages (7). The function returns the shortest path distance from the source to the target vertex, which is printed to the console.

Time and Auxiliary Space
The time complexity of the multistage graph shortest path algorithm depends on the number of vertices and the number of stages in the graph. The outer loop iterates over the stages, which takes O(k) time. The inner loop iterates over the vertices in each stage, and for each vertex, it examines its adjacent vertices. Since the graph is represented as an adjacency list, this takes O(E) time, where E is the number of edges in the graph. Therefore, the total time complexity of the algorithm is O(kE).

The space complexity of the algorithm is O(V), where V is the number of vertices in the graph. This is because we store the shortest path distances for each vertex in a list of size V. Additionally, we store the graph as an adjacency list, which also requires O(V) space.



Shortest path in an unweighted graph
Last Updated : 24 May, 2024
Given an unweighted, undirected graph of V nodes and E edges, a source node S, and a destination node D, we need to find the shortest path from node S to node D in the graph.



Input: V = 8, E = 10, S = 0, D = 7, edges[][] = {{0, 1}, {1, 2}, {0, 3}, {3, 4}, {4, 7}, {3, 7}, {6, 7}, {4, 5}, {4, 6}, {5, 6}}
Output: 0 3 7
Explanation: The shortest path is 0 -> 3 -> 7.

Input: V = 8, E = 10, S = 2, D = 6, edges[][] = {{0, 1}, {1, 2}, {0, 3}, {3, 4}, {4, 7}, {3, 7}, {6, 7}, {4, 5}, {4, 6}, {5, 6}}
Output: 2 1 0 3 4 6
Explanation: The shortest path is 2 -> 1 -> 0 -> 3 – > 4 -> 6.


Approach:

The idea is to use a modified version of Breadth-First Search in which we keep storing the parent of a given vertex while doing the breadth-first search. We first initialize an array dist[0, 1, …., v-1] such that dist[i] stores the distance of vertex i from the source vertex and array par[0, 1, ….., v-1] such that par[i] represents the parent of the vertex i in the breadth-first search starting from the source. 

Now we get the length of the path from source to any other vertex from array dist[], and for printing the path from source to any vertex we can use array par[].

class ShortestPathBFS {
    static bfs(graph, S, par, dist) {
        const q = [];
        dist[S] = 0;
        q.push(S);

        while (q.length > 0) {
            const node = q.shift();

            for (const neighbor of graph[node]) {
                if (dist[neighbor] === Infinity) {
                    par[neighbor] = node;
                    dist[neighbor] = dist[node] + 1;
                    q.push(neighbor);
                }
            }
        }
    }

    static printShortestDistance(graph, S, D, V) {
        const par = Array(V).fill(-1);
        const dist = Array(V).fill(Infinity);
        ShortestPathBFS.bfs(graph, S, par, dist);

        if (dist[D] === Infinity) {
            console.log("Source and Destination are not connected");
            return;
        }

        const path = [];
        let currentNode = D;
        path.push(D);
        while (par[currentNode] !== -1) {
            path.push(par[currentNode]);
            currentNode = par[currentNode];
        }

        // Concatenate the path elements into a single string
        const pathString = path.reverse().join(" ");
        console.log(pathString);
    }

    static main() {
        // no. of vertices
        const V = 8;
        // Source and Destination vertex
        const S = 2, D = 6;
        // Edge list
        const edges = [
            [0, 1], [1, 2], [0, 3], [3, 4],
            [4, 7], [3, 7], [6, 7], [4, 5],
            [4, 6], [5, 6]
        ];

        // Array to store the graph as an adjacency list
        const graph = Array.from({ length: V }, () => []);

        for (const edge of edges) {
            graph[edge[0]].push(edge[1]);
            graph[edge[1]].push(edge[0]);
        }

        ShortestPathBFS.printShortestDistance(graph, S, D, V);
    }
}

// Run the main function
ShortestPathBFS.main();
	
	
Output
2 1 0 3 4 6 
Time Complexity: O(V + E), where V is the number of vertices and E is the number of edges.
Auxiliary Space: O(V)


Karp’s minimum mean (or average) weight cycle algorithm
Last Updated : 20 Feb, 2023
Given a directed and strongly connected graph with non-negative edge weights. We define the mean weight of a cycle as the summation of all the edge weights of the cycle divided by the no. of edges. Our task is to find the minimum mean weight among all the directed cycles of the graph.

Example: 

Input : Below Graph

Output : 1.66667

Method to find the smallest mean weight value cycle efficiently 

Step 1: Choose first vertex as source.

Step 2: Compute the shortest path to all other vertices 
        on a path consisting of k edges 0 <= k <= V 
        where V is number of vertices.
        This is a simple dp problem which can be computed 
        by the recursive solution
        dp[k][v] = min(dp[k][v], dp[k-1][u] + weight(u,v)
        where v is the destination and the edge(u,v) should
        belong to E

Step 3: For each vertex calculate max(dp[n][v]-dp[k][v])/(n-k) 
         where 0<=k<=n-1

Step 4: The minimum of the values calculated above is the 
        required answer.
        

<script>

// JavaScript program to find minimum 
// average weight of a cycle 
// in connected and directed graph. 

var V = 4; 

// a struct to represent
// edges 
class Edge 
{ 
	constructor(from, weight)
	{
		this.from = from; 
		this.weight = weight; 
	}
} 

// vector to store edges 
var edges = Array.from(Array(V), ()=>Array());

function addedge(u, v, w) 
{ 
edges[v].push(new Edge(u, w)); 
} 

// calculates the shortest path 
function shortestpath(dp) 
{ 
// initializing all distances 
// as -1 
for (var i = 0; i <= V; i++) 
	for (var j = 0; j < V; j++) 
	dp[i][j] = -1; 

// shortest distance from 
// first vertex to in itself 
// consisting of 0 edges 
dp[0][0] = 0; 

// filling up the dp table 
for (var i = 1; i <= V; i++) 
{ 
	for (var j = 0; j < V; j++) 
	{ 
	for (var k = 0; 
			k < edges[j].length; k++) 
	{ 
		if (dp[i - 1][ 
			edges[j][k].from] != -1) 
		{ 
		var curr_wt = dp[i - 1][
						edges[j][k].from] + 
						edges[j][k].weight; 
		if (dp[i][j] == -1) 
			dp[i][j] = curr_wt; 
		else
			dp[i][j] = Math.min(dp[i][j], 
								curr_wt); 
		} 
	} 
	} 
} 
} 

// Returns minimum value of 
// average weight of a cycle 
// in graph. 
function minAvgWeight() 
{ 
var dp = Array.from(Array(V+1), ()=>Array(V).fill(0))
shortestpath(dp); 

// array to store the 
// avg values 
var avg = Array(V).fill(0);

for (var i = 0; i < V; i++) 
	avg[i] = -1; 

// Compute average values for 
// all vertices using weights 
// of shortest paths store in dp. 
for (var i = 0; i < V; i++) 
{ 
	if (dp[V][i] != -1) 
	{ 
	for (var j = 0; j < V; j++) 
		if (dp[j][i] != -1) 
		avg[i] = Math.max(avg[i], 
						( dp[V][i] - 
							dp[j][i]) / 
							(V - j)); 
	} 
} 

// Find minimum value in avg[] 
var result = avg[0]; 

for (var i = 0; i < V; i++) 
	if (avg[i] != -1 && 
		avg[i] < result) 
	result = avg[i]; 

return result; 
} 

// Driver Code 
addedge(0, 1, 1); 
addedge(0, 2, 10); 
addedge(1, 2, 3); 
addedge(2, 3, 2); 
addedge(3, 1, 0); 
addedge(3, 0, 8); 
document.write(minAvgWeight().toFixed(5)); 


</script>
        	
        	
Output
1.66667
Here the graph with no cycle will return value as -1.

Time Complexity : The time complexity of the given program is O(V^3), where V is the number of vertices in the graph. This is because the program uses a nested loop to fill up the dp table, and the size of the dp table is V^2. The outermost loop runs V times, the middle loop runs V times, and the innermost loop can run up to V times in the worst case, giving a total time complexity of O(V^3). The other parts of the program have a lower time complexity and do not contribute significantly to the overall time complexity.

Space Complexity : The space complexity of the given  program is O(V^2), where V is the number of vertices in the graph. This is because the program creates a 2D array dp of size (V+1)xV, which requires O(V^2) space. Additionally, the program creates a vector of edges, which takes up O(E) space, where E is the number of edges in the graph. However, in this particular implementation, the number of edges is not directly stored, and it is not clear whether all edges are actually added to the vector. Therefore, the space complexity is mainly determined by the size of the dp array, which is O(V^2).        	

Find minimum weight cycle in an undirected graph
Last Updated : 21 Feb, 2023
Given a positive weighted undirected graph, find the minimum weight cycle in it.

Examples: 

Minimum weighted cycle is :


Minimum weighed cycle : 7 + 1 + 6 = 14 or 
                        2 + 6 + 2 + 4 = 14 
The idea is to use shortest path algorithm. We one by one remove every edge from the graph, then we find the shortest path between two corner vertices of it. We add an edge back before we process the next edge. 

1). create an empty vector 'edge' of size 'E'
   ( E total number of edge). Every element of 
   this vector is used to store information of 
   all the edge in graph info 

2) Traverse every edge edge[i] one - by - one 
    a). First remove 'edge[i]' from graph 'G'
    b). get current edge vertices which we just 
         removed from graph 
    c). Find the shortest path between them 
        "Using Dijkstra’s shortest path algorithm "
    d). To make a cycle we add the weight of the 
        removed edge to the shortest path.
    e). update min_weight_cycle  if needed 
3). return minimum weighted cycle


// Javascript program to find shortest weighted cycle in undirected graph
	let INF = 0x3f3f3f3f;

	class Edge {
		constructor(u, v, w) {
		this.u = u;
		this.v = v;
		this.weight = w;
		}
	}

	// weighted undirected Graph
	class Graph {
		constructor(V) {
		this.V = V;
		this.adj = Array.from(Array(V), () => new Array());
		this.edge = []; // used to store all edge information
		}


		//function add edge to graph
		addEdge(u, v, w) {
		this.adj[u].push([v, w]);
		this.adj[v].push([u, w]);

		// add Edge to edge list
		let e = new Edge(u, v, w);
		this.edge.push(e);
		}

		// function remove edge from undirected graph
		removeEdge(u, v, w) {
		let pos;
		for (let i = 0; i < this.adj[u].length; i++) {
			if (this.adj[u][i] == [v, w]) {
			pos = i;
			break;
			}
		}
		this.adj[u].splice(pos, 1);

		for (let i = 0; i < this.adj[v].length; i++) {
			if (this.adj[v][i] == [u, w]) {
			pos = i;
			break;
			}
		}
		this.adj[v].splice(pos, 1);
		}

		// find the shortest path from source to sink using
		// Dijkstra’s shortest path algorithm [ Time complexity
		// O(E logV )]
		ShortestPath(u, v) 
		{
		
		// Create a set to store vertices that are being
		// preprocessed
		let setds = new Set();

		// Create a vector for distances and initialize all
		// distances as infinite (INF)
		let dist = new Array(V);
		dist.fill(INF);

		// Insert source itself in Set and initialize its
		// distance as 0.
		setds.add([0, u]);
		dist[u] = 0;

		/* Looping till all shortest distance are finalized
			then setds will become empty */
		while (setds.size != 0) {
			// The first vertex in Set is the minimum distance
			// vertex, extract it from set.
			
			var it = setds.values();
			//get first entry:
			var first = it.next();
			//get value out of the iterator entry:
			var tmp = first.value;
			setds.delete(tmp);

			// vertex label is stored in second of pair (it
			// has to be done this way to keep the vertices
			// sorted distance (distance must be first item
			// in pair)
			let u = tmp[1];

			// 'i' is used to get all adjacent vertices of
			// a vertex
			
			for (let j in this.adj[u]) {
			let i = this.adj[u][j];
			// Get vertex label and weight of current adjacent
			// of u.
			let v = i[0];
			let weight = i[1];

			// If there is shorter path to v through u.
			if (dist[v] > dist[u] + weight) {
				/* If the distance of v is not INF then it must be in
							our set, so removing it and inserting again
							with updated less distance.
							Note : We extract only those vertices from Set
							for which distance is finalized. So for them,
							we would never reach here. */
				if (dist[v] != INF) setds.delete([dist[v], v]);

				// Updating distance of v
				dist[v] = dist[u] + weight;
				setds.add([dist[v], v]);
			}
			}
		}

		// return shortest path from current source to sink
		return dist[v];
		}

		// function return minimum weighted cycle
		FindMinimumCycle() {
		let min_cycle = Number.MAX_VALUE;
		let E = this.edge.length;
		for (let i = 0; i < E; i++) {
			// current Edge information
			let e = new Edge();
			e = this.edge[i];
			
			// get current edge vertices which we currently
			// remove from graph and then find shortest path
			// between these two vertex using Dijkstra’s
			// shortest path algorithm .
			this.removeEdge(e.u, e.v, e.weight);

			// minimum distance between these two vertices
			let distance = this.ShortestPath(e.u, e.v);

			// to make a cycle we have to add weight of
			// currently removed edge if this is the shortest
			// cycle then update min_cycle
			min_cycle = Math.min(min_cycle, distance + e.weight);

			// add current edge back to the graph
			this.addEdge(e.u, e.v, e.weight);
		}

		// return shortest cycle
		return min_cycle;
		}
	}

	// driver program to test above function

	let V = 9;
	let g = new Graph(V);

	// making above shown graph
	g.addEdge(0, 1, 4);
	g.addEdge(0, 7, 8);
	g.addEdge(1, 2, 8);
	g.addEdge(1, 7, 11);
	g.addEdge(2, 3, 7);
	g.addEdge(2, 8, 2);
	g.addEdge(2, 5, 4);
	g.addEdge(3, 4, 9);
	g.addEdge(3, 5, 14);
	g.addEdge(4, 5, 10);
	g.addEdge(5, 6, 2);
	g.addEdge(6, 7, 1);
	g.addEdge(6, 8, 6);
	g.addEdge(7, 8, 7);

	console.log(g.FindMinimumCycle());
	
	// This code is contributed by satwiksuman.


Output
14
Time Complexity: O( E ( E log V ) ) 

Space Complexity : O(V^2)

For every edge, we run Dijkstra’s shortest path algorithm so over all time complexity E2logV. 
In set 2 | we will discuss optimize the algorithm to find a minimum weight cycle in undirected graph. 



Kruskal’s Minimum Spanning Tree (MST) Algorithm
Last Updated : 05 Oct, 2023
A minimum spanning tree (MST) or minimum weight spanning tree for a weighted, connected, undirected graph is a spanning tree with a weight less than or equal to the weight of every other spanning tree. To learn more about Minimum Spanning Tree, refer to this article.

Introduction to Kruskal’s Algorithm:
Here we will discuss Kruskal’s algorithm to find the MST of a given weighted graph. 

In Kruskal’s algorithm, sort all edges of the given graph in increasing order. Then it keeps on adding new edges and nodes in the MST if the newly added edge does not form a cycle. It picks the minimum weighted edge at first and the maximum weighted edge at last. Thus we can say that it makes a locally optimal choice in each step in order to find the optimal solution. Hence this is a Greedy Algorithm.

How to find MST using Kruskal’s algorithm?
Below are the steps for finding MST using Kruskal’s algorithm:

1. Sort all the edges in non-decreasing order of their weight. 
2. Pick the smallest edge. Check if it forms a cycle with the spanning tree formed so far. If the cycle is not formed, include this edge. Else, discard it. 
3. Repeat step#2 until there are (V-1) edges in the spanning tree.

Step 2 uses the Union-Find algorithm to detect cycles. 
So we recommend reading the following post as a prerequisite. 
* Union-Find Algorithm | Set 1 (Detect Cycle in a Graph) 
* Union-Find Algorithm | Set 2 (Union By Rank and Path Compression)

<script> 
// JavaScript implementation of the krushkal's algorithm. 

function makeSet(parent,rank,n) 
{ 
	for(let i=0;i<n;i++) 
	{ 
		parent[i]=i; 
		rank[i]=0; 
	} 
} 

function findParent(parent,component) 
{ 
	if(parent[component]==component) 
		return component; 

	return parent[component] = findParent(parent,parent[component]); 
} 

function unionSet(u, v, parent, rank,n) 
{ 
	//this function unions two set on the basis of rank 
	//as shown below 
	u=findParent(parent,u); 
	v=findParent(parent,v); 

	if(rank[u]<rank[v]) 
	{ 
		parent[u]=v; 
	} 
	else if(rank[u]<rank[v]) 
	{ 
		parent[v]=u; 
	} 
	else
	{ 
		parent[v]=u; 
		rank[u]++;//since the rank increases if the ranks of two sets are same 
	} 
} 

function kruskalAlgo(n, edge) 
{ 
	//First we sort the edge array in ascending order 
	//so that we can access minimum distances/cost 
	edge.sort((a, b)=>{ 
		return a[2] - b[2]; 
	}) 
	//inbuilt quick sort function comes with stdlib.h 
	//go to https://www.geeksforgeeks.org/comparator-function-of-qsort-in-c/ 
	//if there is any doubt regarding the function 
	let parent = new Array(n); 
	let rank = new Array(n); 

	makeSet(parent,rank,n);//function to initialize parent[] and rank[] 

	let minCost=0;//to store the minimun cost 

	document.write("Following are the edges in the constructed MST"); 
	for(let i=0;i<n;i++) 
	{ 
		let v1=findParent(parent,edge[i][0]); 
		let v2=findParent(parent,edge[i][1]); 
		let wt=edge[i][2]; 

		if(v1!=v2)//if the parents are different that means they are in 
				//different sets so union them 
		{ 
			unionSet(v1,v2,parent,rank,n); 
			minCost+=wt; 
			document.write(edge[i][0] + " -- " + edge[i][1] + " == " + wt); 
		} 
	} 

	document.write("Minimum Cost Spanning Tree:",minCost); 
} 


//Here 5 is the number of edges, can be asked from the user 
//when making the graph through user input 
//3 represents the no of index positions for storing u --> v(adjacent vertices) 
//and its cost/distance; 
let edge = [ 
		[0,1,10], 
		[0,2,6], 
		[0,3,5], 
		[1,3,15], 
		[2,3,4] 
]; 

kruskalAlgo(5,edge); 

// The code is contributed by Arushi Jindal. 
</script>


Output
Following are the edges in the constructed MST
2 -- 3 == 4
0 -- 3 == 5
0 -- 1 == 10
Minimum Cost Spanning Tree: 19
Time Complexity: O(E * logE) or O(E * logV) 

Sorting of edges takes O(E * logE) time. 
After sorting, we iterate through all edges and apply the find-union algorithm. The find and union operations can take at most O(logV) time.
So overall complexity is O(E * logE + E * logV) time. 
The value of E can be at most O(V2), so O(logV) and O(logE) are the same. Therefore, the overall time complexity is O(E * logE) or O(E*logV)
Auxiliary Space: O(V + E), where V is the number of vertices and E is the number of edges in the graph.

This article is compiled by Aashish Barnwal and reviewed by the GeeksforGeeks team.

Prim’s Algorithm for Minimum Spanning Tree (MST)
Last Updated : 16 Feb, 2024
Introduction to Prim’s algorithm:
We have discussed Kruskal’s algorithm for Minimum Spanning Tree. Like Kruskal’s algorithm, Prim’s algorithm is also a Greedy algorithm. This algorithm always starts with a single node and moves through several adjacent nodes, in order to explore all of the connected edges along the way.

The algorithm starts with an empty spanning tree. The idea is to maintain two sets of vertices. The first set contains the vertices already included in the MST, and the other set contains the vertices not yet included. At every step, it considers all the edges that connect the two sets and picks the minimum weight edge from these edges. After picking the edge, it moves the other endpoint of the edge to the set containing MST. 

A group of edges that connects two sets of vertices in a graph is called cut in graph theory. So, at every step of Prim’s algorithm, find a cut, pick the minimum weight edge from the cut, and include this vertex in MST Set (the set that contains already included vertices).

How does Prim’s Algorithm Work? 
The working of Prim’s algorithm can be described by using the following steps:



Step 1: Determine an arbitrary vertex as the starting vertex of the MST.
Step 2: Follow steps 3 to 5 till there are vertices that are not included in the MST (known as fringe vertex).
Step 3: Find edges connecting any tree vertex with the fringe vertices.
Step 4: Find the minimum among these edges.
Step 5: Add the chosen edge to the MST if it does not form any cycle.
Step 6: Return the MST and exit

How to implement Prim’s Algorithm?
Follow the given steps to utilize the Prim’s Algorithm mentioned above for finding MST of a graph:

Create a set mstSet that keeps track of vertices already included in MST. 
Assign a key value to all vertices in the input graph. Initialize all key values as INFINITE. Assign the key value as 0 for the first vertex so that it is picked first. 
While mstSet doesn’t include all vertices 
	Pick a vertex u that is not there in mstSet and has a minimum key value. 
	Include u in the mstSet. 
	Update the key value of all adjacent vertices of u. To update the key values, iterate through all adjacent vertices. 
		For every adjacent vertex v, if the weight of edge u-v is less than the previous key value of v, update the key value as the weight of u-v.
		
The idea of using key values is to pick the minimum weight edge from the cut. The key values are used only for vertices that are not yet included in MST, the key value for these vertices indicates the minimum weight edges connecting them to the set of vertices included in MST.

Below is the implementation of the approach:

<script>

// Number of vertices in the graph 
let V = 5;

// A utility function to find the vertex with 
// minimum key value, from the set of vertices 
// not yet included in MST 
function minKey(key, mstSet) 
{ 
	// Initialize min value 
	let min = Number.MAX_VALUE, min_index; 

	for (let v = 0; v < V; v++) 
		if (mstSet[v] == false && key[v] < min) 
			min = key[v], min_index = v; 

	return min_index; 
} 

// A utility function to print the 
// constructed MST stored in parent[] 
function printMST(parent, graph) 
{ 
	document.write("Edge 	 Weight" + "<br>"); 
	for (let i = 1; i < V; i++) 
		document.write(parent[i] + "  - " + i + "  " + graph[i][parent[i]] + "<br>"); 
} 

// Function to construct and print MST for 
// a graph represented using adjacency 
// matrix representation 
function primMST(graph) 
{ 
	// Array to store constructed MST 
	let parent = []; 
	
	// Key values used to pick minimum weight edge in cut 
	let key = []; 
	
	// To represent set of vertices included in MST 
	let mstSet = []; 

	// Initialize all keys as INFINITE 
	for (let i = 0; i < V; i++) 
		key[i] = Number.MAX_VALUE, mstSet[i] = false; 

	// Always include first 1st vertex in MST. 
	// Make key 0 so that this vertex is picked as first vertex. 
	key[0] = 0; 
	parent[0] = -1; // First node is always root of MST 

	// The MST will have V vertices 
	for (let count = 0; count < V - 1; count++)
	{ 
		// Pick the minimum key vertex from the 
		// set of vertices not yet included in MST 
		let u = minKey(key, mstSet); 

		// Add the picked vertex to the MST Set 
		mstSet[u] = true; 

		// Update key value and parent index of 
		// the adjacent vertices of the picked vertex. 
		// Consider only those vertices which are not 
		// yet included in MST 
		for (let v = 0; v < V; v++) 

			// graph[u][v] is non zero only for adjacent vertices of m 
			// mstSet[v] is false for vertices not yet included in MST 
			// Update the key only if graph[u][v] is smaller than key[v] 
			if (graph[u][v] && mstSet[v] == false && graph[u][v] < key[v]) 
				parent[v] = u, key[v] = graph[u][v]; 
	} 

	// print the constructed MST 
	printMST(parent, graph); 
} 

// Driver code
	
let graph = [ [ 0, 2, 0, 6, 0 ], 
[ 2, 0, 3, 8, 5 ], 
[ 0, 3, 0, 0, 7 ], 
[ 6, 8, 0, 0, 9 ], 
[ 0, 5, 7, 9, 0 ] ]; 

// Print the solution 
primMST(graph); 


// This code is contributed by Dharanendra L V.
</script>


Difference between Prim’s and Kruskal’s algorithm for MST
Last Updated : 27 May, 2024
Minimum Spanning Tree (MST) is a fundamental concept in graph theory and has various applications in network design, clustering, and optimization problems. Two of the most commonly used algorithms to find the MST of a graph are Prim’s and Kruskal’s algorithms. Although both algorithms achieve the same goal, they do so in different ways. In this article we are going to explore the differences between them which can help in choosing the right algorithm for specific types of graphs and applications.

Prim’s Algorithm:
Prim’s algorithm is a greedy algorithm that builds the MST incrementally. It starts with a single vertex and grows the MST one edge at a time, always choosing the smallest edge that connects a vertex in the MST to a vertex outside the MST.

Steps of Prim’s Algorithm:
Initialization: Start with an arbitrary vertex and mark it as part of the MST.
Edge Selection: From the set of edges that connect vertices in the MST to vertices outside the MST, select the edge with the minimum weight.
Update: Add the selected edge and the connected vertex to the MST.
Repeat: Repeat the edge selection and update steps until all vertices are included in the MST.
Prim’s algorithm is typically implemented using a priority queue to efficiently select the minimum weight edge at each step.

Kruskal’s Algorithm:
Kruskal’s algorithm is also a greedy algorithm but takes a different approach. It begins with all the vertices and no edges, and it adds edges one by one in increasing order of weight, ensuring no cycles are formed until the MST is complete.



Steps of Kruskal’s Algorithm:
Initialization: Sort all the edges in the graph by their weight in non-decreasing order.
Edge Selection: Starting from the smallest edge, add the edge to the MST if it doesn’t form a cycle with the already included edges.
Cycle Detection: Use a union-find data structure to detect and prevent cycles.
Repeat: Continue adding edges until the MST contains exactly (V-1) edges, where V is the number of vertices.



Applications of Minimum Spanning Tree
Last Updated : 12 Oct, 2023
A Minimum Spanning Tree (MST) is a subset of the edges of a connected, undirected graph that connects all the vertices together, without any cycles and with the minimum possible total edge weight. It is a way to connect all the vertices in a graph in a way that minimizes the total weight of the edges in the tree.

MST is a fundamental problem with diverse applications. 

Network design

telephone, electrical, hydraulic, TV cable, computer, road 
The standard application is to a problem like phone network design. You have a business with several offices; you want to lease phone lines to connect them up with each other, and the phone company charges different amounts of money to connect different pairs of cities. You want a set of lines that connects all your offices with a minimum total cost. It should be a spanning tree, since if a network isn’t a tree you can always remove some edges and save money.


Approximation algorithms for NP-hard problems

traveling salesperson problem, Steiner tree 
A less obvious application is that the minimum spanning tree can be used to approximately solve the traveling salesman problem. A convenient formal way of defining this problem is to find the shortest path that visits each point at least once. 

Note that if you have a path visiting all points exactly once, it’s a special kind of tree. For instance in the example above, twelve of sixteen spanning trees are actually paths. If you have a path visiting some vertices more than once, you can always drop some edges to get a tree. So in general the MST weight is less than the TSP weight, because it’s a minimization over a strictly larger set. 

On the other hand, if you draw a path tracing around the minimum spanning tree, you trace each edge twice and visit all points, so the TSP weight is less than twice the MST weight. Therefore this tour is within a factor of two of optimal. 

Indirect applications

Max bottleneck paths 
LDPC codes for error correction 
Image registration with Renyi entropy 
Learning salient features for real-time face verification 
Reducing data storage in sequencing amino acids in a protein 
Model locality of particle interactions in turbulent fluid flows 
Autoconfig protocol for Ethernet bridging to avoid cycles in a network 
Cluster analysis 

k clustering problem can be viewed as finding an MST and deleting the k-1 most expensive edges.

Image segmentation: MSTs can be used in image segmentation to segment an image into different regions.

Bioinformatics: MSTs are used to construct phylogenetic trees in bioinformatics which represent the evolutionary relationship between different species.

Facility location: MSTs can be used to determine the optimal location of facilities, such as warehouses or power plants, in a network.

Geographic Information Systems(GIS): MSTs can be used in Geographic Information Systems (GIS) to create a map of a region with the minimum possible total distance between the locations.



Minimum cost to connect all cities
Last Updated : 06 Jan, 2023
There are n cities and there are roads in between some of the cities. Somehow all the roads are damaged simultaneously. We have to repair the roads to connect the cities again. There is a fixed cost to repair a particular road. Find out the minimum cost to connect all the cities by repairing roads. Input is in matrix(city) form, if city[i][j] = 0 then there is not any road between city i and city j, if city[i][j] = a > 0 then the cost to rebuild the path between city i and city j is a. Print out the minimum cost to connect all the cities. 
It is sure that all the cities were connected before the roads were damaged.

Examples: 

Input : {{0, 1, 2, 3, 4},
         {1, 0, 5, 0, 7},
         {2, 5, 0, 6, 0},
         {3, 0, 6, 0, 0},
         {4, 7, 0, 0, 0}};
Output : 10

Input : {{0, 1, 1, 100, 0, 0},
         {1, 0, 1, 0, 0, 0},
         {1, 1, 0, 0, 0, 0},
         {100, 0, 0, 0, 2, 2},
         {0, 0, 0, 2, 0, 2},
         {0, 0, 0, 2, 2, 0}};
Output : 106


Method: Here we have to connect all the cities by path which will cost us least. The way to do that is to find out the Minimum Spanning Tree(MST) of the map of the cities(i.e. each city is a node of the graph and all the damaged roads between cities are edges). And the total cost is the addition of the path edge values in the Minimum Spanning Tree.


<script>

// Javascript code to find out minimum cost
// path to connect all the cities

// Function to find out minimum valued node
// among the nodes which are not yet included
// in MST
function minnode(n, keyval,
				mstset)
{
	let mini = Number.MAX_VALUE;
	let mini_index = 0;
	
	// Loop through all the values of the nodes
	// which are not yet included in MST and find
	// the minimum valued one.
	for(let i = 0; i < n; i++)
	{
		if (mstset[i] == false &&
			keyval[i] < mini)
		{
			mini = keyval[i];
			mini_index = i;
		}
	}
	return mini_index;
}

// Function to find out the MST and
// the cost of the MST.
function findcost(n, city)
{
	
	// Array to store the parent node of a
	// particular node.
	let parent = Array(n).fill(0);
	
	// Array to store key value of each node.
	let keyval = Array(n).fill(0);
	
	// Boolean Array to hold bool values whether
	// a node is included in MST or not.
	let mstset = Array(n).fill(0);

	// Set all the key values to infinite and
	// none of the nodes is included in MST.
	for(let i = 0; i < n; i++)
	{
		keyval[i] = Number.MAX_VALUE;
		mstset[i] = false;
	}

	// Start to find the MST from node 0.
	// Parent of node 0 is none so set -1.
	// key value or minimum cost to reach
	// 0th node from 0th node is 0.
	parent[0] = -1;
	keyval[0] = 0;

	// Find the rest n-1 nodes of MST.
	for(let i = 0; i < n - 1; i++)
	{
		
		// First find out the minimum node
		// among the nodes which are not yet
		// included in MST.
		let u = minnode(n, keyval, mstset);
	
		// Now the uth node is included in MST.
		mstset[u] = true;
	
		// Update the values of neighbor
		// nodes of u which are not yet
		// included in MST.
		for(let v = 0; v < n; v++)
		{
			if (city[u][v] > 0 &&
				mstset[v] == false &&
				city[u][v] < keyval[v])
			{
				keyval[v] = city[u][v];
				parent[v] = u;
			}
		}
	}

	// Find out the cost by adding
	// the edge values of MST.
	let cost = 0;
	for(let i = 1; i < n; i++)
		cost += city[parent[i]][i];
		
	document.write(cost + "<br/>") ;
}

// driver code

		// Input 1
	let n1 = 5;
	let city1 =	 [[ 0, 1, 2, 3, 4 ],
					[ 1, 0, 5, 0, 7 ],
					[ 2, 5, 0, 6, 0 ],
					[ 3, 0, 6, 0, 0 ],
					[ 4, 7, 0, 0, 0 ]];
						
	findcost(n1, city1);
	
	// Input 2
	let n2 = 6;
	let city2 = [[ 0, 1, 1, 100, 0, 0 ],
					[ 1, 0, 1, 0, 0, 0 ],
					[ 1, 1, 0, 0, 0, 0 ],
					[ 100, 0, 0, 0, 2, 2 ],
					[ 0, 0, 0, 2, 0, 2 ],
					[ 0, 0, 0, 2, 2, 0 ]];
						
	findcost(n2, city2);
	
</script>



Output: 
10
106
 

Time Complexity: The outer loop(i.e. the loop to add new node to MST) runs n times and in each iteration of the loop it takes O(n) time to find the min node and O(n) time to update the neighboring nodes of u-th node. Hence the overall complexity is O(n2)

Auxiliary Space: O(n)

Total number of Spanning Trees in a Graph
Last Updated : 26 Mar, 2024
If a graph is a complete graph with n vertices, then total number of spanning trees is n(n-2) where n is the number of nodes in the graph. In complete graph, the task is equal to counting different labeled trees with n nodes for which have Cayley’s formula.

What if graph is not complete? 

Follow the given procedure:

STEP 1: Create Adjacency Matrix for the given graph. 
STEP 2: Replace all the diagonal elements with the degree of nodes. For eg. element at (1,1) position of adjacency matrix will be replaced by the degree of node 1, element at (2,2) position of adjacency matrix will be replaced by the degree of node 2, and so on. 
STEP 3: Replace all non-diagonal 1’s with -1. 
STEP 4: Calculate co-factor for any element. 
STEP 5: The cofactor that you get is the total number of spanning tree for that graph. 


const MAX = 100; 
const MOD = 1000000007; 

// Matrix Multiplication 
function multiply(A, B, C) { 
for (let i = 0; i < MAX; i++) { 
	for (let j = 0; j < MAX; j++) { 
	C[i][j] = 0; 
	for (let k = 0; k < MAX; k++) { 
		C[i][j] = (C[i][j] + (A[i][k] * B[k][j]) % MOD) % MOD; 
	} 
	} 
} 
} 

// Function to find Nth power of A 
function power(A, N, result) { 
let temp = new Array(MAX).fill().map(() => new Array(MAX).fill(0)); 
for (let i = 0; i < MAX; i++) { 
	result[i][i] = 1; 
} 
while (N > 0) { 
	if (N % 2 == 1) { 
	multiply(A, result, temp); 
	for (let i = 0; i < MAX; i++) { 
		for (let j = 0; j < MAX; j++) { 
		result[i][j] = temp[i][j]; 
		} 
	} 
	} 
	N = Math.floor(N / 2); 
	multiply(A, A, temp); 
	for (let i = 0; i < MAX; i++) { 
	for (let j = 0; j < MAX; j++) { 
		A[i][j] = temp[i][j]; 
	} 
	} 
} 
} 

// Function to find number of Spanning Trees in a Graph 
// using Matrix Chain Multiplication. 
function numOfSpanningTree(graph, V) { 
let result = new Array(MAX).fill().map(() => new Array(MAX).fill(0)); 
let temp = new Array(MAX).fill().map(() => new Array(MAX).fill(0)); 
// Create a copy of graph as the Adjacency matrix 
// will be changed during the process 
for (let i = 0; i < V; i++) { 
	for (let j = 0; j < V; j++) { 
	temp[i][j] = graph[i][j]; 
	} 
} 
// Find (V-2)th power of Adjacency matrix 
power(temp, V - 2, result); 
let ans = 0; 
// Find sum of all elements in (V-2)th power 
for (let i = 0; i < V; i++) { 
	for (let j = 0; j < V; j++) { 
	ans = (ans + result[i][j]) % MOD; 
	} 
} ans = ans+ans; 
return ans; 
} 

// Driver program 
// Let us create the following graph 
// 2 <-> 3 
// | | 
// 0 <-1-> 1 
const V = 4; // Number of vertices in graph 
const E = 5; // Number of edges in graph 
const graph = [[0, 1, 1, 1], [1, 0, 1, 1], [1, 1, 0, 1], [1, 1, 1, 0]]; 
console.log(numOfSpanningTree(graph, V)); 


Output
72
Time Complexity: The given program uses the Matrix Chain Multiplication algorithm to find the number of spanning trees in a given graph. The algorithm works by computing the (V-2)th power of the adjacency matrix of the graph, where V is the number of vertices in the graph. The number of spanning trees in the graph is equal to the sum of all the entries in the resulting matrix.

The time complexity of the program is determined by the matrix multiplication and exponentiation operations. The matrix multiplication operation takes O(V^3) time, and it is performed N times, where N is the power to which the adjacency matrix is raised. Since N can be as large as V-2, the total time complexity of the program is O(V^3 * log N).

Space Complexity:

The space complexity of the program is determined by the size of the adjacency matrix and the result matrix. Since the matrices are of size VxV, the space complexity of the program is O(V^2). In addition, there are some temporary matrices created during the matrix multiplication and exponentiation operations, but they are of the same size as the input matrices and do not contribute significantly to the space complexity.

Overall, the program is efficient for finding the number of spanning trees in small to medium-sized graphs. However, for large graphs, the time and space complexity of the program may become a bottleneck, and alternative algorithms may be more appropriate.

NOTE: 

Cayley’s formula  is a special case of Kirchhoff’s theorem because, in a complete graph of n nodes, the determinant is equal to nn-2


Minimum Product Spanning Tree
Last Updated : 20 Feb, 2023
Given a connected and undirected graph, a spanning tree of that graph is a subgraph that is a tree and connects all the vertices together. A single graph can have many different spanning trees. A minimum product spanning tree for a weighted, connected, and undirected graph is a spanning tree with a weight product less than or equal to the weight product of every other spanning tree. The weight product of a spanning tree is the product of weights corresponding to each edge of the spanning tree. All weights of the given graph will be positive for simplicity.

Minimum Product that we can obtain is 
180 for above graph by choosing edges 
0-1, 1-2, 0-3 and 1-4
This problem can be solved using standard minimum spanning tree algorithms like Kruskal (https://www.geeksforgeeks.org/kruskals-minimum-spanning-tree-algorithm-greedy-algo-2/)and prim’s algorithm, but we need to modify our graph to use these algorithms. Minimum spanning tree algorithms tries to minimize the total sum of weights, here we need to minimize the total product of weights. We can use the property of logarithms to overcome this problem. 

As we know, 



  log(w1* w2 * w3 * …. * wN) = 
     log(w1) + log(w2) + log(w3) ….. + log(wN)

We can replace each weight of the graph by its log value, then we apply any minimum spanning tree algorithm which will try to minimize the sum of log(wi) which in turn minimizes the weight product. 

In the below code first, we have constructed the log graph from the given input graph, then that graph is given as input to prim’s MST algorithm, which will minimize the total sum of weights of the tree. Since weights of the modified graph are logarithms of the actual input graph, we actually minimize the product of weights of the spanning tree.  


<script>
// A Javascript program for getting minimum product
// spanning tree The program is for adjacency matrix
// representation of the graph

// Number of vertices in the graph
let V = 5;


// A utility function to find the vertex with minimum
	// key value, from the set of vertices not yet included
	// in MST
function minKey(key,mstSet)
{
	// Initialize min value
		let min = Number.MAX_VALUE, min_index = 0;

		for (let v = 0; v < V; v++) {
			if (mstSet[v] == false && key[v] < min) {
				min = key[v];
				min_index = v;
			}
		}
		return min_index;
}

// A utility function to print the constructed MST
	// stored in parent[] and print Minimum Obtainable
	// product
function printMST(parent,n,graph)
{
	document.write("Edge Weight<br>");
		let minProduct = 1;
		for (let i = 1; i < V; i++) {
			document.write( parent[i]+" - "+ i+" " +graph[i][parent[i]]+"<br>");

			minProduct *= graph[i][parent[i]];
		}
		document.write("Minimum Obtainable product is ",
						minProduct+"<br>");
}

// Function to construct and print MST for a graph
	// represented using adjacency matrix representation
	// inputGraph is sent for printing actual edges and
	// logGraph is sent for actual MST operations
function primMST(inputGraph,logGraph)
{
	let parent = new Array(V); // Array to store constructed MST
		let key = new Array(V); // Key values used to pick minimum
		// weight edge in cut
		let mstSet = new Array(V); // To represent set of vertices not
		// yet included in MST

		// Initialize all keys as INFINITE
		for (let i = 0; i < V; i++) {
			key[i] = Number.MAX_VALUE;
			mstSet[i] = false;
		}
		// Always include first 1st vertex in MST.
		key[0] = 0; // Make key 0 so that this vertex is
		// picked as first vertex
		parent[0] = -1; // First node is always root of MST

		// The MST will have V vertices
		for (let count = 0; count < V - 1; count++) {
			// Pick the minimum key vertex from the set of
			// vertices not yet included in MST
			let u = minKey(key, mstSet);

			// Add the picked vertex to the MST Set
			mstSet[u] = true;

			// Update key value and parent index of the
			// adjacent vertices of the picked vertex.
			// Consider only those vertices which are not yet
			// included in MST
			for (let v = 0; v < V; v++) // logGraph[u][v] is non zero only for
			// adjacent vertices of m mstSet[v] is false
			// for vertices not yet included in MST
			// Update the key only if logGraph[u][v] is
			// smaller than key[v]
			{
				if (logGraph[u][v] > 0
					&& mstSet[v] == false
					&& logGraph[u][v] < key[v]) {

					parent[v] = u;
					key[v] = logGraph[u][v];
				}
			}
		}

		// print the constructed MST
		printMST(parent, V, inputGraph);
}

// Method to get minimum product spanning tree
function minimumProductMST(graph)
{
	let logGraph = new Array(V);

		// Constructing logGraph from original graph
		for (let i = 0; i < V; i++) {
			logGraph[i]=new Array(V);
			for (let j = 0; j < V; j++) {
				if (graph[i][j] > 0) {
					logGraph[i][j] = Math.log(graph[i][j]);
				}
				else {
					logGraph[i][j] = 0;
				}
			}
		}

		// Applying standard Prim's MST algorithm on
		// Log graph.
		primMST(graph, logGraph);
}

// Driver code
/* Let us create the following graph
		2 3
	(0)--(1)--(2)
		| / \ |
	6| 8/ \5 |7
		| /	 \ |
	(3)-------(4)
			9		 */
		let graph = [
			[ 0, 2, 0, 6, 0 ],
			[ 2, 0, 3, 8, 5 ],
			[ 0, 3, 0, 0, 7 ],
			[ 6, 8, 0, 0, 9 ],
			[ 0, 5, 7, 9, 0 ],
		];

		// Print the solution
		minimumProductMST(graph);

// This code is contributed by rag2127
</script>

Output: 

Edge   Weight
0 - 1    2 
1 - 2    3 
0 - 3    6 
1 - 4    5 
Minimum Obtainable product is 180
The time complexity of this algorithm is O(V2) as there are two nested for loops which iterate over all the vertices. 

The space complexity of this algorithm is O(V2), as we are using a 2-D array of size V x V to store the input graph.




Reverse Delete Algorithm for Minimum Spanning Tree
Last Updated : 04 Aug, 2023
Reverse Delete algorithm is closely related to Kruskal’s algorithm. In Kruskal’s algorithm what we do is : Sort edges by increasing order of their weights. After sorting, we one by one pick edges in increasing order. We include current picked edge if by including this in spanning tree not form any cycle until there are V-1 edges in spanning tree, where V = number of vertices.

In Reverse Delete algorithm, we sort all edges in decreasing order of their weights. After sorting, we one by one pick edges in decreasing order. We include current picked edge if excluding current edge causes disconnection in current graph. The main idea is delete edge if its deletion does not lead to disconnection of graph.

The Algorithm :

1. Sort all edges of graph in non-increasing order of edge weights.
2. Initialize MST as original graph and remove extra edges using step 3.
3. Pick highest weight edge from remaining edges and check if deleting the edge disconnects the graph   or not.
 	If disconnects, then we don’t delete the edge.
	Else we delete the edge and continue. 
	
	
// Javascript program to find Minimum Spanning Tree
// of a graph using Reverse Delete Algorithm

// Graph class represents a directed graph
// using adjacency list representation
class Graph {

	// Constructor
	constructor(V) {
		this.V = V;
		this.adj = [];
		this.edges = [];
		for (let i = 0; i < V; i++) {
			this.adj[i] = [];
		}
	}
	
	// function to add an edge to graph
	addEdge(u, v, w) {
		this.adj[u].push(v);// Add w to v’s list.
		this.adj[v].push(u);// Add w to v’s list.
		this.edges.push([w, [u, v]]);
	}

	DFS(v, visited) {
		// Mark the current node as visited and print it
		visited[v] = true;
		for (const i of this.adj[v]) {
			if (!visited[i]) {
				this.DFS(i, visited);
			}
		}
	}

	// Returns true if given graph is connected, else false
	isConnected() {
		const visited = [];
		for (let i = 0; i < this.V; i++) {
			visited[i] = false;
		}
		
		// Find all reachable vertices from first vertex
		this.DFS(0, visited);
		
		// If set of reachable vertices includes all,
		// return true.
		for (let i = 1; i < this.V; i++) {
			if (!visited[i]) {
				return false;
			}
		}
		return true;
	}

	// This function assumes that edge (u, v)
	// exists in graph or not,
	reverseDeleteMST() {
	
		// Sort edges in increasing order on basis of cost
		this.edges.sort((a, b) => a[0] - b[0]);
		
		let mstWt = 0;// Initialize weight of MST
		
		console.log("Edges in MST");
		
		// Iterate through all sorted edges in
		// decreasing order of weights
		for (let i = this.edges.length - 1; i >= 0; i--) {
			const [u, v] = this.edges[i][1];
			
			// Remove edge from undirected graph
			this.adj[u] = this.adj[u].filter(x => x !== v);
			this.adj[v] = this.adj[v].filter(x => x !== u);
			
			// Adding the edge back if removing it
			// causes disconnection. In this case this 
			// edge becomes part of MST.
			if (!this.isConnected()) {
				this.adj[u].push(v);
				this.adj[v].push(u);
				
				// This edge is part of MST
				console.log(`(${u}, ${v})`);
				mstWt += this.edges[i][0];
			}
		}
		console.log(`Total weight of MST is ${mstWt}`);
	}
}

// Driver code
function main()
{

	// create the graph given in above figure
	var V = 9;
	var g = new Graph(V);

	// making above shown graph
	g.addEdge(0, 1, 4);
	g.addEdge(0, 7, 8);
	g.addEdge(1, 2, 8);
	g.addEdge(1, 7, 11);
	g.addEdge(2, 3, 7);
	g.addEdge(2, 8, 2);
	g.addEdge(2, 5, 4);
	g.addEdge(3, 4, 9);
	g.addEdge(3, 5, 14);
	g.addEdge(4, 5, 10);
	g.addEdge(5, 6, 2);
	g.addEdge(6, 7, 1);
	g.addEdge(6, 8, 6);
	g.addEdge(7, 8, 7);

	g.reverseDeleteMST();
}
main();


Output
Edges in MST
(3, 4) 
(0, 7) 
(2, 3) 
(2, 5) 
(0, 1) 
(5, 6) 
(2, 8) 
(6, 7) 
Total weight of MST is 37
Time complexity: O((E*(V+E)) + E log E) where E is the number of edges.

Space complexity: O(V+E) where V is the number of vertices and E is the number of edges. We are using adjacency list to store the graph, so we need space proportional to O(V+E).

Notes : 

The above implementation is a simple/naive implementation of Reverse Delete algorithm and can be optimized to O(E log V (log log V)3) [Source : Wiki]. But this optimized time complexity is still less than Prim and Kruskal Algorithms for MST.
The above implementation modifies the original graph. We can create a copy of the graph if original graph must be retained.


Boruvka’s algorithm | Greedy Algo-9
Last Updated : 17 Mar, 2023
We have discussed the following topics on Minimum Spanning Tree.
Applications of Minimum Spanning Tree Problem 
Kruskal’s Minimum Spanning Tree Algorithm 
Prim’s Minimum Spanning Tree Algorithm
In this post, Boruvka’s algorithm is discussed. Like Prim’s and Kruskal’s, Boruvka’s algorithm is also a Greedy algorithm. Below is a complete algorithm.

1) Input is a connected, weighted and un-directed graph.
2) Initialize all vertices as individual components (or sets).
3) Initialize MST as empty.
4) While there are more than one components, do following
   for each component.
      a)  Find the closest weight edge that connects this 
          component to any other component.
      b)  Add this closest edge to MST if not already added.  
5) Return MST.
Below is the idea behind the above algorithm (The idea is the same as Prim’s MST algorithm). 
A spanning tree means all vertices must be connected. So the two disjoint subsets (discussed above) of vertices must be connected to make a Spanning Tree. And they must be connected with the minimum weight edge to make it a Minimum Spanning Tree.

// Boruvka's algorithm to find Minimum Spanning
// Tree of a given connected, undirected and weighted graph

// Class to represent a graph
class Graph {
	constructor(vertices) {
		this.V = vertices; // No. of vertices
		this.graph = []; // default dictionary to store graph
	}

	// function to add an edge to graph
	addEdge(u, v, w) {
		this.graph.push([u, v, w]);
	}

	// A utility function to find set of an element i
	// (uses path compression technique)
	find(parent, i) {
		if (parent[i] === i) {
			return i;
		}
		return this.find(parent, parent[i]);
	}
	
	// A function that does union of two sets of x and y
	// (uses union by rank)
	union(parent, rank, x, y) {
		const xroot = this.find(parent, x);
		const yroot = this.find(parent, y);

		// Attach smaller rank tree under root of high rank tree
		// (Union by Rank)
		if (rank[xroot] < rank[yroot]) {
			parent[xroot] = yroot;
		} else if (rank[xroot] > rank[yroot]) {
			parent[yroot] = xroot;
		}
		
		// If ranks are same, then make one as root and increment
		// its rank by one
		else {
			parent[yroot] = xroot;
			rank[xroot] += 1;
		}
	}

	//The main function to construct MST using Kruskal's algorithm
	boruvkaMST() {
		const parent = [];
		
		// An array to store index of the cheapest edge of
		// subset. It store [u,v,w] for each component
		const rank = [];
		const cheapest = [];

		// Initially there are V different trees.
		// Finally there will be one tree that will be MST
		let numTrees = this.V;
		let MSTweight = 0;

		// Create V subsets with single elements
		for (let node = 0; node < this.V; node++) {
			parent.push(node);
			rank.push(0);
			cheapest[node] = -1;
		}

		// Keep combining components (or sets) until all
		// components are not combined into single MST
		while (numTrees > 1) {
		
			// Traverse through all edges and update
			// cheapest of every component
			for (let i = 0; i < this.graph.length; i++) {
			
				// Find components (or sets) of two corners
				// of current edge
				const [u, v, w] = this.graph[i];
				const set1 = this.find(parent, u);
				const set2 = this.find(parent, v);

				// If two corners of current edge belong to
				// same set, ignore current edge. Else check if 
				// current edge is closer to previous
				// cheapest edges of set1 and set2
				if (set1 !== set2) {
					if (cheapest[set1] === -1 || cheapest[set1][2] > w) {
						cheapest[set1] = [u, v, w];
					}

					if (cheapest[set2] === -1 || cheapest[set2][2] > w) {
						cheapest[set2] = [u, v, w];
					}
				}
			}

			// Consider the above picked cheapest edges and add them
			// to MST
			for (let node = 0; node < this.V; node++) {
			
				// Check if cheapest for current set exists
				if (cheapest[node] !== -1) {
					const [u, v, w] = cheapest[node];
					const set1 = this.find(parent, u);
					const set2 = this.find(parent, v);

					if (set1 !== set2) {
						MSTweight += w;
						this.union(parent, rank, set1, set2);
						console.log(`Edge ${u}-${v} with weight ${w} included in MST`);
						numTrees--;
					}
				}
			}

			for (let node = 0; node < this.V; node++) {
			
				// reset cheapest array
				cheapest[node] = -1;
			}
		}

		console.log(`Weight of MST is ${MSTweight}`);
	}
}

let g = new Graph(4);
g.addEdge(0, 1, 10);
g.addEdge(0, 2, 6);
g.addEdge(0, 3, 5);
g.addEdge(1, 3, 15);
g.addEdge(2, 3, 4);

g.boruvkaMST();

// This code is contributed by prajwal kandekar
	
	
Output
Edge 0-3 with weight 5 included in MST
Edge 0-1 with weight 10 included in MST
Edge 2-3 with weight 4 included in MST
Weight of MST is 19
Interesting Facts about Boruvka’s algorithm: 

Time Complexity of Boruvka’s algorithm is O(E log V) which is the same as Kruskal’s and Prim’s algorithms.
Boruvka’s algorithm is used as a step in a faster randomized algorithm that works in linear time O(E).
Boruvka’s algorithm is the oldest minimum spanning tree algorithm that was discovered by Boruvka in 1926, long before computers even existed. The algorithm was published as a method of constructing an efficient electricity network.
Space complexity: The space complexity of Boruvka’s algorithm is O(V).

Exercise: 
The above code assumes that the input graph is connected and it fails if a disconnected graph is given. Extend the above algorithm so that it works for a disconnected graph also and produces a forest.

	