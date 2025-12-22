## Estruturas de Dados

### Pilha

Last Updated : 06 Jun, 2024
Stack Data Structure is a linear data structure that follows LIFO (Last In First Out) Principle , so the last element inserted is the first to be popped out. In this article, we will cover all the basics of Stack, Operations on Stack, its implementation, advantages, disadvantages which will help you solve all the problems based on Stack.

To implement the stack, it is required to maintain the pointer to the top of the stack , which is the last element to be inserted because we can access the elements only on the top of the stack.

LIFO(Last In First Out) Principle in Stack Data Structure:
This strategy states that the element that is inserted last will come out first. You can take a pile of plates kept on top of each other as a real-life example. The plate which we put last is on the top and since we remove the plate that is at the top, we can say that the plate that was put last comes out first.

Representation of Stack Data Structure:
Stack follows LIFO (Last In First Out) Principle so the element which is pushed last is popped first.

Types of Stack Data Structure:
Fixed Size Stack : As the name suggests, a fixed size stack has a fixed size and cannot grow or shrink dynamically. If the stack is full and an attempt is made to add an element to it, an overflow error occurs. If the stack is empty and an attempt is made to remove an element from it, an underflow error occurs.
Dynamic Size Stack : A dynamic size stack can grow or shrink dynamically. When the stack is full, it automatically increases its size to accommodate the new element, and when the stack is empty, it decreases its size. This type of stack is implemented using a linked list, as it allows for easy resizing of the stack.
Basic Operations on Stack Data Structure:
In order to make manipulations in a stack, there are certain operations provided to us.

push() to insert an element into the stack
pop() to remove an element from the stack
top() Returns the top element of the stack.
isEmpty() returns true if stack is empty else false.
isFull() returns true if the stack is full else false.
Push Operation in Stack Data Structure:
Adds an item to the stack. If the stack is full, then it is said to be an Overflow condition.

Algorithm for Push Operation:

Before pushing the element to the stack, we check if the stack is full .
If the stack is full (top == capacity-1) , then Stack Overflows and we cannot insert the element to the stack.
Otherwise, we increment the value of top by 1 (top = top + 1) and the new value is inserted at top position .
The elements can be pushed into the stack till we reach the capacity of the stack.

Pop Operation in Stack Data Structure:
Removes an item from the stack. The items are popped in the reversed order in which they are pushed. If the stack is empty, then it is said to be an Underflow condition.

Algorithm for Pop Operation:

Before popping the element from the stack, we check if the stack is empty .
If the stack is empty (top == -1), then Stack Underflows and we cannot remove any element from the stack.
Otherwise, we store the value at top, decrement the value of top by 1 (top = top – 1) and return the stored top value.
Pop-Operation-in-Stack-(1)
Top or Peek Operation in Stack Data Structure:
Returns the top element of the stack.

Algorithm for Top Operation:

Before returning the top element from the stack, we check if the stack is empty.
If the stack is empty (top == -1), we simply print “Stack is empty”.
Otherwise, we return the element stored at index = top .
Top-or-Peek-Operation-in-Stack-(1)
isEmpty Operation in Stack Data Structure:
Returns true if the stack is empty, else false.

Algorithm for isEmpty Operation:

Check for the value of top in stack.
If (top == -1) , then the stack is empty so return true .
Otherwise, the stack is not empty so return false .
isEmpty-Operation-in-Stack-(1)
isFull Operation in Stack Data Structure:
Returns true if the stack is full, else false.

Algorithm for isFull Operation:

Check for the value of top in stack.
If (top == capacity-1), then the stack is full so return true.
Otherwise, the stack is not full so return false.
isFull-Operation-in-Stack-(1)
Implementation of Stack Data Structure:
The basic operations that can be performed on a stack include push, pop, and peek. There are two ways to implement a stack –

Using Array
Using Linked List
In an array-based implementation, the push operation is implemented by incrementing the index of the top element and storing the new element at that index. The pop operation is implemented by returning the value stored at the top index and then decrementing the index of the top element.

In a linked list-based implementation, the push operation is implemented by creating a new node with the new element and setting the next pointer of the current top node to the new node. The pop operation is implemented by setting the next pointer of the current top node to the next node and returning the value of the current top node.

Implementation of Stack Data Structure using Array:

/* javascript program to implement basic stack
operations 
*/
 var t = -1;
      var MAX = 1000;
    var a = Array(MAX).fill(0); // Maximum size of Stack

    function isEmpty() {
        return (t < 0);
    }

    function push(x) {
        if (t >= (MAX - 1)) {
            console.log("Stack Overflow");
            return false;
        } else {
        t+=1;
            a[t] = x;
            
            console.log(x + " pushed into stack<br/>");
            return true;
        }
    }

    function pop() {
        if (t < 0) {
           console.log("Stack Underflow");
            return 0;
        } else {
            var x = a[t];
            t-=1;
            return x;
        }
    }

    function peek() {
        if (t < 0) {
            console.log("Stack Underflow");
            return 0;
        } else {
            var x = a[t];
            return x;
        }
    }

    function print() {
        for (i = t; i > -1; i--) {
            console.log(" " + a[i]);
        }
    }

        push(10);
        push(20);
        push(30);
        console.log(pop() + " Popped from stack");
        console.log("<br/>Top element is :" + peek());
        console.log("<br/>Elements present in stack : ");
        print();

// This code is contributed by Rajput-Ji 


Output
10 pushed into stack
20 pushed into stack
30 pushed into stack
30 Popped from stack
Top element is : 20
Elements present in stack : 20 10 
Advantages of Array Implementation:

Easy to implement.
Memory is saved as pointers are not involved.
Disadvantages of Array Implementation:

It is not dynamic i.e., it doesn’t grow and shrink depending on needs at runtime. [But in case of dynamic sized arrays like vector in C++, list in Python, ArrayList in Java, stacks can grow and shrink with array implementation as well].
The total size of the stack must be defined beforehand.


Implementation of Stack Data Structure using Linked List:



<script>
// javascript Code for Linked List Implementation

var root;

     class StackNode {

        constructor(data) {
            this.data = data;
            this.next = null;
        }
    }

     function isEmpty() {
        if (root == null) {
            return true;
        } else
            return false;
    }

     function push(data) {
        var newNode = new StackNode(data);

        if (root == null) {
            root = newNode;
        } else {
            var temp = root;
            root = newNode;
            newNode.next = temp;
        }
        document.write(data + " pushed to stack<br/>");
    }

     function pop() {
        var popped = Number.MIN_VALUE;
        if (root == null) {
            document.write("Stack is Empty");
        } else {
            popped = root.data;
            root = root.next;
        }
        return popped;
    }

     function peek() {
        if (root == null) {
            document.write("Stack is empty");
            return Number.MIN_VALUE;
        } else {
            return root.data;
        }
    }

    // Driver code
        push(10);
        push(20);
        push(30);

        document.write(pop() + " popped from stack<br/>");

        document.write("Top element is " + peek());

// This code is contributed by Rajput-Ji 
</script>


Output
10 pushed to stack
20 pushed to stack
30 pushed to stack
30 popped from stack
Top element is 20
Elements present in stack : 20 10 
Advantages of Linked List implementation:

The linked list implementation of a stack can grow and shrink according to the needs at runtime.
It is used in many virtual machines like JVM.
Disadvantages of Linked List implementation:

Requires extra memory due to the involvement of pointers.
Random accessing is not possible in stack.

Advantages of Stack Data Structure:
Simplicity: Stacks are a simple and easy-to-understand data structure, making them suitable for a wide range of applications.
Efficiency: Push and pop operations on a stack can be performed in constant time (O(1)) , providing efficient access to data.
Last-in, First-out (LIFO): Stacks follow the LIFO principle, ensuring that the last element added to the stack is the first one removed. This behavior is useful in many scenarios, such as function calls and expression evaluation.
Limited memory usage: Stacks only need to store the elements that have been pushed onto them, making them memory-efficient compared to other data structures.

Disadvantages of Stack Data Structure:
Limited access: Elements in a stack can only be accessed from the top, making it difficult to retrieve or modify elements in the middle of the stack.
Potential for overflow: If more elements are pushed onto a stack than it can hold, an overflow error will occur, resulting in a loss of data.
Not suitable for random access: Stack s do not allow for random access to elements, making them unsuitable for applications where elements need to be accessed in a specific order.
Limited capacity: Stacks have a fixed capacity, which can be a limitation if the number of elements that need to be stored is unknown or highly variable.

Applications of Stack Data Structure:
Infix to Postfix /Prefix conversion
Redo-undo features at many places like editors, photoshop.
Forward and backward features in web browsers
In Memory management, any modern computer uses a stack as the primary management for a running purpose. Each program that is running in a computer system has its own memory allocations.
Stack also helps in implementing function call in computers. The last called function is always completed first.




### Applications, Advantages and Disadvantages of Stack
Last Updated : 05 Mar, 2024
A stack is a linear data structure in which the insertion of a new element and removal of an existing element takes place at the same end represented as the top of the stack.


Applications of Stacks:

* Function calls: Stacks are used to keep track of the return addresses of function calls, allowing the program to return to the correct location after a function has finished executing.
* Recursion: Stacks are used to store the local variables and return addresses of recursive function calls, allowing the program to keep track of the current state of the recursion.
* Expression evaluation: Stacks are used to evaluate expressions in postfix notation (Reverse Polish Notation).
* Syntax parsing: Stacks are used to check the validity of syntax in programming languages and other formal languages.
* Memory management: Stacks are used to allocate and manage memory in some operating systems and programming languages.

Advantages of Stacks:

* Simplicity: Stacks are a simple and easy-to-understand data structure, making them suitable for a wide range of applications.
* Efficiency: Push and pop operations on a stack can be performed in constant time (O(1)), providing efficient access to data.
* Last-in, First-out (LIFO): Stacks follow the LIFO principle, ensuring that the last element added to the stack is the first one removed. This behavior is useful in many scenarios, such as function calls and expression evaluation.
* Limited memory usage: Stacks only need to store the elements that have been pushed onto them, making them memory-efficient compared to other data structures.

Disadvantages of Stacks:
* Limited access: Elements in a stack can only be accessed from the top, making it difficult to retrieve or modify elements in the middle of the stack.
* Potential for overflow: If more elements are pushed onto a stack than it can hold, an overflow error will occur, resulting in a loss of data.
* Not suitable for random access: Stacks do not allow for random access to elements, making them unsuitable for applications where elements need to be accessed in a specific order.
* Limited capacity: Stacks have a fixed capacity, which can be a limitation if the number of elements that need to be stored is unknown or highly variable.


### Queue Data Structure
Last Updated : 11 May, 2024
A Queue Data Structure is a fundamental concept in computer science used for storing and managing data in a specific order. It follows the principle of “First in, First out” (FIFO), where the first element added to the queue is the first one to be removed. Queues are commonly used in various algorithms and applications for their simplicity and efficiency in managing data flow.

Basic Operations of Queue Data Structure
Enqueue (Insert): Adds an element to the rear of the queue.
Dequeue (Delete): Removes and returns the element from the front of the queue.
Peek: Returns the element at the front of the queue without removing it.
Empty: Checks if the queue is empty.
Full: Checks if the queue is full.

Applications of Queue
Task scheduling in operating systems
Data transfer in network communication
Simulation of real-world systems (e.g., waiting lines)
Priority queues for event processing queues for event processing

```javascript
<script>

// Javascript program to implement a queue using an array
class Queue{
    
constructor(c)
{
    this.front = this.rear = 0;
    this.capacity = c;
    this.queue = new Array(this.capacity);
}

// Function to insert an element
// at the rear of the queue
queueEnqueue(data)
{
    
    // Check queue is full or not
    if (this.capacity == this.rear) 
    {
        document.write("<br>Queue is full<br>");
        return;
    }

    // insert element at the rear
    else
    {
        this.queue[this.rear] = data;
        this.rear++;
    }
    return;
}

// Function to delete an element
// from the front of the queue
queueDequeue()
{
    
    // If queue is empty
    if (this.front == this.rear)
    {
        document.write("<br>Queue is empty<br>");
        return;
    }

    // Shift all the elements from index 2 till rear
    // to the right by one
    else 
    {
        for(let i = 0; i < this.rear - 1; i++) 
        {
            this.queue[i] = this.queue[i + 1];
        }

        // Store 0 at rear indicating there's no element
        if (this.rear < this.capacity)
            this.queue[this.rear] = 0;

        // Decrement rear
        this.rear--;
    }
    return;
}

// Print queue elements
queueDisplay()
{
    let i;
    if (this.front == this.rear)
    {
        document.write("<br>Queue is Empty<br>");
        return;
    }

    // Traverse front to rear and print elements
    for(i = this.front; i < this.rear; i++)
    {
        document.write(this.queue[i] + "  <-- ");
    }
    return;
}

// Print front of queue
queueFront()
{
    if (this.front == this.rear)
    {
        document.write("<br>Queue is Empty<br>");
        return;
    }
    document.write("<br>Front Element is: " + 
                   this.queue[this.front]);
    return;
}
}

// Driver code

// Create a queue of capacity 4
let q = new Queue(4);

// Print Queue elements
q.queueDisplay();

// Inserting elements in the queue
q.queueEnqueue(20);
q.queueEnqueue(30);
q.queueEnqueue(40);
q.queueEnqueue(50);

// Print Queue elements
q.queueDisplay();

// Insert element in the queue
q.queueEnqueue(60);

// Print Queue elements
q.queueDisplay();

q.queueDequeue();
q.queueDequeue();
document.write("<br><br> after two node deletion <br><br>");

// Print Queue elements
q.queueDisplay();

// Print front of the queue
q.queueFront();

// This code is contributed by rag2127

</script>
```

### Listas Ligadas

A linked list is a linear data structure that consists of a series of nodes connected by pointers. Each node contains data and a reference to the next node in the list. Unlike arrays, linked lists allow for efficient insertion or removal of elements from any position in the list, as the nodes are not stored contiguously in memory.

Here’s the comparison of Linked List vs Arrays

Linked List:
Data Structure: Non-contiguous
Memory Allocation: Dynamic
Insertion/Deletion: Efficient
Access: Sequential

Array:
Data Structure: Contiguous
Memory Allocation: Static
Insertion/Deletion: Inefficient
Access: Random

Tipos

Singly Linked List Tutorial
Last Updated : 14 Jun, 2024
What is Singly Linked List?
A singly linked list is a fundamental data structure in computer science and programming. It is a collection of nodes where each node contains a data field and a reference (link) to the next node in the sequence. The last node in the list points to null, indicating the end of the list. This linear data structure allows for efficient insertion and deletion operations, making it a popular choice for various applications.

Understanding Node Structure:
In a singly linked list, each node consists of two parts: data and a pointer to the next node. The data part stores the actual information, while the pointer (or reference) part stores the address of the next node in the sequence. This structure allows nodes to be dynamically linked together, forming a chain-like sequence.

Node Definition:
In most programming languages, a node in a singly linked list is typically defined using a class or a struct. Here’s an example of a basic node structure in C++:

```javascript
struct Node {
    int data;
    Node* next;
};
```

Operações:

Atravessar
```javascript
class Node {
    constructor(data) {
        this.data = data;
        this.next = null;
    }
}

// Function to traverse and print the elements of the linked list
function traverseLinkedList(head) {
    // Start from the head of the linked list
    let current = head;

    // Traverse the linked list until reaching the end (null)
    while (current !== null) {
        // Print the data of the current node
        console.log(current.data + " ");

        // Move to the next node
        current = current.next;
    }

    console.log();
}

// Example usage:
// Assuming the linked list is already constructed

// Create nodes
let head = new Node(1);
let second = new Node(2);
let third = new Node(3);

// Connect nodes
head.next = second;
second.next = third;

// Call the traverseLinkedList function to print the linked list elements
traverseLinkedList(head);
```

#### Searching in Singly Linked List:
Searching in a Singly Linked List refers to the process of looking for a specific element or value within the elements of the linked list.

Steps for Searching in Singly Linked List:

* Initialize a pointer head to the starting node of the Linked List.
* Use a while loop to traverse the Linked List until the end is reached (i.e., head becomes nullptr).
* Inside the loop, check if the current node’s data is equal to the target value.
  + If true, return true indicating that the value is found in the Linked List.
  + If false, move to the next node by updating head to point to the next node in the list.
* If the loop completes without finding the value, return false indicating that the value is not present in the Linked List.

```javascript
bool searchLinkedList(Node* head, int target) {
    // Traverse the Linked List
    while (head != nullptr) {
        // Check if the current node's data matches the target value
        if (head-&gt;data == target) {
            return true;  // Value found
        }
        // Move to the next node
        head = head-&gt;next;
    }
    
    return false;  // Value not found
}
```

Finding Length in Singly Linked List:
Steps for finding length in Singly Linked List:

Initialize a counter variable length to 0.
Create a pointer current and set it to the head of the linked list.
Use a while loop to iterate through the linked list:
	Increment the length counter.
	Move the current pointer to the next node in the list.
After the loop, return the final value of the length variable.

```javascript
class LinkedList {
    constructor(data) {
        this.data = data;
        this.next = null;
    }

    findLength() {
        let length = 1; // Start from 1 since the current instance is already counted
        let current = this.next; // Start from the next node

        while (current !== null) {
            length++;
            current = current.next;
        }

        return length;
    }

    push(newData) {
        const newNode = new LinkedList(newData);
        newNode.next = this.next;
        this.next = newNode;
    }
}

const llist = new LinkedList(1); // Initialize the linked list with a node

// Adding elements to the list
llist.push(3);
llist.push(5);

// Printing the length of the list
console.log("Length of the linked list is: " + llist.findLength());
```

Inserção

To insert a node at the start/beginning/front of a Linked List, we need to:

Make the first node of Linked List linked to the new node
Remove the head from the original first node of Linked List
Make the new node as the Head of the Linked List.
```javascript
/* This function is in LinkedList class. Inserts a
new Node at front of the list. This method is 
defined inside LinkedList class shown above */

function push(new_data) {
    /* 1 & 2: Allocate the Node & Put in the data*/
    var new_node = new Node(new_data);

    /* 3. Make next of new Node as head */
    new_node.next = head;

    /* 4. Move the head to point to new Node */
    head = new_node;
}
```

Inserção no fim

To insert a node at the end of a Linked List, we need to:

Go to the last node of the Linked List
Change the next pointer of last node from NULL to the new node
Make the next pointer of new node as NULL to show the end of Linked List

```javascript
/* Appends a new node at the end. This method is
defined inside LinkedList class shown above */
function append(new_data)
{
    /* 1. Allocate the Node &amp;
    2. Put in the data
    3. Set next as null */
    var new_node = new Node(new_data);

    /* 4. If the Linked List is empty, then make the
        new node as head */
    if (head == null)
    {
        head = new Node(new_data);
        return;
    }

    /* 4. This new node is going to be the last node, so
        make next of it as null */
    new_node.next = null;

    /* 5. Else traverse till the last node */
    var last = head;
    while (last.next != null)
        last = last.next;

    /* 6. Change the next of last node */
    last.next = new_node;
    return;
}
```

Inserção numa posição específica

Steps-by-step approach:

Create a new node (newNode) with the given value.
Check if the position is 0 or if the list is empty (head == nullptr).
	If true, set newNode->next to the current head, and update head to newNode. The insertion is done at the beginning.
	Return from the function.
If the position is not at the beginning:
	Initialize a pointer current to the head of the list.
	Traverse the list until reaching the node just before the specified position.
		Move current to the next node in each iteration until position – 1 or the end of the list is reached.
Insert the newNode at the specified position:
	Set newNode->next to current->next.
	Update current->next to newNode.
	
```javascript	
// Assuming the Node class is defined like this:
class Node {
    constructor(value) {
        this.data = value;
        this.next = null;
    }
}

// Declare the head pointer globally
let head = null;

// Function to insert a new node at a specific position in the list
function insertAtPosition(value, position) {
    // Create a new node with the given data
    let newNode = new Node(value);

    // If position is 0 or the list is empty, insert at the beginning
    if (position === 0 || head === null) {
        newNode.next = head;
        head = newNode;
        return;
    }

    // Traverse to the node just before the specified position
    let current = head;
    for (let i = 1; i < position && current.next !== null; ++i) {
        current = current.next;
    }

    // Insert the new node at the specified position
    newNode.next = current.next;
    current.next = newNode;
}
```

Apagar registro

Check if the linked list is empty (head == nullptr).
If the list is empty, print a message indicating that the list is empty, and return without performing any deletion.
If the list is not empty:
	Store the current head node in a temporary variable (Node* temp = head).
	Update the head to point to the next node (head = head->next).
	Delete the old head node using delete temp
	

```java

class Node {
    int data;
    Node next;

    // Constructor to create a new node
    Node(int data) {
        this.data = data;
        this.next = null;
    }
}

public class LinkedList {
    static Node head = null; // assuming head is a global variable

    // Method to delete the node at the beginning
    public static void deleteAtBeginning() {
        // If the list is empty, do nothing
        if (head == null) {
            System.out.println("List is empty. Cannot delete from the beginning.");
            return;
        }

        // Store the current head in a temporary variable
        Node temp = head;

        // Update the head to the next node
        head = head.next;

    }

    // Method to insert a node at the beginning (for testing purposes)
    public static void insertAtBeginning(int data) {
        Node newNode = new Node(data);
        newNode.next = head;
        head = newNode;
    }

    // Method to print the list (for testing purposes)
    public static void printList() {
        Node current = head;
        while (current != null) {
            System.out.print(current.data + " ");
            current = current.next;
        }
        System.out.println();
    }

    public static void main(String[] args) {
        // Inserting nodes for testing
        insertAtBeginning(3);
        insertAtBeginning(2);
        insertAtBeginning(1);

        System.out.println("Initial List:");
        printList();

        // Deleting the node at the beginning
        deleteAtBeginning();

        System.out.println("List after deleting the node at the beginning:");
        printList();
    }
}
```

Deletar no final da lista

```javascript
class Node {
    constructor(data) {
        this.data = data;
        this.next = null;
    }
}

class LinkedList {
    static head = null;  // assuming head is a static variable

    static deleteAtEnd() {
        // If the list is empty, do nothing
        if (LinkedList.head === null) {
            console.log("List is empty. Cannot delete from the end.");
            return;
        }

        // If there is only one node, delete it and set head to null
        if (LinkedList.head.next === null) {
            LinkedList.head = null;
            return;
        }

        // Traverse to the second last node
        let current = LinkedList.head;
        while (current.next.next !== null) {
            current = current.next;
        }

        // Delete the last node
        current.next = null;
    }

    static printList(node) {
        while (node !== null) {
            process.stdout.write(node.data + " ");
            node = node.next;
        }
        console.log();
    }
}

// Example usage
LinkedList.head = new Node(1);
LinkedList.head.next = new Node(2);
LinkedList.head.next.next = new Node(3);

console.log("Original List:");
LinkedList.printList(LinkedList.head);

LinkedList.deleteAtEnd();

console.log("List after deleting at end:");
LinkedList.printList(LinkedList.head);

// This code is contributed by SHIVAM
```

Deletar numa posição específica


```javascript
function deleteAtPosition(position) {
    // If the list is empty, do nothing
    if (!head) {
        console.log("List is empty. Cannot delete from a specific position.");
        return;
    }

    // If deleting the head node
    if (position === 0) {
        let temp = head;
        head = head.next;
        temp = null; // Clearing memory
        return;
    }

    // Traverse to the node just before the specified position
    let current = head;
    let prev = null;
    for (let i = 0; i < position && current.next !== null; ++i) {
        prev = current;
        current = current.next;
    }

    // If position is beyond the end of the list, do nothing
    if (current === null) {
        console.log("Position is beyond the end of the list. Cannot delete.");
        return;
    }

    // Delete the node at the specified position
    prev.next = current.next;
    current = null; // Clearing memory
}
```

### Insertion in a Doubly Linked List

Last Updated : 18 Mar, 2024
Inserting a new node in a doubly linked list is very similar to inserting new node in linked list. There is a little extra work required to maintain the link of the previous node. A node can be inserted in a Doubly Linked List in four ways:

At the front of the DLL. 
In between two nodes
	After a given node.
	Before a given node.
At the end of the DLL.

To insert a new node at the beginning of the doubly list, we can use the following steps:

Allocate memory for a new node (say new_node) and assign the provided value to its data field.
Set the previous pointer of the new_node to nullptr.
If the list is empty:
	Set the next pointer of the new_node to nullptr.
	Update the head pointer to point to the new_node.
If the list is not empty:
	Set the next pointer of the new_node to the current head.
	Update the previous pointer of the current head to point to the new_node.
	Update the head pointer to point to the new_node.
	
```javascript
// Adding a node at the front of the list
function push(new_data)
{
    // 1. allocate node 
    // 2. put in the data
    let new_Node = new Node(new_data);

    // 3. Make next of new node as head and previous as NULL
    new_Node.next = head;
    new_Node.prev = null;

    // 4. change prev of head node to new node
    if (head != null)
        head.prev = new_Node;

    // 5. move the head to point to the new node
    head = new_Node;
}

// This code is contributed by saurabh_jaiswal.
```

Inserir dado entre dois nós da lista duplamente ligada

1. Add a node after a given node in a Doubly Linked List:
We are given a pointer to a node as prev_node, and the new node is inserted after the given node. This can be done using the following steps:

Firstly create a new node (say new_node).
Now insert the data in the new node.
Point the next of new_node to the next of prev_node.
Point the next of prev_node to new_node.
Point the previous of new_node to prev_node.
Point the previous of next of new_node to new_node.

```javascript

function InsertAfter(prev_Node,new_data)
{
        // Check if the given prev_node is NULL
    if (prev_Node == null) {
        document.write("The given previous node cannot be NULL <br>");
        return;
    }

    // 1. allocate node 
    // 2. put in the data
    let new_node = new Node(new_data);

    // 3. Make next of new node as next of prev_node
    new_node.next = prev_Node.next;

    // 4. Make the next of prev_node as new_node
    prev_Node.next = new_node;

    // 5. Make prev_node as previous of new_node
    new_node.prev = prev_Node;

    // 6. Change previous of new_node's next node
    if (new_node.next != null)
        new_node.next.prev = new_node;
}


// This code is contributed by unknown2108

```


2. Add a node before a given node in a Doubly Linked List: 
Let the pointer to this given node be next_node. This can be done using the following steps. 

Allocate memory for the new node, let it be called new_node.
Put the data in new_node.
Set the previous pointer of this new_node as the previous node of the next_node.
Set the previous pointer of the next_node as the new_node.
Set the next pointer of this new_node as the next_node.
Set the next pointer of the previous of new_node to new_node.


```javascript
function InsertAfter(next_Node,new_data)
{
        // Check if the given next_Node is NULL
    if (next_Node == null) {
        document.write("The given next node cannot be NULL <br>");
        return;
    }

    // 1. Allocate node 
    // 2. Put in the data
    let new_node = new Node(new_data);

    // 3. Make previous of new node as previous of next_node
    new_node.prev = next_Node.prev;

    // 4. Make the previous of next_node as new_node
    next_Node.prev = new_node;

    // 5. Make next_node as next of new_node
    new_node.next = next_Node;

    // 6. Change next of new_node's previous node
    if (new_node.prev != null)
        new_node.prev.next = new_node;
    else
        head = new_node;
}
```


Inserção no final da lista 

The new node is always added after the last node of the given Linked List. This can be done using the following steps:

Create a new node (say new_node).
Put the value in the new node.
Make the next pointer of new_node as null.
If the list is empty, make new_node as the head.
Otherwise, travel to the end of the linked list.
Now make the next pointer of last node point to new_node.
Change the previous pointer of new_node to the last node of the list.

```javascript

function append(new_data)
{
    /* 1. allocate node 
     * 2. put in the data */
    var new_node = new Node(new_data);

    var last = head; /* used in step 5*/

    /* 3. This new node is going to be the last node, so
     * make next of it as NULL*/
    new_node.next = null;

    /* 4. If the Linked List is empty, then make the new
     * node as head */
    if (head == null) {
        new_node.prev = null;
        head = new_node;
        return;
    }

    /* 5. Else traverse till the last node */
    while (last.next != null)
        last = last.next;

    /* 6. Change the next of last node */
    last.next = new_node;

    /* 7. Make last node as previous of new node */
    new_node.prev = last;
}
```


### Lista Ligada Circular

The circular linked list is a linked list where all nodes are connected to form a circle. In a circular linked list, the first node and the last node are connected to each other which forms a circle. There is no NULL at the end.

There are generally two types of circular linked lists:

Circular singly linked list: In a circular Singly linked list, the last node of the list contains a pointer to the first node of the list. We traverse the circular singly linked list until we reach the same node where we started. The circular singly linked list has no beginning or end. No null value is present in the next part of any of the nodes.

Circular Doubly linked list: Circular Doubly Linked List has properties of both doubly linked list and circular linked list in which two consecutive elements are linked or connected by the previous and next pointer and the last node points to the first node by the next pointer and also the first node points to the last node by the previous pointer.

class Node {
  constructor(data) {
    this.data = data;
    this.next = null;
  }
}


let one = new Node(3);
let two = new Node(5);
let three = new Node(9);

// Connect nodes
one.next = two;
two.next = three;
three.next = one;


Explanation: In the above program one, two, and three are the node with values 3, 5, and 9 respectively which are connected in a circular manner as:

For Node One: The Next pointer stores the address of Node two.
For Node Two: The Next stores the address of Node three
For Node Three: The Next points to node one.
Operations on the circular linked list:
We can do some operations on the circular linked list similar to the singly linked list which are:

Insertion

A node can be added in three ways:

1. Insertion at the beginning of the list
2. Insertion at the end of the list
3. Insertion in between the nodes

1) Insertion at the beginning of the list: To insert a node at the beginning of the list, follow these steps: 

Create a node, say T. 
Make T -> next = last -> next. 
last -> next = T. 

2) Insertion at the end of the list: To insert a node at the end of the list, follow these steps: 

Create a node, say T. 
Make T -> next = last -> next; 
last -> next = T. 
last = T. 

3) Insertion in between the nodes: To insert a node in between the two nodes, follow these steps: 

Create a node, say T. 
Search for the node after which T needs to be inserted, say that node is P. 
Make T -> next = P -> next; 
P -> next = T.

Deletion

2. Deletion in a circular linked list:
1) Delete the node only if it is the only node in the circular linked list:

Free the node’s memory
The last value should be NULL A node always points to another node, so NULL assignment is not necessary.
Any node can be set as the starting point.
Nodes are traversed quickly from the first to the last.
2) Deletion of the last node:

Locate the node before the last node (let it be temp)
Keep the address of the node next to the last node in temp
Delete the last memory
Put temp at the end
3) Delete any node from the circular linked list: We will be given a node and our task is to delete that node from the circular linked list.

Algorithm:
Case 1: List is empty. 

If the list is empty we will simply return.
Case 2:List is not empty  

If the list is not empty then we define two pointers curr and prev and initialize the pointer curr with the head node.
Traverse the list using curr to find the node to be deleted and before moving to curr to the next node, every time set prev = curr.
If the node is found, check if it is the only node in the list. If yes, set head = NULL and free(curr).
If the list has more than one node, check if it is the first node of the list. Condition to check this( curr == head). If yes, then move prev until it reaches the last node. After prev reaches the last node, set head = head -> next and prev -> next = head. Delete curr.
If curr is not the first node, we check if it is the last node in the list. Condition to check this is (curr -> next == head).
If curr is the last node. Set prev -> next = head and delete the node curr by free(curr).
If the node to be deleted is neither the first node nor the last node, then set prev -> next = curr -> next and delete curr.
If the node is not present in the list return head and don’t do anything.

```javascript
      // Javascript program to delete a given key from linked list.

      // Structure for a node
      class Node {
        constructor() {
          this.data;
          this.next;
        }
      }

      // Function to insert a node at the
      // beginning of a Circular linked list
      function push(head, data) {
        // Create a new node and make head
        // as next of it.
        var ptr1 = new Node();
        ptr1.data = data;
        ptr1.next = head;

        // If linked list is not NULL then
        // set the next of last node
        if (head != null) {
          // Find the node before head and
          // update next of it.
          let temp = head;
          while (temp.next != head) temp = temp.next;
          temp.next = ptr1;
        }

        // For the first node
        else ptr1.next = ptr1;

        head = ptr1;
        return head;
      }

      // Function to print nodes in a given
      // circular linked list
      function printList(head) {
        let tempp = head;
        if (head != null) {
          do {
            console.log(tempp.data);
            tempp = tempp.next;
          } while (tempp != head);
        }
      }

      // Function to delete a given node
      // from the list
      function deleteNode(head, key) {
        // If linked list is empty
        if (head == null) return;

        // If the list contains only a
        // single node
        if (head.data == key && head.next == head) {
          head = null;
          return;
        }

        let last = head;

        // If head is to be deleted
        if (head.data == key) {
          // Find the last node of the list
          while (last.next != head) last = last.next;

          // Point last node to the next of
          // head i.e. the second node
          // of the list
          last.next = head.next;
          head = last.next;
          return;
        }

        // Either the node to be deleted is
        // not found or the end of list
        // is not reached
        while (last.next != head && last.next.data != key) {
          last = last.next;
        }

        // If node to be deleted was found
        if (last.next.data == key) {
          d = last.next;
          last.next = d.next;
          d = null;
        } else console.log("Given node is not found in the list!!!");
      }

      // Driver code

      // Initialize lists as empty
      head = null;

      // Created linked list will be
      // 2->5->7->8->10
      head = push(head, 2);
      head = push(head, 5);
      head = push(head, 7);
      head = push(head, 8);
      head = push(head, 10);

      console.log("List Before Deletion: ");
      printList(head);

      deleteNode(head, 7);

      console.log("List After Deletion: ");
      printList(head);
```

Output
List Before Deletion: 10 8 7 5 2 
List After Deletion: 10 8 5 2 
Time Complexity: O(N), Worst case occurs when the element to be deleted is the last element and we need to move through the whole list.
Auxiliary Space: O(1), As constant extra space is used.

Advantages of Circular Linked Lists: 
* Any node can be a starting point. We can traverse the whole list by starting from any point. We just need to stop when the first visited node is visited again. 
* Useful for implementation of a queue. Unlike this implementation, we don’t need to maintain two pointers for front and rear if we use a circular linked list. We can maintain a pointer to the last inserted node and the front can always be obtained as next of last.
* Circular lists are useful in applications to repeatedly go around the list. For example, when multiple applications are running on a PC, it is common for the operating system to put the running applications on a list and then cycle through them, giving each of them a slice of time to execute, and then making them wait while the CPU is given to another application. It is convenient for the operating system to use a circular list so that when it reaches the end of the list it can cycle around to the front of the list. 
* Circular Doubly Linked Lists are used for the implementation of advanced data structures like the Fibonacci Heap.

> Implementing a circular linked list can be relatively easy compared to other more complex data structures like trees or graphs.

Disadvantages of circular linked list:
* Compared to singly linked lists, circular lists are more complex.
* Reversing a circular list is more complicated than singly or doubly reversing a circular list.
* It is possible for the code to go into an infinite loop if it is not handled carefully.
* It is harder to find the end of the list and control the loop.
* Although circular linked lists can be efficient in certain applications, their performance can be slower than other data structures in certain cases, such as when the list needs to be sorted or searched.
* Circular linked lists don’t provide direct access to individual nodes

Applications of circular linked lists:
* Multiplayer games use this to give each player a chance to play.
* A circular linked list can be used to organize multiple running applications on an operating system. These applications are iterated over by the OS.
* Circular linked lists can be used in resource allocation problems.
* Circular linked lists are commonly used to implement circular buffers,
* Circular linked lists can be used in simulation and gaming.

**Why circular linked list?**

> A node always points to another node, so NULL assignment is not necessary.
> Any node can be set as the starting point.
> Nodes are traversed quickly from the first to the last.



### Introduction to Circular Doubly Linked List


A circular doubly linked list is defined as a circular linked list in which each node has two links connecting it to the previous node and the next node.

Characteristics of Circular Doubly Linked List :
A circular doubly linked list has the following properties:

Circular: A circular doubly linked list’s main feature is that it is circular in design.

Doubly Linked: Each node in a circular doubly linked list has two pointers – one pointing to the node before it and the other pointing to the node after it.

Header Node: At the start of circular doubly linked lists, a header node or sentinel node is frequently used. 

This node is used to make the execution of certain operations on the list simpler even though it is not a component of the list’s actual contents.

Applications of Circular Doubly Linked List :

Circular doubly linked lists are used in a variety of applications, some of which include:

Implementation of Circular Data Structures: Circular doubly linked lists are extremely helpful in the construction of circular data structures like circular queues and circular buffers, which are both circular in nature.

Implementing Undo-Redo Operations: Text editors and other software programs can use circular doubly linked lists to implement undo-redo operations.

Music Player Playlist: Playlists in music players are frequently implemented using circular doubly linked lists. 

Each song is kept as a node in the list in this scenario, and the list can be circled to play the songs in the order they are listed.

Cache Memory Management: To maintain track of the most recently used cache blocks, circular doubly linked lists are employed in cache memory management.

Advantages of Circular Doubly Linked List :

Circular doubly linked lists in Data Structures and Algorithms (DSA) have the following benefits:

Efficient Traversal: A circular doubly linked list’s nodes can be efficiently traversed in both ways, or forward and backward.

Insertion and deletion: A circular doubly linked list makes efficient use of insertion and deletion operations. 

The head and tail nodes are connected because the list is circular, making it simple to add or remove nodes from either end.

Implementation of Circular Data Structures: The implementation of circular data structures like circular queues and circular buffers makes extensive use of circular doubly linked lists.

To learn more about the advantages of circular doubly linked list, refer to this article.

Disadvantages of Circular Doubly Linked List :

Circular doubly linked lists have the following drawbacks when used in DSA:

Complexity: Compared to a singly linked list, the circular doubly linked list has more complicated operations, which can make it more difficult to develop and maintain.

Cost of Circularity: In some circumstances, the list’s circularity may result in additional overhead. For instance, it may be challenging to tell whether the traversal of the list has completely circled the object and returned to its beginning place.

More Complex to Debug: Circular doubly linked lists can be more difficult to debug than single-linked lists because the circular nature of the list might introduce loops that are challenging to find and repair.

___

### Árvores


Tree Data Structure is a non-linear data structure in which a collection of elements known as nodes are connected to each other via edges such that there exists exactly one path between any two nodes.

A tree data structure is a hierarchical structure that is used to represent and organize data in a way that is easy to navigate and search. It is a collection of nodes that are connected by edges and has a hierarchical relationship between the nodes. 

The topmost node of the tree is called the root, and the nodes below it are called the child nodes. Each node can have multiple child nodes, and these child nodes can also have their own child nodes, forming a recursive structure.

Terminologies In Tree Data Structure
Parent Node: The node which is a predecessor of a node is called the parent node of that node. {B} is the parent node of {D, E}.

Child Node: The node which is the immediate successor of a node is called the child node of that node. Examples: {D, E} are the child nodes of {B}.

Root Node: The topmost node of a tree or the node which does not have any parent node is called the root node. {A} is the root node of the tree. A non-empty tree must contain exactly one root node and exactly one path from the root to all other nodes of the tree.

Leaf Node or External Node: The nodes which do not have any child nodes are called leaf nodes. {K, L, M, N, O, P, G} are the leaf nodes of the tree.

Ancestor of a Node: Any predecessor nodes on the path of the root to that node are called Ancestors of that node. {A,B} are the ancestor nodes of the node {E}

Descendant: A node x is a descendant of another node y if and only if y is an ancestor of y.

Sibling: Children of the same parent node are called siblings. {D,E} are called siblings.

Level of a node: The count of edges on the path from the root node to that node. The root node has level 0.

Internal node: A node with at least one child is called Internal Node.

Neighbor of a Node: Parent or child nodes of that node are called neighbors of that node.

Subtree: Any node of the tree along with its descendant.

Types of Tree Data Structure

Binary tree: In a binary tree, each node can have a maximum of two children linked to it. Some common types of binary trees include full binary trees, complete binary trees, balanced binary trees, and degenerate or pathological binary trees.

Ternary Tree: A Ternary Tree is a tree data structure in which each node has at most three child nodes, usually distinguished as “left”, “mid” and “right”.
N-ary Tree or Generic Tree: Generic trees are a collection of nodes where each node is a data structure that consists of records and a list of references to its children(duplicate references are not allowed). Unlike the linked list, each node stores the address of multiple nodes.

Applications of Tree Data Structure

File System:  This allows for efficient navigation and organization of files.

Data Compression: Huffman coding is a popular technique for data compression that involves constructing a binary tree where the leaves represent characters and their frequency of occurrence. The resulting tree is used to encode the data in a way that minimizes the amount of storage required.

Compiler Design: In compiler design, a syntax tree is used to represent the structure of a program. 

Database Indexing: B-trees and other tree structures are used in database indexing to efficiently search for and retrieve data. 

Operações Básicas da Árvore

#### Depth of an N-Ary tree
Last Updated : 12 Sep, 2023
Given an N-Ary tree, find depth of the tree. An N-Ary tree is a tree in which nodes can have at most N children.

Algorithm
Here is the algorithm for finding the depth of an N-Ary tree:

1)Define a struct for the nodes of the N-ary tree with a key and a vector of pointers to its child nodes.
2)Create a utility function to create a new node with the given key.
3)Define a function depthOfTree that takes in a pointer to a Node and returns the depth of the tree.
4)If the pointer to the Node is null, return 0.
5)Initialize a variable maxdepth to 0.
6)Iterate through the vector of child nodes of the current Node and for each child node, recursively call depthOfTree function on the child and find the maximum depth.
7)Update the maxdepth variable to be the maximum of the current maxdepth and the depth of the child node.
8)Return the maxdepth plus 1 as the depth of the tree.
9)In the main function, create an N-ary tree and call depthOfTree function on the root node of the tree to get the depth.
10)Print the depth of the tree.

```java
// Java program to find the height of 
// an N-ary tree 
import java.util.*; 

class GFG 
{ 

// Structure of a node of an n-ary tree 
static class Node 
{ 
	char key; 
	Vector<Node > child; 
}; 

// Utility function to create a new tree node 
static Node newNode(int key) 
{ 
	Node temp = new Node(); 
	temp.key = (char) key; 
	temp.child = new Vector<Node>(); 
	return temp; 
} 

// Function that will return the depth 
// of the tree 
static int depthOfTree(Node ptr) 
{ 
	// Base case 
	if (ptr == null) 
		return 0; 

	// Check for all children and find 
	// the maximum depth 
	int maxdepth = 0; 
	for (Node it : ptr.child) 
		maxdepth = Math.max(maxdepth, 
							depthOfTree(it)); 

	return maxdepth + 1 ; 
} 

// Driver Code 
public static void main(String[] args) 
{ 
	/* Let us create below tree 
	*			 A 
	*		 / / \ \ 
	*	 B F D E 
	*	 / \ | /|\ 
	*	 K J G C H I 
	*	 /\		 \ 
	* N M		 L 
	*/
	
	Node root = newNode('A'); 
	(root.child).add(newNode('B')); 
	(root.child).add(newNode('F')); 
	(root.child).add(newNode('D')); 
	(root.child).add(newNode('E')); 
	(root.child.get(0).child).add(newNode('K')); 
	(root.child.get(0).child).add(newNode('J')); 
	(root.child.get(2).child).add(newNode('G')); 
	(root.child.get(3).child).add(newNode('C')); 
	(root.child.get(3).child).add(newNode('H')); 
	(root.child.get(3).child).add(newNode('I')); 
	(root.child.get(0).child.get(0).child).add(newNode('N')); 
	(root.child.get(0).child.get(0).child).add(newNode('M')); 
	(root.child.get(3).child.get(2).child).add(newNode('L')); 
	
	System.out.print(depthOfTree(root) + "\n"); 
} 
} 

// This code is contributed by Rajput-Ji 
```

#### Height and Depth of a node in a Binary Tree

Given a Binary Tree consisting of N nodes and a integer K, the task is to find the depth and height of the node with value K in the Binary Tree. 

The depth of a node is the number of edges present in path from the root node of a tree to that node.
The height of a node is the number of edges present in the longest path connecting that node to a leaf node.

Examples:

Input: K = 25, 
          5
      /      \
   10       15
  /   \      /   \
20   25  30   35
         \
         45
Output:
Depth of node 25 = 2
Height of node 25 = 1
Explanation:
The number of edges in the path from root node to the node 25 is 2. Therefore, depth of the node 25 is 2.
The number of edges in the longest path connecting the node 25 to any leaf node is 1. Therefore, height of the node 25 is 1.



Input: K = 10, 
          5
      /      \
   10       15
  /   \      /   \
20   25  30   35
         \
         45
Output: 
Depth of node 10 = 1
Height of node 10 = 2

Approach: The problem can be solved based on the following observations:

 Depth of a node K (of a Binary Tree) = Number of edges in the path connecting the root to the node K = Number of ancestors of K (excluding K itself). 

Follow the steps below to find the depth of the given node:

If the tree is empty, print -1.
Otherwise, perform the following steps:
	Initialize a variable, say dist as -1.
	Check if the node K is equal to the given node.
	Otherwise, check if it is present in either of the subtrees, by recursively checking for the left and right subtrees respectively.
	If found to be true, print the value of dist + 1.
	Otherwise, print dist.


Height of a node K (of a Binary Tree) = Number of edges in the longest path connecting K to any leaf node. 

Follow the steps below to find the height of the given node:

If the tree is empty, print -1.
Otherwise, perform the following steps:
	Calculate the height of the left subtree recursively.
	Calculate the height of the right subtree recursively.
	Update height of the current node by adding 1 to the maximum of the two heights obtained in the previous step. Store the height in a variable, say ans.
	If the current node is equal to the given node K, print the value of ans as the required answer.

Below is the implementation of the above approach:

```javascript
// JavaScript program for the above approach

var height = -1;

// Structure of a Binary Tree Node
class Node 
{
    constructor()
    {
        this.data = 0;
        this.left = null;
        this.right = null;
    }
};

// Utility function to create
// a new Binary Tree Node
function newNode(item)
{
    var temp = new Node();
    temp.data = item;
    temp.left = temp.right = null;
    return temp;
}

// Function to find the depth of
// a given node in a Binary Tree
function findDepth(root, x)
{
    
    // Base case
    if (root == null)
        return -1;

    // Initialize distance as -1
    var dist = -1;

    // Check if x is current node=
    if ((root.data == x)|| 
    
        // Otherwise, check if x is
        // present in the left subtree
        (dist = findDepth(root.left, x)) >= 0 || 
        
        // Otherwise, check if x is
        // present in the right subtree
        (dist = findDepth(root.right, x)) >= 0)

        // Return depth of the node
        return dist + 1;
        
    return dist;
}

// Helper function to find the height
// of a given node in the binary tree
function findHeightUtil(root, x)
{
    
    // Base Case
    if (root == null)
    {
        return -1;
    }

    // Store the maximum height of
    // the left and right subtree
    var leftHeight = findHeightUtil(root.left, x);

    var rightHeight = findHeightUtil(root.right, x);

    // Update height of the current node
    var ans = Math.max(leftHeight, rightHeight) + 1;

    // If current node is the required node
    if (root.data == x)
        height = ans;

    return ans;
}

// Function to find the height of
// a given node in a Binary Tree
function findHeight(root, x)
{
    
    // Stores height of the Tree
    findHeightUtil(root, x);

    // Return the height
    return height;
}

// Driver Code
// Binary Tree Formation
var root = newNode(5);
root.left = newNode(10);
root.right = newNode(15);
root.left.left = newNode(20);
root.left.right = newNode(25);
root.left.right.right = newNode(45);
root.right.left = newNode(30);
root.right.right = newNode(35);
var k = 25;
// Function call to find the
// depth of a given node
console.log("Depth: " + findDepth(root, k)+"<br>");
// Function call to find the
// height of a given node
console.log("Height: " + findHeight(root, k));
```

Another Approach(Using Level Order Traversal): Simple and Easy to understand
Follow the below steps to solve the above problem:

1) Initialize height and depth variable with -1;
2) Initialize a queue and a level variable with 0 and push the root in the queue.
3) Perform level order traversal and if value of frontNode is equal to the target(K) node then value of depth will be equal to the level value and continue traversing.
4) After completion we can calculate the value of height using height = level – depth – 1;
5) Print the value of height and depth variable.

```javascript
class TreeNode {
    constructor(value) {
        this.data = value;
        this.left = null;
        this.right = null;
    }
}

function findDepthAndHeight(root, k) {
    if (root === null)
        return;

    let depth = -1;
    let height = -1;

    const queue = [];
    queue.push(root);
    let level = 0;

    while (queue.length > 0) {
        const n = queue.length;
        for (let i = 0; i < n; i++) {
            const frontNode = queue.shift();
            if (frontNode.data === k)
                depth = level;
            if (frontNode.left !== null)
                queue.push(frontNode.left);
            if (frontNode.right !== null)
                queue.push(frontNode.right);
        }
        level++;
    }

    height = level - depth - 1;
    console.log("Depth: " + depth);
    console.log("Height: " + height);
}

// Binary Tree Formation
const root = new TreeNode(5);
root.left = new TreeNode(10);
root.right = new TreeNode(15);
root.left.left = new TreeNode(20);
root.left.right = new TreeNode(25);
root.left.right.right = new TreeNode(45);
root.right.left = new TreeNode(30);
root.right.right = new TreeNode(35);

const k = 25;

findDepthAndHeight(root, k);
```

#### Get Level of a node in a Binary Tree

Given a Binary Tree and a key, write a function that returns level of the key. 

```javascript

	// Javascript program to Get Level of
	// a node in a Binary Tree
	/* A tree node structure */
	
	class Node
	{
		constructor(d) {
			this.data = d;
			this.left = null;
			this.right = null;
		}
	}
	
	let root;

	/* Helper function for getLevel().
	It returns level of
	the data if data is present in tree,
	otherwise returns
	0.*/
	function getLevelUtil(node, data, level)
	{
		if (node == null)
			return 0;

		if (node.data == data)
			return level;

		let downlevel
			= getLevelUtil(node.left, data, level + 1);
		if (downlevel != 0)
			return downlevel;

		downlevel
			= getLevelUtil(node.right, data, level + 1);
		return downlevel;
	}

	/* Returns level of given data value */
	function getLevel(node, data)
	{
		return getLevelUtil(node, data, 1);
	}
	
	/* Constructing tree given in the above figure */
	root = new Node(3);
	root.left = new Node(2);
	root.right = new Node(5);
	root.left.left = new Node(1);
	root.left.right = new Node(4);
	for (let x = 1; x <= 5; x++)
	{
	let level = getLevel(root, x);
	if (level != 0)
		document.write(
		"Level of " + x + " is "
		+ getLevel(root, x) + "</br>");
	else
		document.write(
		x + " is not present in tree");
	}
	
```

Alternative Approach: The given problem can be solved with the help of level order traversal of given binary tree.


```javascript
// JavaScript program to print level in which X is present in
// binary tree

class Node
{
	constructor(d) {
		this.data = d;
		this.left = null;
		this.right = null;
	}
}

let root;

// Given a binary tree. Print its nodes in level order
// using array for implementing queue.
// Create a var represent current level of tree
let currLevel = 1;

function printLevelOrder(X){
	// Create an empty queue for level order traversal
	let queue = [root];
	while(queue[0]){
		let size = queue.length;
		for(let i=0;i<size;i++){
			let tempNode = queue.shift();
			if(tempNode.data==X){
				return currLevel;
			}
			/*Enqueue left child */
			if(tempNode.left){
				queue.push(tempNode.left);
			}
			/*Enqueue right child */
			if(tempNode.right){
				queue.push(tempNode.right);
			}
		}
		currLevel+=1;
	}
	return root.data;
}


/* creating a binary tree and entering
		the nodes */
root = new Node(1);
root.left = new Node(2);
root.right = new Node(3);
root.left.left = new Node(4);
root.left.right = new Node(5);
root.right.left = new Node(7);
root.right.right = new Node(6);
console.log(printLevelOrder(6));

// This code is contributed by lokeshmvs21.

```

#### Search a node in Binary Tree

Given a Binary tree and a node. The task is to search and check if the given node exists in the binary tree or not. If it exists, print YES otherwise print NO.

Input: Node = 4
Output: YES

Input: Node = 40
Output: NO
The idea is to use any of the tree traversals to traverse the tree and while traversing check if the current node matches with the given node. Print YES if any node matches with the given node and stop traversing further and if the tree is completely traversed and none of the node matches with the given node then print NO.

Below is the implementation of the above approach: 

```javascript
// javascript program to check if a node exists 
// in a binary tree	 // Binary tree node
	class Node {
		
		constructor(data) {
			this.data = data;
			this.left = this.right = null;
		}
	}

	// Function to traverse the tree in preorder
	// and check if the given node exists in it
	function ifNodeExists(node , key) {
		if (node == null)
			return false;

		if (node.data == key)
			return true;

		// then recur on left subtree /
		var res1 = ifNodeExists(node.left, key);

		// node found, no need to look further
		if (res1)
			return true;

		// node is not found in left,
		// so recur on right subtree /
		var res2 = ifNodeExists(node.right, key);

		return res2;
	}

	// Driver Code
	
var root = new Node(0);
		root.left = new Node(1);
		root.left.left = new Node(3);
		root.left.left.left = new Node(7);
		root.left.right = new Node(4);
		root.left.right.left = new Node(8);
		root.left.right.right = new Node(9);
		root.right = new Node(2);
		root.right.left = new Node(5);
		root.right.right = new Node(6);

		var key = 4;

		if (ifNodeExists(root, key))
			document.write("YES");
		else
			document.write("NO");

// This code is contributed by todaysgaurav
</script>
```

Output
YES
Complexity Analysis:

Time Complexity: O(N), as we are using recursion to traverse N nodes of the tree.
Auxiliary Space: O(N), we are not using any explicit extra space but as we are using recursion there will be extra space allocated for recursive stack.



#### Find the parent of a node in the given binary tree


Given a tree and a node, the task is to find the parent of the given node in the tree. Print -1 if the given node is the root node.
Examples: 

Input: Node = 3
     1
   /   \
  2     3
 / \
4   5
Output: 1

Input: Node = 1
     1
   /   \
  2     3
 /       \
4         5
         /
        6
Output: -1

```javascript

// JavaScript implementation of the approach
	
/* A binary tree node has data, pointer 
to left child and a pointer 
to right child */
class Node 
{
	constructor(data)
	{
		this.data = data;
		this.left = null;
		this.right = null;
	}
};

// Recursive function to find the
// parent of the given node
function findParent(node, val, parent)
{
	if (node == null)
		return;

	// If current node is the required node
	if (node.data == val) 
	{

		// Print its parent
		document.write(parent);
	}
	else
	{

		// Recursive calls for the children
		// of the current node
		// Current node is now the new parent
		findParent(node.left, val, node.data);
		findParent(node.right, val, node.data);
	}
}

// Driver code
var root = new Node(1);
root.left = new Node(2);
root.right = new Node(3);
root.left.left = new Node(4);
root.left.right = new Node(5);
var node = 3;

findParent(root, node, -1);

```


#### Diameter of an N-ary tree
The diameter of an N-ary tree is the longest path present between any two nodes of the tree. These two nodes must be two leaf nodes. The following examples have the longest path[diameter] shaded.

 
The path can either start from one of the nodes and go up to one of the LCAs of these nodes and again come down to the deepest node of some other subtree or can exist as a diameter of one of the child of the current node. 

The solution will exist in any one of these: 

1. Diameter of one of the children of the current node 
2. Sum of Height of the highest two subtree + 1 
 

```javascript

// Javascript program to find the
// height of an N-ary tree
    
    // Structure of a node of an n-ary tree
    class Node{
        
        // Utility function to create a new tree node
        constructor(key)
        {
            this.key=key;
            this.child=[];
        }
    }
    
    // Utility function that will
    // return the depth
    // of the tree
    function depthOfTree(ptr)
    {
        // Base case
    if (ptr == null)
        return 0;
 
    let maxdepth = 0;
 
    // Check for all children and find
    // the maximum depth
    for (let it=0;it< ptr.child.length;it++)
 
        maxdepth = Math.max(maxdepth,
                     depthOfTree(ptr.child[it]));
 
    return maxdepth + 1;
    }
     
    // Function to calculate the diameter
// of the tree
    function diameter(ptr)
    {
        // Base case
    if (ptr == null)
        return 0;
 
    // Find top two highest children
    let max1 = 0, max2 = 0;
    for (let it=0;it< ptr.child.length;it++)
    {
        let h = depthOfTree(ptr.child[it]);
        if (h > max1)
        {
            max2 = max1;
            max1 = h;
        }
        else if (h > max2)
        max2 = h;
    }
 
    // Iterate over each child for diameter
    let maxChildDia = 0;
    for (let it=0;it< ptr.child.length;it++)
        maxChildDia = Math.max(maxChildDia,
                          diameter(ptr.child[it]));
 
    return Math.max(maxChildDia, max1 + max2 + 1);
    }
    
    // Driver Code
    
    /* Let us create below tree
    *         A
    *         / / \ \
    *     B F D E
    *     / \     | /|\
    *     K J G C H I
    *     /\         \
    * N M         L
    */
    let root = new Node('A');
    (root.child).push(new Node('B'));
    (root.child).push(new Node('F'));
    (root.child).push(new Node('D'));
    (root.child).push(new Node('E'));
    (root.child[0].child).push(new Node('K'));
    (root.child[0].child).push(new Node('J'));
    (root.child[2].child).push(new Node('G'));
    (root.child[3].child).push(new Node('C'));
    (root.child[3].child).push(new Node('H'));
    (root.child[3].child).push(new Node('I'));
    (root.child[0].child[0].child).push(new Node('N'));
    (root.child[0].child[0].child).push(new Node('M'));
    (root.child[3].child[2].child).push(new Node('L'));
 
    document.write(diameter(root) + "\n");

// This code is contributed by patel2127

```


Optimizations to above solution:  We can find diameter without calculating depth of the tree making small changes in the above solution, similar to finding diameter of binary tree.

```javascript
// Javascript program to find the height of an N-ary
// tree

// Structure of a node of an n-ary tree
// Structure of a node of an n-ary tree
    class Node{
        
        // Utility function to create a new tree node
        constructor(key)
        {
            this.key=key;
            this.child=[];
        }
    }
    let diameter_of_tree = 0;

function diameter(ptr)
{
    // Base case
    // Base case
    if (ptr == null)
        return 0;

    // Find top two highest children
    let max1 = 0, max2 = 0;
    for (let it=0;it< ptr.child.length;it++)
    {
        let h = diameter(ptr.child[it]);
        if (h > max1)
        max2 = max1, max1 = h;
        else if (h > max2)
        max2 = h;
    }

    // Find whether our node can be part of diameter
    diameter_of_tree = Math.max(max1 + max2 + 1,diameter_of_tree);

    return Math.max(max1,max2) + 1;
}


          /* Let us create below tree
         *            A
         *         / / \ \
         *        B F   D E
         *       / \   / /|\
         *      K   J G C H I
         *     /\         |
         *    N  M        L
         */
    let root = new Node('A');
    (root.child).push(new Node('B'));
    (root.child).push(new Node('F'));
    (root.child).push(new Node('D'));
    (root.child).push(new Node('E'));
    (root.child[0].child).push(new Node('K'));
    (root.child[0].child).push(new Node('J'));
    (root.child[2].child).push(new Node('G'));
    (root.child[3].child).push(new Node('C'));
    (root.child[3].child).push(new Node('H'));
    (root.child[3].child).push(new Node('I'));
    (root.child[0].child[0].child).push(new Node('N'));
    (root.child[0].child[0].child).push(new Node('M'));
    (root.child[3].child[2].child).push(new Node('L'));
    
    diameter(root,diameter_of_tree);
    
    console.log(diameter_of_tree);

```


Output

7
Time Complexity: O(N^2)
Auxiliary Space: O(N+H) where N is the number of nodes in tree and H is the height of the tree.

A different optimized solution: Longest path in an undirected tree

Another Approach to get diameter using DFS in one traversal:

The diameter of a tree can be calculated as for every node

The current node isn’t part of diameter (i.e Diameter lies on one of the children of the current node).
The current node is part of diameter (i.e Diameter passes through the current node).

Node: Adjacency List has been used to store the Tree.

Below is the implementation of the above approach:
 
```javascript

// Javascript implementation to find
// diameter of a tree using
// DFS in ONE TRAVERSAL

let maxN = 10005;

// The array to store the
// height of the nodes
let height=new Array(maxN);

// Adjacency List to store
// the tree
let tree=new Array(maxN);
for(let i=0;i<maxN;i++)
{
    height[i]=0;
    tree[i]=[];
}

// variable to store diameter
// of the tree
let diameter = 0;

// Function to add edge between
// node u to node v
function addEdge(u,v)
{
    // add edge from u to v
    tree[u].push(v);
 
    // add edge from v to u
    tree[v].push(u);
}

function dfs(cur,par)
{
    // Variables to store the height of children
    // of cur node with maximum heights
    let max1 = 0;
    let max2 = 0;
 
    // going in the adjacency list 
    // of the current node
    for (let u=0;u<tree[cur].length;u++) {
         
        // if that node equals parent discard it
        if (tree[cur][u] == par)
            continue;
 
        // calling dfs for child node
        dfs(tree[cur][u], cur);
 
        // calculating height of nodes
        height[cur] = Math.max(height[cur], 
        height[tree[cur][u]]);
 
        // getting the height of children
        // of cur node with maximum height
        if (height[tree[cur][u]] >= max1) {
            max2 = max1;
            max1 = height[tree[cur][u]];
        }
        else if (height[tree[cur][u]] > max2) {
            max2 = height[tree[cur][u]];
        }
    }
 
    height[cur] += 1;
 
    // Diameter of a tree can be calculated as
    // diameter passing through the node
    // diameter doesn't includes the cur node
    diameter = Math.max(diameter, height[cur]);
    diameter = Math.max(diameter, max1 + max2 + 1);
}

// Driver Code

// n is the number of nodes in tree
let n = 7;

// Adding edges to the tree
addEdge(1, 2);
addEdge(1, 3);
addEdge(1, 4);
addEdge(2, 5);
addEdge(4, 6);
addEdge(4, 7);

// Calling the dfs function to
// calculate the diameter of tree
dfs(1, 0);

document.write("Diameter of tree is : " +(diameter - 1))

    
// This code is contributed by unknown2108

```

Output
Diameter of tree is : 4


Time Complexity: O(N), Where N is the number of nodes in given binary tree.
Auxiliary Space: O(N)

#### Print all leaf nodes of a Binary Tree from left to right

Given a binary tree, we need to write a program to print all leaf nodes of the given binary tree from left to right. That is, the nodes should be printed in the order they appear from left to right in the given tree. 

4 6 7 9 10
The idea to do this is similar to DFS algorithm. Below is a step by step algorithm to do this: 

1. Check if the given node is null. If null, then return from the function.
2. Check if it is a leaf node. If the node is a leaf node, then print its data.
3. If in the above step, the node is not a leaf node then check if the left and right children of node exist. If yes then call the function for left and right child of the node recursively.

```javascript
// Javascript program to print leaf nodes
// from left to right 

// A Binary Tree Node 
class Node 
{ 
	constructor()
	{
		this.data = 0;
		this.left = null;
		this.right = null;
	}
}; 

// Function to print leaf 
// nodes from left to right 
function printLeafNodes(root) 
{ 
	
	// If node is null, return 
	if (root == null) 
		return; 
	
	// If node is leaf node, print its data	 
	if (root.left == null && 
		root.right == null) 
	{ 
		document.write(root.data + " ");
		return; 
	} 
	
	// If left child exists, check for leaf 
	// recursively 
	if (root.left != null) 
		printLeafNodes(root.left); 
		
	// If right child exists, check for leaf 
	// recursively 
	if (root.right != null) 
		printLeafNodes(root.right); 
} 

// Utility function to create a new tree node 
function newNode(data) 
{ 
	var temp = new Node(); 
	temp.data = data; 
	temp.left = null;
	temp.right = null; 
	return temp; 
} 

// Driver code

// Let us create binary tree shown in 
// above diagram 
var root = newNode(1); 
root.left = newNode(2); 
root.right = newNode(3); 
root.left.left = newNode(4); 
root.right.left = newNode(5); 
root.right.right = newNode(8); 
root.right.left.left = newNode(6); 
root.right.left.right = newNode(7); 
root.right.right.left = newNode(9); 
root.right.right.right = newNode(10); 

// Print leaf nodes of the given tree 
printLeafNodes(root); 

// This code is contributed by rrrtnx

```


Output
4 6 7 9 10 

Time Complexity: O(n), where n is the number of nodes in the binary tree. 
Auxiliary Space: O(n)

Iterative Method:

Following is a simple stack-based iterative method to print the leaf nodes from left to right.

* Create an empty stack ‘st’ and push the root node to stack.
* Do the following while stack is not empty.
	* Pop an item from the stack
	* If the node is a leaf node then print it.
	* Else:
		* If the right node is not NULL
			+ push the right node into the stack
		* If the left node is not NULL
			+ push the left node into the stack
			

```javascript
// Javascript program to print leaf nodes from left to right

// A Binary Tree Node
class Node {
	constructor(data){
		this.data=data;
		this.left=null;
		this.right=null;
	}
}

// fun to print leaf nodes from left to right
function printleafNodes(root)
{
	// base case
	if (!root)
		return;

	// implement iterative preorder traversal and start
	// storing leaf nodes.
	let st=[];
	st.push(root);

	while (st.length>0) {
		root = st[st.length-1];
		st.pop();

		// if node is leafnode, print its data
		if (!root.left && !root.right)
			document.write(root.data + " ");

		if (root.right)
			st.push(root.right);
		if (root.left)
			st.push(root.left);
	}
}
```

// Driver program to test above functions
// create a binary tree
let root = new Node(1);
root.left = new Node(2);
root.right = new Node(3);
root.left.left = new Node(4);
root.right.left = new Node(5);
root.right.right = new Node(8);
root.right.left.left = new Node(6);
root.right.left.right = new Node(7);
root.right.right.left = new Node(9);
root.right.right.right = new Node(10);

// prints leaf nodes of the given tree
printleafNodes(root);



#### Print siblings of a given Node in N-ary Tree


Given an N-ary tree and an element X, the task is to print the siblings of the node with value X.

Two nodes are considered to be siblings if they are present at the same level and have the same parent. 
 

Examples:

Input: X = 100 

Output: 90 110
Explanation: Nodes valued 90, 100 and 110 have the same parent, i.e. the node valued 40. Therefore, nodes 90 and 110 are the siblings of the given node X( = 100).

Input: X = 30 

Output: 20 40
Explanation: Nodes valued 20, 30 and 40 have the same parent, i.e. the node valued 10. Therefore, nodes 20 and 40 are the siblings of the given node X( = 30).


Approach: Follow the steps given below to solve the problem:

Perform level order traversal on the given N-ary tree.
Initialize a queue q for level order traversal.
For every node encountered, push all its children into the queue.
While pushing the children of the current node into the queue, check: if any of these children is equal to the given value X or not. If found to be true, then print all nodes except X which are children of the current as the required answer.
Otherwise, continue to traversing the tree.
Below is the implementation of the above approach:

```javascript

// Javascript program for the above approach

// Structure of a node of N-ary tree
class Node
{
	constructor(key) 
	{
		this.child = [];
		this.key = key;
	}
}

// Function to create a
// new node
function newNode(key)
{
	let temp = new Node(key);
	return temp;
}

// Function to find the
// siblings of the node
/// value
function Siblings(root, value)
{
	let flag = 0;
	
	if (root == null)
		return;
	
	// Stores nodes level wise
	let q = [];
	
	// Push the root
	q.push(root);
	
	// Continue until all
	// levels are traversed
	while (q.length > 0)
	{
		
		// Stores current node
		let temp = q[0];
		q.shift();
		
		// Enqueue all children
		// of the current node
		for(let i = 0; i < temp.child.length; i++)
		{
			
			// If node value is found
			if (temp.child[i].key == value)
			{
				flag = 1;
				
				// Print all children of current
				// node
				// except value as the answer
				for(let j = 0; 
						j < temp.child.length; 
						j++)
				{
					if (value != temp.child[j].key)
						document.write(temp.child[j].key + " ");
				}
				break;
			}
			
			// Push the child nodes
			// of temp into the queue
			q.push(temp.child[i]);
		}
	}
	
	if (flag == 0)
	document.write("No siblings!!");
}

function constructTree()
{
	let root = newNode(10);
	
	(root.child).push(newNode(20));
	(root.child).push(newNode(30));
	(root.child).push(newNode(40));
	(root.child[0].child).push(newNode(50));
	(root.child[0].child).push(newNode(60));
	(root.child[1].child).push(newNode(70));
	(root.child[1].child).push(newNode(80));
	(root.child[2].child).push(newNode(90));
	(root.child[2].child).push(newNode(100));
	(root.child[2].child).push(newNode(110));
	
	return root;
}

// Driver code

// Stores root of the
// constructed tree
let root = constructTree();

let X = 30;

// Print siblings of Node X
Siblings(root, X);

// This code is contributed by divyeshrabadiya07

```

Output: 
20 40
 

Time Complexity: O(N2)
Auxiliary Space: O(N)

#### Number of children of given node in n-ary Tree

Given a node x, find the number of children of x(if it exists) in the given n-ary tree. 

Example : 

Input : x = 50
Output : 3
Explanation : 50 has 3 children having values 40, 100 and 20.

Approach : 


Initialize the number of children as 0.
For every node in the n-ary tree, check if its value is equal to x or not. If yes, then return the number of children.
If the value of x is not equal to the current node then, push all the children of current node in the queue.
Keep Repeating the above step until the queue becomes empty.

```javascript
// javascript program to find number
// of children of given node

// Represents a node of an n-ary tree
class Node
{
	constructor(data)
	{
		this.key = data;
		this.child = []
	}
};

// Function to calculate number
// of children of given node
function numberOfChildren(root, x)
{
	// initialize the numChildren as 0
	var numChildren = 0;

	if (root == null)
		return 0;

	// Creating a queue and pushing the root
	var q = [];
	q.push(root);

	while (q.length != 0)
	{
		var n = q.length;

		// If this node has children
		while (n > 0) 
		{

			// Dequeue an item from queue and
			// check if it is equal to x
			// If YES, then return number of children
			var p = q[0];
			q.shift();
			if (p.key == x) 
			{
				numChildren = numChildren +
							p.child.length;
				return numChildren;
			}

			// push all children of the dequeued item
			for (var i = 0; i < p.child.length; i++)
				q.push(p.child[i]);
			n--;
		}
	}
	return numChildren;
}

// Driver Code
// Creating a generic tree
var root = new Node(20);
(root.child).push(new Node(2));
(root.child).push(new Node(34));
(root.child).push(new Node(50));
(root.child).push(new Node(60));
(root.child).push(new Node(70));
(root.child[0].child).push(new Node(15));
(root.child[0].child).push(new Node(20));
(root.child[1].child).push(new Node(30));
(root.child[2].child).push(new Node(40));
(root.child[2].child).push(new Node(100));
(root.child[2].child).push(new Node(20));
(root.child[0].child[1].child).push(new Node(25));
(root.child[0].child[1].child).push(new Node(50));

// Node whose number of
// children is to be calculated
var x = 50;

// Function calling
document.write(numberOfChildren(root, x));



```

Complexity Analysis:

Time Complexity : O(N), where N is the number of nodes in tree. 
Auxiliary Space : O(N), where N is the number of nodes in tree. 



#### Tree Traversal Techniques – Data Structure and Algorithm Tutorials
Last Updated : 29 Apr, 2024
Tree Traversal techniques include various ways to visit all the nodes of the tree. Unlike linear data structures (Array, Linked List, Queues, Stacks, etc) which have only one logical way to traverse them, trees can be traversed in different ways. In this article, we will discuss about all the tree traversal techniques along with their uses.

Tree Traversal Meaning:
Tree Traversal refers to the process of visiting or accessing each node of the tree exactly once in a certain order. Tree traversal algorithms help us to visit and process all the nodes of the tree. Since tree is not a linear data structure, there are multiple nodes which we can visit after visiting a certain node. There are multiple tree traversal techniques which decide the order in which the nodes of the tree are to be visited.

A Tree Data Structure can be traversed in following ways:

* Depth First Search or DFS
	Inorder Traversal
	Preorder Traversal
	Postorder Traversal
* Level Order Traversal or Breadth First Search or BFS


Inorder Traversal:
Inorder traversal visits the node in the order: Left -> Root -> Right

Algorithm for Inorder Traversal:

Inorder(tree)

Traverse the left subtree, i.e., call Inorder(left->subtree)
Visit the root.
Traverse the right subtree, i.e., call Inorder(right->subtree)
Uses of Inorder Traversal:

In the case of binary search trees (BST), Inorder traversal gives nodes in non-decreasing order.
To get nodes of BST in non-increasing order, a variation of Inorder traversal where Inorder traversal is reversed can be used.
Inorder traversal can be used to evaluate arithmetic expressions stored in expression trees.

```javascript
// Given a binary tree, print its nodes in inorder
function printInorder(node) {
    if (node == null)
        return;

    // First recur on left child */
    printInorder(node.left);

    // Then print the data of node
    console.log(node.key + " ");

    // Now recur on right child
    printInorder(node.right);
}
```

Output
Inorder traversal of binary tree is 
4 2 5 1 3 
Time Complexity: O(N)
Auxiliary Space: If we don’t consider the size of the stack for function calls then O(1) otherwise O(h) where h is the height of the tree. 

Preorder Traversal:
Preorder traversal visits the node in the order: Root -> Left -> Right

Algorithm for Preorder Traversal:

Preorder(tree)

Visit the root.
Traverse the left subtree, i.e., call Preorder(left->subtree)
Traverse the right subtree, i.e., call Preorder(right->subtree) 
Uses of Preorder Traversal:

Preorder traversal is used to create a copy of the tree.
Preorder traversal is also used to get prefix expressions on an expression tree.
Code Snippet for Preorder Traversal:

```javascript
// Given a binary tree, print its nodes in preorder
function printPreorder(node) {
    if (node == null)
        return;

    // First print data of node
    document.write(node.key + " ");

    // Then recur on left subtree
    printPreorder(node.left);

    // Now recur on right subtree
    printPreorder(node.right);
}
```

Output
Preorder traversal of binary tree is 
1 2 4 5 3 
Time Complexity: O(N)
Auxiliary Space: If we don’t consider the size of the stack for function calls then O(1) otherwise O(h) where h is the height of the tree. 

Postorder Traversal: 
Postorder traversal visits the node in the order: Left -> Right -> Root



Algorithm for Postorder Traversal:

Algorithm Postorder(tree)

Traverse the left subtree, i.e., call Postorder(left->subtree)
Traverse the right subtree, i.e., call Postorder(right->subtree)
Visit the root
Uses of Postorder Traversal:

Postorder traversal is used to delete the tree. See the question for the deletion of a tree for details.
Postorder traversal is also useful to get the postfix expression of an expression tree.
Postorder traversal can help in garbage collection algorithms, particularly in systems where manual memory management is used.
Code Snippet for Postorder Traversal:

```javascript
// Given a binary tree, print its nodes according 
// to the "bottom-up" postorder traversal
function printPostorder(node) {
    if (node == null)
        return;

    // First recur on left subtree
    printPostorder(node.left);

    // Then recur on right subtree
    printPostorder(node.right);

    // Now deal with the node
    console.log(node.key + " ");
}
```

Output
Postorder traversal of binary tree is 
4 5 2 3 1 
Level Order Traversal:
Level Order Traversal visits all nodes present in the same level completely before visiting the next level.

Algorithm for Level Order Traversal:

LevelOrder(tree)

Create an empty queue Q
Enqueue the root node of the tree to Q
Loop while Q is not empty
Dequeue a node from Q and visit it
Enqueue the left child of the dequeued node if it exists
Enqueue the right child of the dequeued node if it exists
Uses of Level Order:

Level Order Traversal is mainly used as Breadth First Search to search or process nodes level-by-level.
Level Order traversal is also used for Tree Serialization and Deserialization.
Code Snippet for Level Order Traversal:

```javascript
// Function to perform level order traversal of a binary tree
function printLevelOrder(root) {
    // Create a deque to store nodes for traversal
    const queue = new Deque();
    // Add the root node to the queue
    queue.enqueue(root);
    // Continue traversal until the queue is empty
    while (!queue.isEmpty()) {
        // Remove and get the first node from the queue
        const tempNode = queue.dequeue();
        // Print the data of the current node
        console.log(tempNode.data + " ");

        // Enqueue the left child if it exists
        if (tempNode.left !== null) {
            queue.enqueue(tempNode.left);
        }
        // Enqueue the right child if it exists
        if (tempNode.right !== null) {
            queue.enqueue(tempNode.right);
        }
    }
}
```

Other Tree Traversals:
Boundary Traversal
Diagonal Traversal
1. Boundary Traversal:
Boundary Traversal of a Tree includes:

left boundary (nodes on left excluding leaf nodes)
leaves (consist of only the leaf nodes)
right boundary (nodes on right excluding leaf nodes)
Algorithm for Boundary Traversal:

BoundaryTraversal(tree)

If root is not null:
	Print root’s data
	PrintLeftBoundary(root->left) // Print the left boundary nodes
	PrintLeafNodes(root->left) // Print the leaf nodes of left subtree
	PrintLeafNodes(root->right) // Print the leaf nodes of right subtree
	PrintRightBoundary(root->right) // Print the right boundary nodes

Uses of Boundary Traversal:

Boundary traversal helps visualize the outer structure of a binary tree, providing insights into its shape and boundaries.
Boundary traversal provides a way to access and modify these nodes, enabling operations such as pruning or repositioning of boundary nodes.
2. Diagonal Traversal
In the Diagonal Traversal of a Tree, all the nodes in a single diagonal will be printed one by one.

Algorithm for Diagonal Traversal:

DiagonalTraversal(tree):

If root is not null:
	Create an empty map
		DiagonalTraversalUtil(root, 0, M) // Call helper function with initial diagonal level 0
		For each key-value pair (diagonalLevel, nodes) in M:
			For each node in nodes:
			Print node’s data


DiagonalTraversalUtil(node, diagonalLevel, M):

If node is null:
Return
If diagonalLevel is not present in M:
	Create a new list in M for diagonalLevel
Append node’s data to the list at M[diagonalLevel]
DiagonalTraversalUtil(node->left, diagonalLevel + 1, M) // Traverse left child with increased diagonal level
DiagonalTraversalUtil(node->right, diagonalLevel, M) // Traverse right child with same diagonal level

Uses of Diagonal Traversal:

Diagonal traversal helps in visualizing the hierarchical structure of binary trees, particularly in tree-based data structures like binary search trees (BSTs) and heap trees.
Diagonal traversal can be utilized to calculate path sums along diagonals in a binary tree.
Frequently Asked Questions (FAQs) on Tree Traversal Techniques:

1. What are tree traversal techniques?
Tree traversal techniques are methods used to visit and process all nodes in a tree data structure. They allow you to access each node exactly once in a systematic manner.

2. What are the common types of tree traversal?
The common types of tree traversal are: Inorder traversal, Preorder traversal, Postorder traversal, Level order traversal (Breadth-First Search)

3. What is Inorder traversal?
Inorder traversal is a depth-first traversal method where nodes are visited in the order: left subtree, current node, right subtree.

4. What is preorder traversal?
Preorder traversal is a depth-first traversal method where nodes are visited in the order: current node, left subtree, right subtree.

5. What is postorder traversal?
Postorder traversal is a depth-first traversal method where nodes are visited in the order: left subtree, right subtree, current node.

6. What is level order traversal?
Level order traversal, also known as Breadth-First Search (BFS), visits nodes level by level, starting from the root and moving to the next level before traversing deeper.

7. When should I use each traversal technique?
Inorder traversal is often used for binary search trees to get nodes in sorted order.

Preorder traversal is useful for creating a copy of the tree.

Postorder traversal is commonly used in expression trees to evaluate expressions.

Level order traversal is helpful for finding the shortest path between nodes.

8. How do I implement tree traversal algorithms?
Tree traversal algorithms can be implemented recursively or iteratively, depending on the specific requirements and programming language being used.

9. Can tree traversal algorithms be applied to other tree-like structures?
Yes, tree traversal algorithms can be adapted to traverse other tree-like structures such as binary heaps, n-ary trees, and graphs represented as trees.

10. Are there any performance considerations when choosing a traversal technique?
Performance considerations depend on factors such as the size and shape of the tree, available memory, and specific operations being performed during traversal. In general, the choice of traversal technique may affect the efficiency of certain operations, so it’s important to choose the most suitable method for your specific use case.

___

### Árvore Binária

Binary Tree is a non-linear data structure where each node has at most two children. In this article, we will cover all the basics of Binary Tree, Operations on Binary Tree, its implementation, advantages, disadvantages which will help you solve all the problems based on Binary Tree.

What is Binary Tree?
Binary tree is a tree data structure(non-linear) in which each node can have at most two children which are referred to as the left child and the right child. 

The topmost node in a binary tree is called the root, and the bottom-most nodes are called leaves. A binary tree can be visualized as a hierarchical structure with the root at the top and the leaves at the bottom.

Representation of Binary Tree
Each node in a Binary Tree has three parts:

Data
Pointer to the left child
Pointer to the right child


<script>
/* Class containing left and right child of current
node and key value*/

class Node
{
    constructor(item)
    {
        this.key = item;
        this.left = this.right = null;
    }
}

// This code is contributed by umadevi9616 
</script>


Types of Binary Tree
Binary Tree can be classified into multiples types based on multiple factors:

On the basis of Number of Children
	Full Binary Tree
	Degenerate Binary Tree
	Skewed Binary Trees
On the basis of Completion of Levels
	Complete Binary Tree
	Perfect Binary Tree
	Balanced Binary Tree
On the basis of Node Values:
	Binary Search Tree
	AVL Tree
	Red Black Tree
	B Tree
	B+ Tree
	Segment Tree
	

Operations On Binary Tree
1. Insertion in Binary Tree
We can insert a node anywhere in a binary tree by inserting the node as the left or right child of any node or by making the node as root of the tree.

Algorithm to insert a node in a Binary Tree:

Check if there is a node in the binary tree, which has missing left child. If such a node exists, then insert the new node as its left child.
Check if there is a node in the binary tree, which has missing right child. If such a node exists, then insert the new node as its right child.
If we don’t find any node with missing left or right child, then find the node which has both the children missing and insert the node as its left or right child.

2. Traversal of Binary Tree
Traversal of Binary Tree involves visiting all the nodes of the binary tree. Tree Traversal algorithms can be classified broadly into two categories:

Depth-First Search (DFS) Algorithms
Breadth-First Search (BFS) Algorithms

Depth-First Search (DFS) algorithms:

Preorder Traversal (current-left-right): Visit the current node before visiting any nodes inside the left or right subtrees. Here, the traversal is root – left child – right child. It means that the root node is traversed first then its left child and finally the right child.

Inorder Traversal (left-current-right): Visit the current node after visiting all nodes inside the left subtree but before visiting any node within the right subtree. Here, the traversal is left child – root – right child.  It means that the left child is traversed first then its root node and finally the right child.

Postorder Traversal (left-right-current): Visit the current node after visiting all the nodes of the left and right subtrees.  Here, the traversal is left child – right child – root.  It means that the left child has traversed first then the right child and finally its root node.

Breadth-First Search (BFS) algorithms:

Level Order Traversal:  Visit nodes level-by-level and left-to-right fashion at the same level. Here, the traversal is level-wise. It means that the most left child has traversed first and then the other children of the same level from left to right have traversed.

3. Deletion in Binary Tree
We can delete any node in the binary tree and rearrange the nodes after deletion to again form a valid binary tree.

Algorithm to delete a node in a Binary Tree:

Starting at the root, find the deepest and rightmost node in the binary tree and the node which we want to delete. 
Replace the deepest rightmost node’s data with the node to be deleted. 
Then delete the deepest rightmost node.

4. Searching in Binary Tree
We can search for an element in the node by using any of the traversal techniques.

Algorithm to search a node in a Binary Tree:

Start from the root node.
Check if the current node’s value is equal to the target value.
If the current node’s value is equal to the target value, then this node is the required node.
Otherwise, if the node’s value is not equal to the target value, start the search in the left and right child.
If we do not find any node whose value is equal to target, then the value is not present in the tree.

```javascript
// Node class to define the structure of the node
class Node {
    constructor(val) {
        this.data = val;
        this.left = null;
        this.right = null;
    }
}

// Function to insert nodes
function insert(root, data) {
    // If tree is empty, new node becomes the root
    if (root === null) {
        root = new Node(data);
        return root;
    }
    // queue to traverse the tree and find the position to
    // insert the node
    const q = [];
    q.push(root);
    while (q.length !== 0) {
        const temp = q.shift();
        // Insert node as the left child of the parent node
        if (temp.left === null) {
            temp.left = new Node(data);
            break;
        }
        // If the left child is not null push it to the
        // queue
        else
            q.push(temp.left);
        // Insert node as the right child of parent node
        if (temp.right === null) {
            temp.right = new Node(data);
            break;
        }
        // If the right child is not null push it to the
        // queue
        else
            q.push(temp.right);
    }
    return root;
}

/* function to delete the given deepest node
(d_node) in binary tree */
function deletDeepest(root, d_node) {
    const q = [];
    q.push(root);
    // Do level order traversal until last node
    let temp;
    while (q.length !== 0) {
        temp = q.shift();
        if (temp === d_node) {
            temp = null;
            delete d_node;
            return;
        }
        if (temp.right) {
            if (temp.right === d_node) {
                temp.right = null;
                delete d_node;
                return;
            }
            else
                q.push(temp.right);
        }
        if (temp.left) {
            if (temp.left === d_node) {
                temp.left = null;
                delete d_node;
                return;
            }
            else
                q.push(temp.left);
        }
    }
}

/* function to delete element in binary tree */
function deletion(root, key) {
    if (!root)
        return null;
    if (root.left === null && root.right === null) {
        if (root.data === key)
            return null;
        else
            return root;
    }
    const q = [];
    q.push(root);
    let temp;
    let key_node = null;
    // Do level order traversal to find deepest
    // node(temp) and node to be deleted (key_node)
    while (q.length !== 0) {
        temp = q.shift();
        if (temp.data === key)
            key_node = temp;
        if (temp.left)
            q.push(temp.left);
        if (temp.right)
            q.push(temp.right);
    }
    if (key_node !== null) {
        const x = temp.data;
        key_node.data = x;
        deletDeepest(root, temp);
    }
    return root;
}

// Inorder tree traversal (Left - Root - Right)
function inorderTraversal(root) {
    if (!root)
        return;
    inorderTraversal(root.left);
    console.log(root.data + " ");
    inorderTraversal(root.right);
}

// Preorder tree traversal (Root - Left - Right)
function preorderTraversal(root) {
    if (!root)
        return;
    console.log(root.data + " ");
    preorderTraversal(root.left);
    preorderTraversal(root.right);
}

// Postorder tree traversal (Left - Right - Root)
function postorderTraversal(root) {
    if (root === null)
        return;
    postorderTraversal(root.left);
    postorderTraversal(root.right);
    console.log(root.data + " ");
}

// Function for Level order tree traversal
function levelorderTraversal(root) {
    if (root === null)
        return;

    // Queue for level order traversal
    const q = [];
    q.push(root);
    while (q.length !== 0) {
        const temp = q.shift();
        console.log(temp.data + " ");
        // Push left child in the queue
        if (temp.left)
            q.push(temp.left);
        // Push right child in the queue
        if (temp.right)
            q.push(temp.right);
    }
}

/* Driver function to check the above algorithm. */
let root = null;
// Insertion of nodes
root = insert(root, 10);
root = insert(root, 20);
root = insert(root, 30);
root = insert(root, 40);

console.log("Preorder traversal: ");
preorderTraversal(root);

console.log("\nInorder traversal: ");
inorderTraversal(root);

console.log("\nPostorder traversal: ");
postorderTraversal(root);

console.log("\nLevel order traversal: ");
levelorderTraversal(root);

// Delete the node with data = 20
root = deletion(root, 20);

console.log("\nInorder traversal after deletion: ");
inorderTraversal(root);
```

Output
Preorder traversal: 10 20 40 30 
Inorder traversal: 40 20 10 30 
Postorder traversal: 40 20 30 10 
Level order traversal: 10 20 30 40 
Inorder traversal after deletion: 40 10 30 

We can use Morris Traversal to traverse all the nodes of the binary tree in O(n) time complexity but with O(1) space complexity.

Advantages of Binary Tree

Efficient Search: Binary trees are efficient when searching for a specific element, as each node has at most two child nodes, allowing for binary search algorithms to be used.

Memory Efficient: Binary trees require lesser memory as compared to other tree data structures, therefore they are memory-efficient.

Binary trees are relatively easy to implement and understand as each node has at most two children, left child and right child.

Disadvantages of Binary Tree

Limited structure: Binary trees are limited to two child nodes per node, which can limit their usefulness in certain applications. For example, if a tree requires more than two child nodes per node, a different tree structure may be more suitable.

Unbalanced trees: Unbalanced binary trees, where one subtree is significantly larger than the other, can lead to inefficient search operations. This can occur if the tree is not properly balanced or if data is inserted in a non-random order.

Space inefficiency: Binary trees can be space inefficient when compared to other data structures. This is because each node requires two child pointers, which can be a significant amount of memory overhead for large trees.

Slow performance in worst-case scenarios: In the worst-case scenario, a binary tree can become degenerate or skewed, meaning that each node has only one child. In this case, search operations can degrade to O(n) time complexity, where n is the number of nodes in the tree.

Applications of Binary Tree

Binary Tree can be used to represent hierarchical data.

Huffman Coding trees are used in data compression algorithms.

Priority Queue is another application of binary tree that is used for searching maximum or minimum in O(1) time complexity.

Useful for indexing segmented at the database is useful in storing cache in the system,

Binary trees can be used to implement decision trees, a type of machine learning algorithm used for classification and regression analysis.

Frequently Asked Questions on Binary Tree
1. What is a binary tree?
A binary tree is a non-linear data structure consisting of nodes, where each node has at most two children (left child and the right child).

2. What are the types of binary trees?
Binary trees can be classified into various types, including full binary trees, complete binary trees, perfect binary trees, balanced binary trees (such as AVL trees and Red-Black trees), and degenerate (or pathological) binary trees.

3. What is the height of a binary tree?
The height of a binary tree is the length of the longest path from the root node to a leaf node. It represents the number of edges in the longest path from the root node to a leaf node.

4. What is the depth of a node in a binary tree?
The depth of a node in a binary tree is the length of the path from the root node to that particular node. The depth of the root node is 0.

5. How do you perform tree traversal in a binary tree?
Tree traversal in a binary tree can be done in different ways: In-order traversal, Pre-order traversal, Post-order traversal, and Level-order traversal (also known as breadth-first traversal).

6. What is an Inorder traversal in Binary Tree?
In Inorder traversal, nodes are recursively visited in this order: left child, root, right child. This traversal results in nodes being visited in non-decreasing order in a binary search tree.

7. What is a Preorder traversal in Binary Tree?
In Preorder traversal, nodes are recursively visited in this order: root, left child, right child. This traversal results in root node being the first node to be visited.

8. What is a Postorder traversal in Binary Tree?
In Postorder traversal, nodes are recursively visited in this order: left child, right child and root. This traversal results in root node being the last node to be visited.

9. What is the difference between a Binary Tree and a Binary Search Tree?
A binary tree is a hierarchical data structure where each node has at most two children, whereas a binary search tree is a type of binary tree in which the left child of a node contains values less than the node’s value, and the right child contains values greater than the node’s value.

10. What is a balanced binary tree?
A balanced binary tree is a binary tree in which the height of the left and right subtrees of every node differ by at most one. Balanced trees help maintain efficient operations such as searching, insertion, and deletion with time complexities close to O(log n).

Conclusion:
Tree is a hierarchical data structure. Main uses of trees include maintaining hierarchical data, providing moderate access and insert/delete operations. Binary trees are special cases of tree where every node has at most two children.

___


### BST - Árvores Binárias de Busca 

Binary Search Tree is a data structure used in computer science for organizing and storing data in a sorted manner. Binary search tree follows all properties of binary tree and its left child contains values less than the parent node and the right child contains values greater than the parent node. This hierarchical structure allows for efficient Searching, Insertion, and Deletion operations on the data stored in the tree.

Properties of Binary Search Tree:
The left subtree of a node contains only nodes with keys lesser than the node’s key.
The right subtree of a node contains only nodes with keys greater than the node’s key.
This means everything to the left of the root is less than the value of the root and everything to the right of the root is greater than the value of the root. Due to this performing, a binary search is very easy.
The left and right subtree each must also be a binary search tree.  
There must be no duplicate nodes(BST may have duplicate values with different handling approaches)

Handling duplicate values in the Binary Search Tree:
We must follow a consistent process throughout i.e. either store duplicate value at the left or store the duplicate value at the right of the root, but be consistent with your approach.

#### Basic Operations on Binary Search Tree:
1. Searching a node in BST:
Searching in BST means to locate a specific node in the data structure. In Binary search tree, searching a node is easy because of its a specific order. The steps of searching a node in Binary Search tree are listed as follows –

1. First, compare the element to be searched with the root element of the tree.
* If root is matched with the target element, then return the node’s location.
* If it is not matched, then check whether the item is less than the root element, if it is smaller than the root element, then move to the left subtree.
* If it is larger than the root element, then move to the right subtree.
2. Repeat the above procedure recursively until the match is found.
3. If the element is not found or not present in the tree, then return NULL.

```javascript
// Javascript function to search a given key in a given BST

class Node {
constructor(key) {
    this.key = key;
    this.left = null;
    this.right = null;
}
}

// A utility function to insert
// a new node with given key in BST
function insert(node, key) {
// If the tree is empty, return a new node
if (node === null) {
    return new Node(key);
}

// Otherwise, recur down the tree
if (key < node.key) {
    node.left = insert(node.left, key);
} else if (key > node.key) {
    node.right = insert(node.right, key);
}

// Return the (unchanged) node pointer
return node;
}

// Utility function to search a key in a BST
function search(root, key) {
// Base Cases: root is null or key is present at root
if (root === null || root.key === key) {
    return root;
}

// Key is greater than root's key
if (root.key < key) {
    return search(root.right, key);
}

// Key is smaller than root's key
return search(root.left, key);
}

```


2. Insert a node into a BST:
A new key is always inserted at the leaf. Start searching a key from the root till a leaf node. Once a leaf node is found, the new node is added as a child of the leaf node.

```javascript
// Given Node Structure
class Node
{
    constructor(key){
        this.key = key;
        this.left = null;
        this.right = null;
    }
}

// Function to insert a new node with
// given key in BST
function insert(node, key)
{
    
    // If the tree is empty, return a new node
    if (node == null)
        return new Node(key);

    // Otherwise, recur down the tree
    if (key < node.key)
    {
        node.left = insert(node.left, key);
    }
    else if (key > node.key)
    {
        node.right = insert(node.right, key);
    }

    // Return the node pointer
    return node;
}
```

Time Complexity: O(N), where N is the number of nodes of the BST 
Auxiliary Space: O(1) 

3. Delete a Node of BST:
It is used to delete a node with specific key from the BST and return the new BST.

Different scenarios for deleting the node:

Node to be deleted is the leaf node :
Its simple you can just null it out.

Node to be deleted has one child :
You can just replace the node with the child node.

Node to be deleted has two child :
Here we have to delete the node is such a way, that the resulting tree follows the properties of a BST.  The trick is to find the inorder successor of the node. Copy contents of the inorder successor to the node, and delete the inorder successor.

Take Care of following things while deleting a node of a BST:

1. Need to figure out what will be the replacement of the node to be deleted.
2. Want minimal disruption to the existing tree structure
3. Can take the replacement node from the deleted nodes left or right subtree.
4. If taking if from the left subtree, we have to take the largest value in the left subtree.
5. If taking if from the right subtree, we have to take the smallest value in the right subtree.

```java
// Java program for Delete a Node of BST
class GFG {

    // Given Node node
    static class node {
        int key;
        node left, right;
    };

    // Function to create a new BST node
    static node newNode(int item)
    {
        node temp = new node();
        temp.key = item;
        temp.left = temp.right = null;
        return temp;
    }

    // Function to insert a new node with
    // given key in BST
    static node insert(node node, int key)
    {
        // If the tree is empty, return a new node
        if (node == null)
            return newNode(key);

        // Otherwise, recur down the tree
        if (key < node.key) {
            node.left = insert(node.left, key);
        }
        else if (key > node.key) {
            node.right = insert(node.right, key);
        }

        // Return the node
        return node;
    }
    // Function that returns the node with minimum
    // key value found in that tree
    static node minValueNode(node node)
    {
        node current = node;

        // Loop down to find the leftmost leaf
        while (current != null && current.left != null)
            current = current.left;

        return current;
    }

    // Function that deletes the key and
    // returns the new root
    static node deleteNode(node root, int key)
    {
        // base Case
        if (root == null)
            return root;

        // If the key to be deleted is
        // smaller than the root's key,
        // then it lies in left subtree
        if (key < root.key) {
            root.left = deleteNode(root.left, key);
        }

        // If the key to be deleted is
        // greater than the root's key,
        // then it lies in right subtree
        else if (key > root.key) {

            root.right = deleteNode(root.right, key);
        }

        // If key is same as root's key,
        // then this is the node
        // to be deleted
        else {

            // Node with only one child
            // or no child
            if (root.left == null) {
                node temp = root.right;
                return temp;
            }
            else if (root.right == null) {
                node temp = root.left;
                return temp;
            }

            // Node with two children:
            // Get the inorder successor(smallest
            // in the right subtree)
            node temp = minValueNode(root.right);

            // Copy the inorder successor's
            // content to this node
            root.key = temp.key;

            // Delete the inorder successor
            root.right = deleteNode(root.right, temp.key);
        }
        return root;
    }

```

4. Traversal (Inorder traversal of BST) :
In case of binary search trees (BST), Inorder traversal gives nodes in non-decreasing order. We visit the left child first, then the root, and then the right child.


```java
import java.io.*;

// Java program for Inorder Traversal
class GFG {

    // Given Node node
    static class node {
        int key;
        node left, right;
    };

    // Function to create a new BST node
    static node newNode(int item)
    {
        node temp = new node();
        temp.key = item;
        temp.left = temp.right = null;
        return temp;
    }

    // Function to insert a new node with
    // given key in BST
    static node insert(node node, int key)
    {
        // If the tree is empty, return a new node
        if (node == null)
            return newNode(key);

        // Otherwise, recur down the tree
        if (key < node.key) {
            node.left = insert(node.left, key);
        }
        else if (key > node.key) {
            node.right = insert(node.right, key);
        }

        // Return the node
        return node;
    }

    // Function to do inorder traversal of BST
    static void inorder(node root)
    {
        if (root != null) {
            inorder(root.left);
            System.out.print(" " + root.key);
            inorder(root.right);
        }
    }

    // Driver Code
    public static void main(String[] args)
    {

        /* Let us create following BST
                50
             /     \
            30      70
           /  \    /  \
         20   40  60   80
     */
        node root = null;

        // inserting value 50
        root = insert(root, 50);

        // inserting value 30
        insert(root, 30);

        // inserting value 20
        insert(root, 20);

        // inserting value 40
        insert(root, 40);

        // inserting value 70
        insert(root, 70);

        // inserting value 60
        insert(root, 60);

        // inserting value 80
        insert(root, 80);

        // print the BST
        inorder(root);
    }
}
// This code is contributed by abhijitjadhav1998
```

Output
 20 30 40 50 60 70 80
Time Complexity: O(N), where N is the number of nodes of the BST 
Auxiliary Space: O(1) 

**Applications of BST**:

* Graph algorithms: BSTs can be used to implement graph algorithms, such as in minimum spanning tree algorithms.

* Priority Queues: BSTs can be used to implement priority queues, where the element with the highest priority is at the root of the tree, and elements with lower priority are stored in the subtrees.

* Self-balancing binary search tree: BSTs can be used as a self-balancing data structures such as AVL tree and Red-black tree.

* Data storage and retrieval: BSTs can be used to store and retrieve data quickly, such as in databases, where searching for a specific record can be done in logarithmic time.

**Advantages**:

* Fast search: Searching for a specific value in a BST has an average time complexity of O(log n), where n is the number of nodes in the tree. This is much faster than searching for an element in an array or linked list, which have a time complexity of O(n) in the worst case.

* In-order traversal: BSTs can be traversed in-order, which visits the left subtree, the root, and the right subtree. This can be used to sort a dataset.

* Space efficient: BSTs are space efficient as they do not store any redundant information, unlike arrays and linked lists.

**Disadvantages**:

* Skewed trees: If a tree becomes skewed, the time complexity of search, insertion, and deletion operations will be O(n) instead of O(log n), which can make the tree inefficient.

* Additional time required: Self-balancing trees require additional time to maintain balance during insertion and deletion operations.

* Efficiency: BSTs are not efficient for datasets with many duplicates as they will waste space.

**FAQ’s (Frequently asked questions) on Binary Search Tree**:

1. What is a Binary Search Tree?
A binary search tree (BST) is a binary tree where every node in the left subtree is less than the root, and every node in the right subtree is of a value greater than the root. The properties of a binary search tree are recursive: if we consider any node as a “root,” these properties will remain true.

2. What is the Binary Search Tree Operation?
There are major three operations in Binary Search Tree: 1. Insertion, 2. Deletion, 3. Searching. Because of its properties its efficient to search any element in Binary Search Tree.

3. What is Binary Search Tree and AVL tree?
Binary Search Tree: A binary search tree (BST) is a binary tree where every node in the left subtree is less than the root, and every node in the right subtree is of a value greater than the root.

AVL Tree: Binary search trees (BSTs) that self-balance and rotate automatically are known as AVL trees.

4. What are the uses of Binary Search Tree?
Binary search trees can be used to implement abstract data types such as dynamic sets, lookup tables and priority queues, and used in sorting algorithms such as tree sort.

5. What is the difference between binary search tree and binary tree ?
A Binary search tree is a tree that follows some order to arrange the elements, whereas the binary tree does not follow any order.

___ 


### AVL

An AVL tree defined as a self-balancing Binary Search Tree (BST) where the difference between heights of left and right subtrees for any node cannot be more than one.

The difference between the heights of the left subtree and the right subtree for any node is known as the balance factor of the node.

The AVL tree is named after its inventors, Georgy Adelson-Velsky and Evgenii Landis, who published it in their 1962 paper “An algorithm for the organization of information”.

Operations on an AVL Tree:
Insertion
Deletion
Searching [It is similar to performing a search in BST]
Rotating the subtrees in an AVL Tree:
An AVL tree may rotate in one of the following four ways to keep itself balanced:

Left Rotation:

When a node is added into the right subtree of the right subtree, if the tree gets out of balance, we do a single left rotation.

Right Rotation:

If a node is added to the left subtree of the left subtree, the AVL tree may get out of balance, we do a single right rotation.

avl-tree
Right-Rotation in AVL Tree

Left-Right Rotation:

A left-right rotation is a combination in which first left rotation takes place after that right rotation executes.


Left-Right Rotation in AVL tree

Right-Left Rotation:

A right-left rotation is a combination in which first right rotation takes place after that left rotation executes.


Right-Left Rotation in AVL tree

Applications of AVL Tree:
It is used to index huge records in a database and also to efficiently search in that.
For all types of in-memory collections, including sets and dictionaries, AVL Trees are used.
Database applications, where insertions and deletions are less common but frequent data lookups are necessary
Software that needs optimized search.
It is applied in corporate areas and storyline games.

Advantages of AVL Tree:
AVL trees can self-balance themselves.
It is surely not skewed.
It provides faster lookups than Red-Black Trees
Better searching time complexity compared to other trees like binary tree.
Height cannot exceed log(N), where, N is the total number of nodes in the tree.

Disadvantages of AVL Tree:
It is difficult to implement.
It has high constant factors for some of the operations.
Less used compared to Red-Black trees.
Due to its rather strict balance, AVL trees provide complicated insertion and removal operations as more rotations are performed.
Take more processing for balancing.

___ 


### RUBRO NEGRA

Binary search trees are a fundamental data structure, but their performance can suffer if the tree becomes unbalanced. Red Black Trees are a type of balanced binary search tree that use a set of rules to maintain balance, ensuring logarithmic time complexity for operations like insertion, deletion, and searching, regardless of the initial shape of the tree. Red Black Trees are self-balancing, using a simple color-coding scheme to adjust the tree after each modification.

Properties of Red-Black Trees

Node Color: Each node is either red or black.
Root Property: The root of the tree is always black.
Red Property: Red nodes cannot have red children (no two consecutive red nodes on any path).
Black Property: Every path from a node to its descendant null nodes (leaves) has the same number of black nodes.
Leaf Property: All leaves (NIL nodes) are black.
These properties ensure that the longest path from the root to any leaf is no more than twice as long as the shortest path, maintaining the tree’s balance and efficient performance.

The Correct Red-Black Tree in above image ensures that every path from the root to a leaf node has the same number of black nodes. In this case,​ there is one (excluding the root node).

The Incorrect Red Black Tree does not follow the red-black properties as two red nodes are adjacent to each other. Another problem is that one of the paths to a leaf node has zero black nodes, whereas the other two contain a black node.

Why Red-Black Trees?
Most of the BST operations (e.g., search, max, min, insert, delete.. etc) take O(h) time where h is the height of the BST. The cost of these operations may become O(n) for a skewed Binary tree. If we make sure that the height of the tree remains O(log n) after every insertion and deletion, then we can guarantee an upper bound of O(log n) for all these operations. The height of a Red-Black tree is always O(log n) where n is the number of nodes in the tree. 

Sr. 	No.	Algorithm	Time Complexity
1.	Search			O(log n)
2.	Insert			O(log n)
3.	Delete			O(log n)

Comparison with AVL Tree:
The AVL trees are more balanced compared to Red-Black Trees, but they may cause more rotations during insertion and deletion. So if your application involves frequent insertions and deletions, then Red-Black trees should be preferred. And if the insertions and deletions are less frequent and search is a more frequent operation, then AVL tree should be preferred over the Red-Black Tree.

How does a Red-Black Tree ensure balance?
A simple example to understand balancing is, that a chain of 3 nodes is not possible in the Red-Black tree. We can try any combination of colors and see if all of them violate the Red-Black tree property. 

Interesting points about Red-Black Tree:
The black height of the red-black tree is the number of black nodes on a path from the root node to a leaf node. Leaf nodes are also counted as black nodes. So, a red-black tree of height h has black height >= h/2.
Height of a red-black tree with n nodes is h<= 2 log2(n + 1).
All leaves (NIL) are black.
The black depth of a node is defined as the number of black nodes from the root to that node i.e the number of black ancestors.
Basic Operations on Red-Black Tree:
The basic operations on a Red-Black Tree include:

Insertion
Search
Deletion
Rotation

1. Insertion
Inserting a new node in a Red-Black Tree involves a two-step process: performing a standard binary search tree (BST) insertion, followed by fixing any violations of Red-Black properties.

Insertion Steps

1. BST Insert: Insert the new node like in a standard BST.
2. Fix Violations:
	If the parent of the new node is black, no properties are violated.
	If the parent is red, the tree might violate the Red Property, requiring fixes.
	
Fixing Violations During Insertion

After inserting the new node as a red node, we might encounter several cases depending on the colors of the node’s parent and uncle (the sibling of the parent):

Case 1: Uncle is Red: Recolor the parent and uncle to black, and the grandparent to red. Then move up the tree to check for further violations.

Case 2: Uncle is Black:
	Sub-case 2.1: Node is a right child: Perform a left rotation on the parent.
	Sub-case 2.2: Node is a left child: Perform a right rotation on the grandparent and recolor appropriately.

2. Searching
Searching for a node in a Red-Black Tree is similar to searching in a standard Binary Search Tree (BST). The search operation follows a straightforward path from the root to a leaf, comparing the target value with the current node’s value and moving left or right accordingly.

Search Steps

1. Start at the Root: Begin the search at the root node.
2. Traverse the Tree:
	If the target value is equal to the current node’s value, the node is found.
	If the target value is less than the current node’s value, move to the left child.
	If the target value is greater than the current node’s value, move to the right child.
3. Repeat: Continue this process until the target value is found or a NIL node is reached (indicating the value is not present in the tree).


3. Deletion
Deleting a node from a Red-Black Tree also involves a two-step process: performing the BST deletion, followed by fixing any violations that arise.

Deletion Steps

1. BST Deletion: Remove the node using standard BST rules.
2. Fix Double Black:
   If a black node is deleted, a “double black” condition might arise, which requires specific fixes.

Fixing Violations During Deletion

When a black node is deleted, we handle the double black issue based on the sibling’s color and the colors of its children:

Case 1: Sibling is Red: Rotate the parent and recolor the sibling and parent.
Case 2: Sibling is Black:
	Sub-case 2.1: Sibling’s children are black: Recolor the sibling and propagate the double black upwards.
	Sub-case 2.2: At least one of the sibling’s children is red:
		If the sibling’s far child is red: Perform a rotation on the parent and sibling, and recolor appropriately.
		If the sibling’s near child is red: Rotate the sibling and its child, then handle as above.
		
4. Rotation
Rotations are fundamental operations in maintaining the balanced structure of a Red-Black Tree (RBT). They help to preserve the properties of the tree, ensuring that the longest path from the root to any leaf is no more than twice the length of the shortest path. Rotations come in two types: left rotations and right rotations.

1. Left Rotation
A left rotation at node 𝑥x moves 𝑥x down to the left and its right child 𝑦y up to take 𝑥x’s place.

Before Rotation:

    x                                              
     \                                             
      y                                                         
     / \                                                     
    a   b                                                     

After Left Rotation:

      y
     / \
    x   b
   /
  a
  
Left Rotation Steps:
1. Set y to be the right child of x.
2. Move y’s left subtree to x’s right subtree.
3. Update the parent of x and y.
4. Update x’s parent to point to y instead of x.
5. Set y’s left child to x.
6. Update x’s parent to y.

2. Right Rotation
A right rotation at node 𝑥x moves 𝑥x down to the right and its left child 𝑦y up to take 𝑥x’s place.

Befor Right Rotation:    

      x
     /
    y
   / \
  a   b

After Right Rotation:

    y
   / \
  a   x
     /
    b


Right Rotation Steps:

1. Set y to be the left child of x.
2. Move y’s right subtree to x’s left subtree.
3. Update the parent of x and y.
4. Update x’s parent to point to y instead of x.
5. Set y’s right child to x.
6. Update x’s parent to y.

When to Perform Rotations?
Rotations in Red-Black Trees are typically performed during insertions and deletions to maintain the properties of the tree. Below are the scenarios for rotations:

1. Fixing Violations after Insertion
When a new node is inserted, it is always colored red. This can create violations of Red-Black Tree properties, specifically:

* The root must be black.
* Red nodes cannot have red children.

Case Analysis for Fixing Insertions:

Case 1: Recoloring and Propagating Upwards
	If the parent and uncle of the new node are both red, recolor the parent and uncle to black, and the grandparent to red. Then, recursively apply the fix-up to the grandparent.
Case 2: Rotation and Recoloring
	If the new node’s uncle is black and the new node is the right child of a left child (or vice versa), perform a rotation to move the new node up and align it.
	If the new node’s uncle is black and the new node is the left child of a left child (or right of a right), perform a rotation and recolor the parent and grandparent to fix the violation.
	
	
2. Fixing Violations after Deletion

After deletion, the tree might need fixing to restore properties:
* When a black node is removed, or a red node is replaced by a black node, a double-black situation can arise.

Case Analysis for Fixing Deletions:

Case 1: Sibling is Red
* Recolor the sibling and the parent, and perform a rotation.
Case 2: Sibling is Black with Black Children
* Recolor the sibling to red and move the problem up to the parent.
Case 3: Sibling is Black with at least one Red Child
* Rotate and recolor to fix the double-black issue.

```c++
#include <iostream>
using namespace std;

// Node structure for the Red-Black Tree
struct Node {
    int data;
    string color;
    Node *left, *right, *parent;

    Node(int data)
        : data(data)
        , color("RED")
        , left(nullptr)
        , right(nullptr)
        , parent(nullptr)
    {
    }
};

// Red-Black Tree class
class RedBlackTree {
private:
    Node* root;
    Node* NIL;

    // Utility function to perform left rotation
    void leftRotate(Node* x)
    {
        Node* y = x->right;
        x->right = y->left;
        if (y->left != NIL) {
            y->left->parent = x;
        }
        y->parent = x->parent;
        if (x->parent == nullptr) {
            root = y;
        }
        else if (x == x->parent->left) {
            x->parent->left = y;
        }
        else {
            x->parent->right = y;
        }
        y->left = x;
        x->parent = y;
    }

    // Utility function to perform right rotation
    void rightRotate(Node* x)
    {
        Node* y = x->left;
        x->left = y->right;
        if (y->right != NIL) {
            y->right->parent = x;
        }
        y->parent = x->parent;
        if (x->parent == nullptr) {
            root = y;
        }
        else if (x == x->parent->right) {
            x->parent->right = y;
        }
        else {
            x->parent->left = y;
        }
        y->right = x;
        x->parent = y;
    }

    // Function to fix Red-Black Tree properties after
    // insertion
    void fixInsert(Node* k)
    {
        while (k != root && k->parent->color == "RED") {
            if (k->parent == k->parent->parent->left) {
                Node* u = k->parent->parent->right; // uncle
                if (u->color == "RED") {
                    k->parent->color = "BLACK";
                    u->color = "BLACK";
                    k->parent->parent->color = "RED";
                    k = k->parent->parent;
                }
                else {
                    if (k == k->parent->right) {
                        k = k->parent;
                        leftRotate(k);
                    }
                    k->parent->color = "BLACK";
                    k->parent->parent->color = "RED";
                    rightRotate(k->parent->parent);
                }
            }
            else {
                Node* u = k->parent->parent->left; // uncle
                if (u->color == "RED") {
                    k->parent->color = "BLACK";
                    u->color = "BLACK";
                    k->parent->parent->color = "RED";
                    k = k->parent->parent;
                }
                else {
                    if (k == k->parent->left) {
                        k = k->parent;
                        rightRotate(k);
                    }
                    k->parent->color = "BLACK";
                    k->parent->parent->color = "RED";
                    leftRotate(k->parent->parent);
                }
            }
        }
        root->color = "BLACK";
    }

    // Inorder traversal helper function
    void inorderHelper(Node* node)
    {
        if (node != NIL) {
            inorderHelper(node->left);
            cout << node->data << " ";
            inorderHelper(node->right);
        }
    }

    // Search helper function
    Node* searchHelper(Node* node, int data)
    {
        if (node == NIL || data == node->data) {
            return node;
        }
        if (data < node->data) {
            return searchHelper(node->left, data);
        }
        return searchHelper(node->right, data);
    }

public:
    // Constructor
    RedBlackTree()
    {
        NIL = new Node(0);
        NIL->color = "BLACK";
        NIL->left = NIL->right = NIL;
        root = NIL;
    }

    // Insert function
    void insert(int data)
    {
        Node* new_node = new Node(data);
        new_node->left = NIL;
        new_node->right = NIL;

        Node* parent = nullptr;
        Node* current = root;

        // BST insert
        while (current != NIL) {
            parent = current;
            if (new_node->data < current->data) {
                current = current->left;
            }
            else {
                current = current->right;
            }
        }

        new_node->parent = parent;

        if (parent == nullptr) {
            root = new_node;
        }
        else if (new_node->data < parent->data) {
            parent->left = new_node;
        }
        else {
            parent->right = new_node;
        }

        if (new_node->parent == nullptr) {
            new_node->color = "BLACK";
            return;
        }

        if (new_node->parent->parent == nullptr) {
            return;
        }

        fixInsert(new_node);
    }

    // Inorder traversal
    void inorder() { inorderHelper(root); }

    // Search function
    Node* search(int data)
    {
        return searchHelper(root, data);
    }
};

int main()
{
    RedBlackTree rbt;

    // Inserting elements
    rbt.insert(10);
    rbt.insert(20);
    rbt.insert(30);
    rbt.insert(15);

    // Inorder traversal
    cout << "Inorder traversal:" << endl;
    rbt.inorder(); // Output: 10 15 20 30

    // Search for a node
    cout << "\nSearch for 15: "
         << (rbt.search(15) != rbt.search(0))
         << endl; // Output: 1 (true)
    cout << "Search for 25: "
         << (rbt.search(25) != rbt.search(0))
         << endl; // Output: 0 (false)

    return 0;
}
```

Advantages of Red-Black Trees:

Balanced: Red-Black Trees are self-balancing, meaning they automatically maintain a balance between the heights of the left and right subtrees. This ensures that search, insertion, and deletion operations take O(log n) time in the worst case.

Efficient search, insertion, and deletion: Due to their balanced structure, Red-Black Trees offer efficient operations. Search, insertion, and deletion all take O(log n) time in the worst case.

Simple to implement: The rules for maintaining the Red-Black Tree properties are relatively simple and straightforward to implement.

Widely used: Red-Black Trees are a popular choice for implementing various data structures, such as maps, sets, and priority queues.

Disadvantages of Red-Black Trees:

More complex than other balanced trees: Compared to simpler balanced trees like AVL trees, Red-Black Trees have more complex insertion and deletion rules.

Constant overhead: Maintaining the Red-Black Tree properties adds a small overhead to every insertion and deletion operation.

Not optimal for all use cases: While efficient for most operations, Red-Black Trees might not be the best choice for applications where frequent insertions and deletions are required, as the constant overhead can become significant.

Applications of Red-Black Trees:
Implementing maps and sets: Red-Black Trees are often used to implement maps and sets, where efficient search, insertion, and deletion are crucial.
Priority queues: Red-Black Trees can be used to implement priority queues, where elements are ordered based on their priority.
File systems: Red-Black Trees are used in some file systems to manage file and directory structures.
In-memory databases: Red-Black Trees are sometimes used in in-memory databases to store and retrieve data efficiently.
Graphics and game development: Red-Black Trees can be used in graphics and game development for tasks like collision detection and pathfinding.

Frequently Asked Questions (FAQs) on Red-Black Tree:
1. What is a Red-Black Tree?
A Red-Black Tree is a self-balancing binary search tree that maintains a balance between the heights of its left and right subtrees. This ensures that search, insertion, and deletion operations take O(log n) time in the worst case. Red-Black Trees are widely used in various applications where efficient data structures are required.

2. How does a Red-Black Tree maintain its balance?
Red-Black Trees maintain their balance by enforcing specific rules on the colors of nodes (RED or BLACK) and the relationships between them. These rules ensure that the tree remains balanced and that the height difference between the left and right subtrees is at most 1.

3. What are the advantages of using a Red-Black Tree?
Balanced: Red-Black Trees are self-balancing, ensuring efficient search, insertion, and deletion operations.
Efficient: They offer O(log n) time complexity for most operations.
Simple to implement: The rules for maintaining Red-Black Tree properties are relatively straightforward.
Widely used: They are a popular choice for implementing various data structures and algorithms.

4. What are the disadvantages of using a Red-Black Tree?
Compared to simpler balanced trees like AVL trees, Red-Black Trees have more complex insertion and deletion rules.
Maintaining the Red-Black Tree properties adds a small overhead to every insertion and deletion operation.
For applications with frequent insertions and deletions, other balanced tree structures might be more suitable.

5. What are some common applications of Red-Black Trees?
Implementing maps and sets
Priority queues
File systems
In-memory databases
Graphics and game development (collision detection, pathfinding)

___

### BTree

The limitations of traditional binary search trees can be frustrating. Meet the B-Tree, the multi-talented data structure that can handle massive amounts of data with ease. When it comes to storing and searching large amounts of data, traditional binary search trees can become impractical due to their poor performance and high memory usage. B-Trees, also known as B-Tree or Balanced Tree, are a type of self-balancing tree that was specifically designed to overcome these limitations.

Unlike traditional binary search trees, B-Trees are characterized by the large number of keys that they can store in a single node, which is why they are also known as “large key” trees. Each node in a B-Tree can contain multiple keys, which allows the tree to have a larger branching factor and thus a shallower height. This shallow height leads to less disk I/O, which results in faster search and insertion operations. B-Trees are particularly well suited for storage systems that have slow, bulky data access such as hard drives, flash memory, and CD-ROMs.

B-Trees maintains balance by ensuring that each node has a minimum number of keys, so the tree is always balanced. This balance guarantees that the time complexity for operations such as insertion, deletion, and searching is always O(log n), regardless of the initial shape of the tree.

Properties of B-Tree: 
. All leaves are at the same level.
. B-Tree is defined by the term minimum degree ‘t‘. The value of ‘t‘ depends upon disk block size.
. Every node except the root must contain at least t-1 keys. The root may contain a minimum of 1 key.
. All nodes (including root) may contain at most (2*t – 1) keys.
. Number of children of a node is equal to the number of keys in it plus 1.
. All keys of a node are sorted in increasing order. The child between two keys k1 and k2 contains all keys in the range from k1 and k2.
. B-Tree grows and shrinks from the root which is unlike Binary Search Tree. Binary Search Trees grow downward and also shrink from downward.
. Like other balanced Binary Search Trees, the time complexity to search, insert, and delete is O(log n).
. Insertion of a Node in B-Tree happens only at Leaf Node.

Interesting Facts about B-Trees: 
The minimum height of the B-Tree that can exist with n number of nodes and m is the maximum number of children of a node can have is:  h_{min} =\lceil\log_m (n + 1)\rceil - 1        
The maximum height of the B-Tree that can exist with n number of nodes and t is the minimum number of children that a non-root node can have is:  h_{max} =\lfloor\log_t\frac {n + 1}{2}\rfloor                      and  t = \lceil\frac {m}{2}\rceil    

Traversal in B-Tree: 

Traversal is also similar to Inorder traversal of Binary Tree. We start from the leftmost child, recursively print the leftmost child, then repeat the same process for the remaining children and keys. In the end, recursively print the rightmost child. 

Search Operation in B-Tree: 
Search is similar to the search in Binary Search Tree. Let the key to be searched is k. 

1. Start from the root and recursively traverse down. 
2. For every visited non-leaf node, 
	If the node has the key, we simply return the node. 
	Otherwise, we recur down to the appropriate child (The child which is just before the first greater key) of the node. 
3. If we reach a leaf node and don’t find k in the leaf node, then return NULL.

Searching a B-Tree is similar to searching a binary tree. The algorithm is similar and goes with recursion. At each level, the search is optimized as if the key value is not present in the range of the parent then the key is present in another branch. As these values limit the search they are also known as limiting values or separation values. If we reach a leaf node and don’t find the desired key then it will display NULL.

```javascript
// Define a Node class with properties n, key, child, and leaf
class Node {
	constructor() {
		this.n = 0;
		this.key = new Array(MAX_KEYS);
		this.child = new Array(MAX_CHILDREN);
		this.leaf = false;
	}
}

// Define a function BtreeSearch that takes in a Node object x and an integer k
function BtreeSearch(x, k) {
	let i = 0;
	while (i < x.n && k >= x.key[i]) {
		i++;
	}
	if (i < x.n && k == x.key[i]) {
		return x;
	}
	if (x.leaf) {
		return null;
	}
	return BtreeSearch(x.child[i], k);
}
```

* Outra abordagem: *

```javascript
// Javascript program to illustrate the sum of two numbers

// A BTree
class Btree
{

	// Constructor (Initializes tree as empty)
	constructor(t)
	{
		this.root = null;
		this.t = t;
	}
	
	// function to traverse the tree
	traverse()
	{
		if (this.root != null)
			this.root.traverse();
		document.write("<br>");
	}
	
	// function to search a key in this tree
	search(k)
	{
		if (this.root == null)
			return null;
		else
			return this.root.search(k);
	}
	
}

// A BTree node
class BTreeNode
{
	// Constructor
	constructor(t,leaf)
	{
		this.t = t;
		this.leaf = leaf;
		this.keys = new Array(2 * t - 1);
		this.C = new Array(2 * t);
		this.n = 0;
	}
	// A function to traverse all nodes in a subtree rooted with this node
	traverse()
	{
		// There are n keys and n+1 children, traverse through n keys
		// and first n children
		let i = 0;
		for (i = 0; i < this.n; i++) {

			// If this is not leaf, then before printing key[i],
			// traverse the subtree rooted with child C[i].
			if (this.leaf == false) {
				C[i].traverse();
			}
			document.write(keys[i] + " ");
		}

		// Print the subtree rooted with last child
		if (leaf == false)
			C[i].traverse();
	}
	
	// A function to search a key in the subtree rooted with this node.
	search(k) // returns NULL if k is not present.
	{
	
		// Find the first key greater than or equal to k
		let i = 0;
		while (i < n && k > keys[i])
			i++;

		// If the found key is equal to k, return this node
		if (keys[i] == k)
			return this;

		// If the key is not found here and this is a leaf node
		if (leaf == true)
			return null;

		// Go to the appropriate child
		return C[i].search(k);
	}
}
```


Note: The above code doesn’t contain the driver program. We will be covering the complete program in our next post on B-Tree Insertion.

There are two conventions to define a B-Tree, one is to define by minimum degree, second is to define by order. We have followed the minimum degree convention and will be following the same in coming posts on B-Tree. The variable names used in the above program are also kept the same

Applications of B-Trees:
It is used in large databases to access data stored on the disk
Searching for data in a data set can be achieved in significantly less time using the B-Tree
With the indexing feature, multilevel indexing can be achieved.
Most of the servers also use the B-tree approach.
B-Trees are used in CAD systems to organize and search geometric data.
B-Trees are also used in other areas such as natural language processing, computer networks, and cryptography.

Advantages of B-Trees:
 B-Trees have a guaranteed time complexity of O(log n) for basic operations like insertion, deletion, and searching, which makes them suitable for large data sets and real-time applications.
 B-Trees are self-balancing.
High-concurrency and high-throughput.
Efficient storage utilization.

Disadvantages of B-Trees:
B-Trees are based on disk-based data structures and can have a high disk usage.
Not the best for all cases.
Slow in comparison to other data structures.


### B+ Tree

Introduction of B+ Tree
Last Updated : 08 Mar, 2024
B + Tree is a variation of the B-tree data structure. In a B + tree, data pointers are stored only at the leaf nodes of the tree. In a B+ tree structure of a leaf node differs from the structure of internal nodes. The leaf nodes have an entry for every value of the search field, along with a data pointer to the record (or to the block that contains this record). The leaf nodes of the B+ tree are linked together to provide ordered access to the search field to the records. Internal nodes of a B+ tree are used to guide the search. Some search field values from the leaf nodes are repeated in the internal nodes of the B+ tree.

Features of B+ Trees
Balanced: B+ Trees are self-balancing, which means that as data is added or removed from the tree, it automatically adjusts itself to maintain a balanced structure. This ensures that the search time remains relatively constant, regardless of the size of the tree.
Multi-level: B+ Trees are multi-level data structures, with a root node at the top and one or more levels of internal nodes below it. The leaf nodes at the bottom level contain the actual data.
Ordered: B+ Trees maintain the order of the keys in the tree, which makes it easy to perform range queries and other operations that require sorted data.
Fan-out: B+ Trees have a high fan-out, which means that each node can have many child nodes. This reduces the height of the tree and increases the efficiency of searching and indexing operations.
Cache-friendly: B+ Trees are designed to be cache-friendly, which means that they can take advantage of the caching mechanisms in modern computer architectures to improve performance.
Disk-oriented: B+ Trees are often used for disk-based storage systems because they are efficient at storing and retrieving data from disk.
Why Use B+ Tree?
B+ Trees are the best choice for storage systems with sluggish data access because they minimize I/O operations while facilitating efficient disc access.
B+ Trees are a good choice for database systems and applications needing quick data retrieval because of their balanced structure, which guarantees predictable performance for a variety of activities and facilitates effective range-based queries.

Difference Between B+ Tree and B Tree
Some differences between B+ Tree and B Tree are stated below.

Parameters                      B+ Tree                                                                          B Tree

Structure                       Separate leaf nodes for data storage and internal nodes for indexing             Nodes store both keys and data values

Leaf Nodes                      Leaf nodes form a linked list for efficient range-based queries                  Leaf nodes do not form a linked list

Order                           Higher order (more keys)                                                         Lower order (fewer keys)

Key Duplication                 Typically allows key duplication in leaf nodes                                   Usually does not allow key duplication

Disk Access                     Better disk access due to sequential reads in a linked list structure            More disk I/O due to non-sequential reads in internal nodes

Applications                    Database systems, file systems, where range queries are common                   In-memory data structures, databases, general-purpose use

Performance                     Better performance for range queries and bulk data retrieval                     Balanced performance for search, insert, and delete operations

Memory Usage                    Requires more memory for internal nodes                                          Requires less memory as keys and values are stored in the same node

Implementation of B+ Tree
In order, to implement dynamic multilevel indexing, B-tree and B+ tree are generally employed. The drawback of the B-tree used for indexing, however, is that it stores the data pointer (a pointer to the disk file block containing the key value), corresponding to a particular key value, along with that key value in the node of a B-tree. This technique greatly reduces the number of entries that can be packed into a node of a B-tree, thereby contributing to the increase in the number of levels in the B-tree, hence increasing the search time of a record. B+ tree eliminates the above drawback by storing data pointers only at the leaf nodes of the tree. Thus, the structure of the leaf nodes of a B+ tree is quite different from the structure of the internal nodes of the B tree. It may be noted here that, since data pointers are present only at the leaf nodes, the leaf nodes must necessarily store all the key values along with their corresponding data pointers to the disk file block, in order to access them. 

Moreover, the leaf nodes are linked to providing ordered access to the records. The leaf nodes, therefore form the first level of the index, with the internal nodes forming the other levels of a multilevel index. Some of the key values of the leaf nodes also appear in the internal nodes, to simply act as a medium to control the searching of a record. From the above discussion, it is apparent that a B+ tree, unlike a B-tree, has two orders, ‘a’ and ‘b’, one for the internal nodes and the other for the external (or leaf) nodes. 

Structure of B+ Trees

B+ Trees contain two types of nodes:

Internal Nodes: Internal Nodes are the nodes that are present in at least n/2 record pointers, but not in the root node,
Leaf Nodes: Leaf Nodes are the nodes that have n pointers.
The Structure of the Internal Nodes of a B+ Tree of Order ‘a’ is as Follows
Each internal node is of the form: <P1, K1, P2, K2, ….., Pc-1, Kc-1, Pc> where c <= a and each Pi is a tree pointer (i.e points to another node of the tree) and, each Ki is a key-value (see diagram-I for reference).
Every internal node has : K1 < K2 < …. < Kc-1
For each search field value ‘X’ in the sub-tree pointed at by Pi, the following condition holds: Ki-1 < X <= Ki, for 1 < I < c and, Ki-1 < X, for i = c (See diagram I for reference)
Each internal node has at most ‘aa tree pointers.
The root node has, at least two tree pointers, while the other internal nodes have at least \ceil(a/2) tree pointers each.
If an internal node has ‘c’ pointers, c <= a, then it has ‘c – 1’ key values.

The Structure of the Leaf Nodes of a B+ Tree of Order ‘b’ is as Follows
Each leaf node is of the form: <<K1, D1>, <K2, D2>, ….., <Kc-1, Dc-1>, Pnext> where c <= b and each Di is a data pointer (i.e points to actual record in the disk whose key value is Ki or to a disk file block containing that record) and, each Ki is a key value and, Pnext points to next leaf node in the B+ tree (see diagram II for reference).
Every leaf node has : K1 < K2 < …. < Kc-1, c <= b
Each leaf node has at least \ceil(b/2) values.
All leaf nodes are at the same level.


Searching a Record in B+ Trees

Let us suppose we have to find 58 in the B+ Tree. We will start by fetching from the root node then we will move to the leaf node, which might contain a record of 58. In the image given above, we will get 58 between 50 and 70. Therefore, we will we are getting a leaf node in the third leaf node and get 58 there. If we are unable to find that node, we will return that ‘record not founded’ message.

Insertion in B+ Trees

Insertion in B+ Trees is done via the following steps.

Every element in the tree has to be inserted into a leaf node. Therefore, it is necessary to go to a proper leaf node.
Insert the key into the leaf node in increasing order if there is no overflow.

Deletion in B+Trees
Deletion in B+ Trees is just not deletion but it is a combined process of Searching, Deletion, and Balancing. In the last step of the Deletion Process, it is mandatory to balance the B+ Trees, otherwise, it fails in the property of B+ Trees.

Advantages of B+Trees
* A B+ tree with ‘l’ levels can store more entries in its internal nodes compared to a B-tree having the same ‘l’ levels. This accentuates the significant improvement made to the search time for any given key. Having lesser levels and the presence of Pnext pointers imply that the B+ trees is very quick and efficient in accessing records from disks. 
* Data stored in a B+ tree can be accessed both sequentially and directly.
* It takes an equal number of disk accesses to fetch records.
* B+trees have redundant search keys, and storing search keys repeatedly is not possible. 

Disadvantages of B+ Trees
* The major drawback of B-tree is the difficulty of traversing the keys sequentially. The B+ tree retains the rapid random access property of the B-tree while also allowing rapid sequential access.

Application of B+ Trees
* Multilevel Indexing
* Faster operations on the tree (insertion, deletion, search)
* Database indexing

FAQs on B+ Trees
Q.1: What is a B+ Tree?
Answer:

B+ Tree is balanced binary search tree that can simply be a B Tree, where data is stored in keys, not key-value pairs.

Q.2: What is the advantage of the B+ Tree?
Answer:

The height of the B+ Trees is mostly balanced and is comparatively lesser than B-Trees.

Q.3: Where are B+ Trees used?
Answer:

B+ Trees are often used for disk-based storage systems.

___

### Segment Tree

Segment Tree is a versatile data structure used in computer science and data structures that allows efficient querying and updating of intervals or segments of an array. It is particularly useful for problems involving range queries, such as finding the sum, minimum, maximum, or any other operation over a specific range of elements in an array. The tree is built recursively by dividing the array into segments until each segment represents a single element. This structure enables fast query and update operations with a time complexity of O(log n), making it a powerful tool in algorithm design and optimization.

Types of Operations:
The operations that the segment tree can perform must be binary and associative. Some of the examples of operations are:

Finding Range Sum Queries
Searching index with given prefix sum
Finding Range Maximum/Minimum
Counting frequency of Range Maximum/Minimum
Finding Range GCD/LCM
Finding Range AND/OR/XOR
Finding number of zeros in the given range or finding index of Kth zero

Applications of Segment Tree:
Interval scheduling: Segment trees can be used to efficiently schedule non-overlapping intervals, such as scheduling appointments or allocating resources.
Range-based statistics: Segment trees can be used to compute range-based statistics such as variance, standard deviation, and percentiles.
Image processing: Segment trees are used in image processing algorithms to divide an image into segments based on color, texture, or other attributes.

___

### Hashing

Hashing is a fundamental data structure that efficiently stores and retrieves data in a way that allows for quick access. It involves mapping data to a specific index in a hash table using a hash function that enables fast retrieval of information based on its key. This method is commonly used in databases, caching systems, and various programming applications to optimize search and retrieval operations.

How it works:


1. Hash Function: You provide your data items into the hash function.
2. Hash Code: The hash function crunches the data and give a unique hash code.
3. Hash Table: The hash code then points you to a specific location within the hash table.

How does Hashing work?
Suppose we have a set of strings {“ab”, “cd”, “efg”} and we would like to store it in a table.

Our main objective here is to search or update the values stored in the table quickly in O(1) time and we are not concerned about the ordering of strings in the table. So the given set of strings can act as a key and the string itself will act as the value of the string but how to store the value corresponding to the key?

Step 1: We know that hash functions (which is some mathematical formula) are used to calculate the hash value which acts as the index of the data structure where the value will be stored.

Step 2: So, let’s assign
“a” = 1,
“b”=2, .. etc, to all alphabetical characters.

Step 3: Therefore, the numerical value by summation of all characters of the string:
“ab” = 1 + 2 = 3,
“cd” = 3 + 4 = 7 ,
“efg” = 5 + 6 + 7 = 18

Step 4: Now, assume that we have a table of size 7 to store these strings. The hash function that is used here is the sum of the characters in key mod Table size . We can compute the location of the string in the array by taking the sum(string) mod 7 .

Step 5: So we will then store
“ab” in 3 mod 7 = 3,
“cd” in 7 mod 7 = 0, and
“efg” in 18 mod 7 = 4.

Hash Table in Data Structure
A hash table is also known as a hash map. It is a data structure that stores key-value pairs. It uses a hash function to map keys to a fixed-size array, called a hash table. This allows in faster search, insertion, and deletion operations.

Hash Function
The hash function is a function that takes a key and returns an index into the hash table. The goal of a hash function is to distribute keys evenly across the hash table, minimizing collisions (when two keys map to the same index).

Common hash functions include:

Division Method: Key % Hash Table Size
Multiplication Method: (Key * Constant) % Hash Table Size
Universal Hashing: A family of hash functions designed to minimize collisions
What is a Hash Collision?
A hash collision occurs when two different keys map to the same index in a hash table. This can happen even with a good hash function, especially if the hash table is full or the keys are similar.

Causes of Hash Collisions:

Poor Hash Function: A hash function that does not distribute keys evenly across the hash table can lead to more collisions.
High Load Factor: A high load factor (ratio of keys to hash table size) increases the probability of collisions.
Similar Keys: Keys that are similar in value or structure are more likely to collide.

Collision Resolution Techniques
There are two types of collision resolution techniques:

Open Addressing:
Linear Probing: Search for an empty slot sequentially
Quadratic Probing: Search for an empty slot using a quadratic function

Closed Addressing:
Chaining: Store colliding keys in a linked list or binary search tree at each index
Cuckoo Hashing: Use multiple hash functions to distribute keys


Applications of Hashing
Hash tables are used in a wide variety of applications, including:

Databases: Storing and retrieving data based on unique keys
Caching: Storing frequently accessed data for faster retrieval
Symbol Tables: Mapping identifiers to their values in programming languages
Network Routing: Determining the best path for data packets

Components of Hashing
There are majorly three components of hashing:

Key: A Key can be anything string or integer which is fed as input in the hash function the technique that determines an index or location for storage of an item in a data structure.
Hash Function: The hash function receives the input key and returns the index of an element in an array called a hash table. The index is known as the hash index .
Hash Table: Hash table is a data structure that maps keys to values using a special function called a hash function. Hash stores the data in an associative manner in an array where each data value has its own unique index.

Types of Hash functions:
There are many hash functions that use numeric or alphanumeric keys. This article focuses on discussing different hash functions :

Division Method.
Mid Square Method
Folding Method.
Multiplication Method

Properties of a Good hash function
A hash function that maps every item into its own unique slot is known as a perfect hash function. We can construct a perfect hash function if we know the items and the collection will never change but the problem is that there is no systematic way to construct a perfect hash function given an arbitrary collection of items. Fortunately, we will still gain performance efficiency even if the hash function isn’t perfect. We can achieve a perfect hash function by increasing the size of the hash table so that every possible value can be accommodated. As a result, each item will have a unique slot. Although this approach is feasible for a small number of items, it is not practical when the number of possibilities is large.

So, We can construct our hash function to do the same but the things that we must be careful about while constructing our own hash function.

A good hash function should have the following properties:

. Efficiently computable.
. Should uniformly distribute the keys (Each table position is equally likely for each.
. Should minimize collisions.
. Should have a low load factor(number of items in the table divided by the size of the table).

Complexity of calculating hash value using the hash function

Time complexity: O(n)
Space complexity: O(1)

Hash Functions and Types of Hash functions
Last Updated : 20 May, 2024
Hash functions are a fundamental concept in computer science and play a crucial role in various applications such as data storage, retrieval, and cryptography. In data structures and algorithms (DSA), hash functions are primarily used in hash tables, which are essential for efficient data management. This article delves into the intricacies of hash functions, their properties, and the different types of hash functions used in DSA.

What is a Hash Function?
A hash function is a function that takes an input (or ‘message’) and returns a fixed-size string of bytes. The output, typically a number, is called the hash code or hash value. The main purpose of a hash function is to efficiently map data of arbitrary size to fixed-size values, which are often used as indexes in hash tables.

Key Properties of Hash Functions

Deterministic: A hash function must consistently produce the same output for the same input.
Fixed Output Size: The output of a hash function should have a fixed size, regardless of the size of the input.
Efficiency: The hash function should be able to process input quickly.
Uniformity: The hash function should distribute the hash values uniformly across the output space to avoid clustering.
Pre-image Resistance: It should be computationally infeasible to reverse the hash function, i.e., to find the original input given a hash value.
Collision Resistance: It should be difficult to find two different inputs that produce the same hash value.
Avalanche Effect: A small change in the input should produce a significantly different hash value.

Applications of Hash Functions

Hash Tables: The most common use of hash functions in DSA is in hash tables, which provide an efficient way to store and retrieve data.
Data Integrity: Hash functions are used to ensure the integrity of data by generating checksums.
Cryptography: In cryptographic applications, hash functions are used to create secure hash algorithms like SHA-256.
Data Structures: Hash functions are utilized in various data structures such as Bloom filters and hash sets.


#### tipos de funcoes de hashing

Types of Hash Functions
There are many hash functions that use numeric or alphanumeric keys. This article focuses on discussing different hash functions:

Division Method.
Multiplication Method
Mid-Square Method
Folding Method
Cryptographic Hash Functions
Universal Hashing
Perfect Hashing

1. Division Method
The division method involves dividing the key by a prime number and using the remainder as the hash value.

h(k)=k mod m

Where k is the key and 𝑚m is a prime number.

Advantages:

Simple to implement.
Works well when 𝑚m is a prime number.
Disadvantages:

Poor distribution if 𝑚m is not chosen wisely.

2. Multiplication Method
In the multiplication method, a constant 𝐴A (0 < A < 1) is used to multiply the key. The fractional part of the product is then multiplied by 𝑚m to get the hash value.

h(k)=⌊m(kAmod1)⌋

Where ⌊ ⌋ denotes the floor function.

Advantages:

Less sensitive to the choice of 𝑚m.
Disadvantages:

More complex than the division method.
3. Mid-Square Method
In the mid-square method, the key is squared, and the middle digits of the result are taken as the hash value.

Steps:

Square the key.
Extract the middle digits of the squared value.
Advantages:

Produces a good distribution of hash values.
Disadvantages:

May require more computational effort.

4. Folding Method
The folding method involves dividing the key into equal parts, summing the parts, and then taking the modulo with respect to 𝑚m.

Steps:

Divide the key into parts.
Sum the parts.
Take the modulo 𝑚m of the sum.
Advantages:

Simple and easy to implement.
Disadvantages:

Depends on the choice of partitioning scheme.
5. Cryptographic Hash Functions
Cryptographic hash functions are designed to be secure and are used in cryptography. Examples include MD5, SHA-1, and SHA-256.

Characteristics:

Pre-image resistance.
Second pre-image resistance.
Collision resistance.
Advantages:

High security.
Disadvantages:

Computationally intensive.
6. Universal Hashing
Universal hashing uses a family of hash functions to minimize the chance of collision for any given set of inputs.

h(k)=((a⋅k+b)modp)modm

Where a and b are randomly chosen constants, p is a prime number greater than m, and k is the key.

Advantages:

Reduces the probability of collisions.
Disadvantages:

Requires more computation and storage.
7. Perfect Hashing
Perfect hashing aims to create a collision-free hash function for a static set of keys. It guarantees that no two keys will hash to the same value.

Types:

Minimal Perfect Hashing: Ensures that the range of the hash function is equal to the number of keys.
Non-minimal Perfect Hashing: The range may be larger than the number of keys.
Advantages:

No collisions.
Disadvantages:

Complex to construct.
Conclusion
In conclusion, hash functions are very important tools that help store and find data quickly. Knowing the different types of hash functions and how to use them correctly is key to making software work better and more securely. By choosing the right hash function for the job, developers can greatly improve the efficiency and reliability of their systems.



#### tratando colisoes

Separate Chaining Collision Handling Technique in Hashing

Separate Chaining is a collision handling technique. Separate chaining is one of the most popular and commonly used techniques in order to handle collisions. In this article, we will discuss about what is Separate Chain collision handling technique, its advantages, disadvantages, etc.

What is Collision? 
Since a hash function gets us a small number for a key which is a big integer or string, there is a possibility that two keys result in the same value. The situation where a newly inserted key maps to an already occupied slot in the hash table is called collision and must be handled using some collision handling technique. 

What are the chances of collisions with the large table? 
Collisions are very likely even if we have a big table to store keys. An important observation is Birthday Paradox. With only 23 persons, the probability that two people have the same birthday is 50%.

How to handle Collisions? 
There are mainly two methods to handle collision: 

Separate Chaining 
Open Addressing 
In this article, only separate chaining is discussed. We will be discussing Open addressing in the next post

Separate Chaining:
The idea behind separate chaining is to implement the array as a linked list called a chain.

The linked list data structure is used to implement this technique. So what happens is, when multiple elements are hashed into the same slot index, then these elements are inserted into a singly-linked list which is known as a chain. 

Here, all those elements that hash into the same slot index are inserted into a linked list. Now, we can use a key K to search in the linked list by just linearly traversing. If the intrinsic key for any entry is equal to K then it means that we have found our entry. If we have reached the end of the linked list and yet we haven’t found our entry then it means that the entry does not exist. Hence, the conclusion is that in separate chaining, if two different elements have the same hash value then we store both the elements in the same linked list one after the other.

Example: Let us consider a simple hash function as “key mod 5” and a sequence of keys as 12, 22, 15, 25

Advantages:
Simple to implement. 
Hash table never fills up, we can always add more elements to the chain. 
Less sensitive to the hash function or load factors. 
It is mostly used when it is unknown how many and how frequently keys may be inserted or deleted. 

Disadvantages: 
The cache performance of chaining is not good as keys are stored using a linked list. Open addressing provides better cache performance as everything is stored in the same table. 
Wastage of Space (Some Parts of the hash table are never used) 
If the chain becomes long, then search time can become O(n) in the worst case
Uses extra space for links

Performance of Chaining: 
Performance of hashing can be evaluated under the assumption that each key is equally likely to be hashed to any slot of the table (simple uniform hashing).  

m = Number of slots in hash table
n = Number of keys to be inserted in hash table

Load factor α = n/m
Expected time to search = O(1 + α)
Expected time to delete = O(1 + α)

Time to insert = O(1)
Time complexity of search insert and delete is O(1) if  α is O(1)

Data Structures For Storing Chains: 
1. Linked lists

Search: O(l) where l = length of linked list
Delete: O(l)
Insert: O(l)
Not cache friendly
2. Dynamic Sized Arrays ( Vectors in C++, ArrayList in Java, list in Python)

Search: O(l) where l = length of array
Delete: O(l)
Insert: O(l)
Cache friendly
3. Self Balancing BST ( AVL Trees, Red-Black Trees)

Search: O(log(l)) where l = length of linked list
Delete: O(log(l))
Insert: O(log(i))
Not cache friendly
Java 8 onwards use this for HashMap

Open Addressing is a method for handling collisions. In Open Addressing, all elements are stored in the hash table itself. So at any point, the size of the table must be greater than or equal to the total number of keys (Note that we can increase table size by copying old data if needed). This approach is also known as closed hashing. This entire procedure is based upon probing. We will understand the types of probing ahead:

Insert(k): Keep probing until an empty slot is found. Once an empty slot is found, insert k. 
Search(k): Keep probing until the slot’s key doesn’t become equal to k or an empty slot is reached. 
Delete(k): Delete operation is interesting. If we simply delete a key, then the search may fail. So slots of deleted keys are marked specially as “deleted”. 
The insert can insert an item in a deleted slot, but the search doesn’t stop at a deleted slot. 

Different ways of Open Addressing:
1. Linear Probing: 
In linear probing, the hash table is searched sequentially that starts from the original location of the hash. If in case the location that we get is already occupied, then we check for the next location. 

The function used for rehashing is as follows: rehash(key) = (n+1)%table-size. 

Let hash(x) be the slot index computed using a hash function and S be the table size 

If slot hash(x) % S is full, then we try (hash(x) + 1) % S
If (hash(x) + 1) % S is also full, then we try (hash(x) + 2) % S
If (hash(x) + 2) % S is also full, then we try (hash(x) + 3) % S 

2. Quadratic Probing 
If you observe carefully, then you will understand that the interval between probes will increase proportionally to the hash value. Quadratic probing is a method with the help of which we can solve the problem of clustering that was discussed above.  This method is also known as the mid-square method. In this method, we look for the i2‘th slot in the ith iteration. We always start from the original hash location. If only the location is occupied then we check the other slots.

let hash(x) be the slot index computed using hash function.  

If slot hash(x) % S is full, then we try (hash(x) + 1*1) % S
If (hash(x) + 1*1) % S is also full, then we try (hash(x) + 2*2) % S
If (hash(x) + 2*2) % S is also full, then we try (hash(x) + 3*3) % S

3. Double Hashing 
The intervals that lie between probes are computed by another hash function. Double hashing is a technique that reduces clustering in an optimized way. In this technique, the increments for the probing sequence are computed by using another hash function. We use another hash function hash2(x) and look for the i*hash2(x) slot in the ith rotation. 

let hash(x) be the slot index computed using hash function.  

If slot hash(x) % S is full, then we try (hash(x) + 1*hash2(x)) % S
If (hash(x) + 1*hash2(x)) % S is also full, then we try (hash(x) + 2*hash2(x)) % S
If (hash(x) + 2*hash2(x)) % S is also full, then we try (hash(x) + 3*hash2(x)) % S


Comparison of the above three: 

Open addressing is a collision handling technique used in hashing where, when a collision occurs (i.e., when two or more keys map to the same slot), the algorithm looks for another empty slot in the hash table to store the collided key.

In linear probing, the algorithm simply looks for the next available slot in the hash table and places the collided key there. If that slot is also occupied, the algorithm continues searching for the next available slot until an empty slot is found. This process is repeated until all collided keys have been stored. Linear probing has the best cache performance but suffers from clustering. One more advantage of Linear probing is easy to compute. 

In quadratic probing, the algorithm searches for slots in a more spaced-out manner. When a collision occurs, the algorithm looks for the next slot using an equation that involves the original hash value and a quadratic function. If that slot is also occupied, the algorithm increments the value of the quadratic function and tries again. This process is repeated until an empty slot is found. Quadratic probing lies between the two in terms of cache performance and clustering. 

In double hashing, the algorithm uses a second hash function to determine the next slot to check when a collision occurs. The algorithm calculates a hash value using the original hash function, then uses the second hash function to calculate an offset. The algorithm then checks the slot that is the sum of the original hash value and the offset. If that slot is occupied, the algorithm increments the offset and tries again. This process is repeated until an empty slot is found.  Double hashing has poor cache performance but no clustering. Double hashing requires more computation time as two hash functions need to be computed. 

The choice of collision handling technique can have a significant impact on the performance of a hash table. Linear probing is simple and fast, but it can lead to clustering (i.e., a situation where keys are stored in long contiguous runs) and can degrade performance. Quadratic probing is more spaced out, but it can also lead to clustering and can result in a situation where some slots are never checked. Double hashing is more complex, but it can lead to more even distribution of keys and can provide better performance in some cases.

S.No.	Separate Chaining									                     Open Addressing
1.	Chaining is Simpler to implement.							                     Open Addressing requires more computation.
2.	In chaining, Hash table never fills up, we can always add more elements to chain.			     In open addressing, table may become full.
3.	Chaining is Less sensitive to the hash function or load factors.					     Open addressing requires extra care to avoid clustering and load factor.
4.	Chaining is mostly used when it is unknown how many and how frequently keys may be inserted or deleted.      Open addressing is used when the frequency and number of keys is known.
5.	Cache performance of chaining is not good as keys are stored using linked list.	                             Open addressing provides better cache performance as everything is stored in the same table.
6.	Wastage of Space (Some Parts of hash table in chaining are never used).	                                     In Open addressing, a slot can be used even if an input doesn’t map to it.
7.	Chaining uses extra space for links.	                                                                     No links in Open addressing

Note: Cache performance of chaining is not good because when we traverse a Linked List, we are basically jumping from one node to another, all across the computer’s memory. For this reason, the CPU cannot cache the nodes which aren’t visited yet, this doesn’t help us. But with Open Addressing, data isn’t spread, so if the CPU detects that a segment of memory is constantly being accessed, it gets cached for quick access.


Performance of Open Addressing: 
Like Chaining, the performance of hashing can be evaluated under the assumption that each key is equally likely to be hashed to any slot of the table (simple uniform hashing) 

m = Number of slots in the hash table

n = Number of keys to be inserted in the hash table

 Load factor α = n/m  ( < 1 )

Expected time to search/insert/delete < 1/(1 – α) 

So Search, Insert and Delete take (1/(1 – α)) time



#### What is meant by Load Factor in Hashing?
The load factor of the hash table can be defined as the number of items the hash table contains divided by the size of the hash table. Load factor is the decisive parameter that is used when we want to rehash the previous hash function or want to add more elements to the existing hash table.

It helps us in determining the efficiency of the hash function i.e. it tells whether the hash function which we are using is distributing the keys uniformly or not in the hash table.

Load Factor = Total elements in hash table/ Size of hash table 

What is Rehashing?
As the name suggests, rehashing means hashing again. Basically, when the load factor increases to more than its predefined value (the default value of the load factor is 0.75), the complexity increases. So to overcome this, the size of the array is increased (doubled) and all the values are hashed again and stored in the new double-sized array to maintain a low load factor and low complexity.

Applications of Hash Data structure
Hash is used in databases for indexing.
Hash is used in disk-based data structures.
In some programming languages like Python, JavaScript hash is used to implement objects.

Real-Time Applications of Hash Data structure
Hash is used for cache mapping for fast access to the data.
Hash can be used for password verification.
Hash is used in cryptography as a message digest.
Rabin-Karp algorithm for pattern matching in a string.
Calculating the number of different substrings of a string.

Advantages of Hash Data structure
Hash provides better synchronization than other data structures.
Hash tables are more efficient than search trees or other data structures
Hash provides constant time for searching, insertion, and deletion operations on average.

Disadvantages of Hash Data structure
Hash is inefficient when there are many collisions.
Hash collisions are practically not avoided for a large set of possible keys.
Hash does not allow null values.

___

### Heap

What is Heap Data Structure?
A heap is a binary tree-based data structure that satisfies the heap property: the value of each node is greater than or equal to the value of its children. This property makes sure that the root node contains the maximum or minimum value (depending on the type of heap), and the values decrease or increase as you move down the tree.

Types of Heaps
There are two main types of heaps:

Max Heap: The root node contains the maximum value, and the values decrease as you move down the tree.

In this heap, the value of the root node must be the greatest among all its child nodes and the same thing must be done for its left and right sub-tree also.

The total number of comparisons required in the max heap is according to the height of the tree. The height of the complete binary tree is always logn; therefore, the time complexity would also be O(logn).


Min Heap: The root node contains the minimum value, and the values increase as you move down the tree.


In this heap, the value of the root node must be the smallest among all its child nodes and the same thing must be done for its left and right sub-tree also.

The total number of comparisons required in the min heap is according to the height of the tree. The height of the complete binary tree is always logn; therefore, the time complexity would also be O(logn).


Properties of Heap:
Heap has the following Properties:
Complete Binary Tree: A heap tree is a complete binary tree, meaning all levels of the tree are fully filled except possibly the last level, which is filled from left to right. This property ensures that the tree is efficiently represented using an array.
Heap Property: This property ensures that the minimum (or maximum) element is always at the root of the tree according to the heap type.
Parent-Child Relationship: The relationship between a parent node at index ‘i’ and its children is given by the formulas: left child at index 2i+1 and right child at index 2i+2 for 0-based indexing of node numbers.
Efficient Insertion and Removal: Insertion and removal operations in heap trees are efficient. New elements are inserted at the next available position in the bottom-rightmost level, and the heap property is restored by comparing the element with its parent and swapping if necessary. Removal of the root element involves replacing it with the last element and heapifying down.
Efficient Access to Extremal Elements: The minimum or maximum element is always at the root of the heap, allowing constant-time access.


Operations Supported by Heap:
Operations supported by min – heap and max – heap are same. The difference is just that min-heap contains minimum element at root of the tree and max – heap contains maximum element at the root of the tree.

Heapify:
It is the process to rearrange the elements to maintain the property of heap data structure. It is done when a certain node creates an imbalance in the heap due to some operations on that node. It takes O(log N) to balance the tree. 

For max-heap, it balances in such a way that the maximum element is the root of that binary tree and 
For min-heap, it balances in such a way that the minimum element is the root of that binary tree.

Insertion:
If we insert a new element into the heap since we are adding a new element into the heap so it will distort the properties of the heap so we need to perform the heapify operation so that it maintains the property of the heap.
This operation also takes O(logN) time.

Examples:

Assume initially heap(taking max-heap) is as follows

           8
        /   \
     4     5
   / \
1   2

Now if we insert 10 into the heap
             8
        /      \
      4       5
   /  \      /
1    2  10 


After heapify operation final heap will be look like this
           10
         /    \
      4      8
   /  \     /
1    2  5

Deletion:
If we delete the element from the heap it always deletes the root element of the tree and replaces it with the last element of the tree.
Since we delete the root element from the heap it will distort the properties of the heap so we need to perform heapify operations so that it maintains the property of the heap. 
It takes O(logN) time.

Example:

Assume initially heap(taking max-heap) is as follows
           15
         /   \
      5     7
   /  \
2     3

Now if we delete 15 into the heap it will be replaced by leaf node of the tree for temporary.
           3
        /   \
     5     7
   /    
2

After heapify operation final heap will be look like this
           7
        /   \
     5     3
   /   
2

getMax (For max-heap) or getMin (For min-heap):
It finds the maximum element or minimum element for max-heap and min-heap respectively and as we know minimum and maximum elements will always be the root node itself for min-heap and max-heap respectively. It takes O(1) time.

removeMin or removeMax:
This operation returns and deletes the maximum element and minimum element from the max-heap and min-heap respectively. In short, it deletes the root element of the heap binary tree.

Implementation of Heap Data Structure:-
The following code shows the implementation of a max-heap.

Let’s understand the maxHeapify function in detail:-

maxHeapify is the function responsible for restoring the property of the Max Heap. It arranges the node i, and its subtrees accordingly so that the heap property is maintained.

1. Suppose we are given an array, arr[] representing the complete binary tree. The left and the right child of ith node are in indices 2*i+1 and 2*i+2.
2. We set the index of the current element, i, as the ‘MAXIMUM’.
3. If arr[2 * i + 1] > arr[i], i.e., the left child is larger than the current value, it is set as ‘MAXIMUM’.
4. Similarly if arr[2 * i + 2] > arr[i], i.e., the right child is larger than the current value, it is set as ‘MAXIMUM’.
5. Swap the ‘MAXIMUM’ with the current element.
6. Repeat steps 2 to 5 till the property of the heap is restored.

```javascript
// JavaScript code to depict 
// the implementation of a max heap. 

class MaxHeap { 
	constructor(maxSize) { 
		// the array in the heap. 
		this.arr = new Array(maxSize).fill(null); 

		// Maximum possible size of 
		// the Max Heap. 
		this.maxSize = maxSize; 

		// Number of elements in the 
		// Max heap currently. 
		this.heapSize = 0; 
	} 

	// Heapifies a sub-tree taking the 
	// given index as the root. 
	MaxHeapify(i) { 
		const l = this.lChild(i); 
		const r = this.rChild(i); 
		let largest = i; 
		if (l < this.heapSize && this.arr[l] > this.arr[i]) { 
			largest = l; 
		} 
		if (r < this.heapSize && this.arr[r] > this.arr[largest]) { 
			largest = r; 
		} 
		if (largest !== i) { 
			const temp = this.arr[i]; 
			this.arr[i] = this.arr[largest]; 
			this.arr[largest] = temp; 
			this.MaxHeapify(largest); 
		} 
	} 

	// Returns the index of the parent 
	// of the element at ith index. 
	parent(i) { 
		return Math.floor((i - 1) / 2); 
	} 

	// Returns the index of the left child. 
	lChild(i) { 
		return 2 * i + 1; 
	} 

	// Returns the index of the 
	// right child. 
	rChild(i) { 
		return 2 * i + 2; 
	} 

	// Removes the root which in this 
	// case contains the maximum element. 
	removeMax() { 
		// Checking whether the heap array 
		// is empty or not. 
		if (this.heapSize <= 0) { 
			return null; 
		} 
		if (this.heapSize === 1) { 
			this.heapSize -= 1; 
			return this.arr[0]; 
		} 

		// Storing the maximum element 
		// to remove it. 
		const root = this.arr[0]; 
		this.arr[0] = this.arr[this.heapSize - 1]; 
		this.heapSize -= 1; 

		// To restore the property 
		// of the Max heap. 
		this.MaxHeapify(0); 

		return root; 
	} 

	// Increases value of key at 
	// index 'i' to new_val. 
	increaseKey(i, newVal) { 
		this.arr[i] = newVal; 
		while (i !== 0 && this.arr[this.parent(i)] < this.arr[i]) { 
			const temp = this.arr[i]; 
			this.arr[i] = this.arr[this.parent(i)]; 
			this.arr[this.parent(i)] = temp; 
			i = this.parent(i); 
		} 
	} 

	// Returns the maximum key 
	// (key at root) from max heap. 
	getMax() { 
		return this.arr[0]; 
	} 

	curSize() { 
		return this.heapSize; 
	} 

	// Deletes a key at given index i. 
	deleteKey(i) { 
		// It increases the value of the key 
		// to infinity and then removes 
		// the maximum value. 
		this.increaseKey(i, Infinity); 
		this.removeMax(); 
	} 

	// Inserts a new key 'x' in the Max Heap. 
	insertKey(x) { 
		// To check whether the key 
		// can be inserted or not. 
		if (this.heapSize === this.maxSize) { 
			console.log("\nOverflow: Could not insertKey\n"); 
			return; 
		} 

		let i = this.heapSize; 
		this.arr[i] = x; 

		// The new key is initially 
		// inserted at the end. 
		this.heapSize += 1; 



		// The max heap property is checked 
		// and if violation occurs, 
		// it is restored. 
		while (i !== 0 && this.arr[this.parent(i)] < this.arr[i]) { 
			const temp = this.arr[i]; 
			this.arr[i] = this.arr[this.parent(i)]; 
			this.arr[this.parent(i)] = temp; 
			i = this.parent(i); 
		} 
	} 
} 


// Driver program to test above functions. 

// Assuming the maximum size of the heap to be 15. 
const h = new MaxHeap(15); 

// Asking the user to input the keys: 
console.log("Entered 6 keys:- 3, 10, 12, 8, 2, 14 \n"); 

h.insertKey(3); 
h.insertKey(10); 
h.insertKey(12); 
h.insertKey(8); 
h.insertKey(2); 
h.insertKey(14); 


// Printing the current size 
// of the heap. 
console.log( 
	"The current size of the heap is " + h.curSize() + "\n"
); 


// Printing the root element which is 
// actually the maximum element. 
console.log( 
	"The current maximum element is " + h.getMax() + "\n"
); 


// Deleting key at index 2. 
h.deleteKey(2); 


// Printing the size of the heap 
// after deletion. 
console.log( 
	"The current size of the heap is " + h.curSize() + "\n"
); 


// Inserting 2 new keys into the heap. 
h.insertKey(15); 
h.insertKey(5); 

console.log( 
	"The current size of the heap is " + h.curSize() + "\n"
); 

console.log( 
	"The current maximum element is " + h.getMax() + "\n"
); 

// Contributed by sdeadityasharma
```

Output
Entered 6 keys:- 3, 10, 12, 8, 2, 14 
The current size of the heap is 6
The current maximum element is 14
The current size of the heap is 5
The current size of the heap is 7
The current maximum element is 15


Applications of Heap Data Structure:

Priority Queues: Priority queues can be efficiently implemented using Binary Heap because it supports insert(), delete() and extractmax(), decreaseKey() operations in O(log N) time. 

Binomial Heap and Fibonacci Heap are variations of Binary Heap. These variations perform union also in O(log N) time which is an O(N) operation in Binary Heap.

Order statistics: The Heap data structure can be used to efficiently find the kth smallest (or largest) element in an array. You can see this gfg article to know more about the kth smallest or largest element.

Advantages of Heaps:

Fast access to maximum/minimum element (O(1))

Efficient Insertion and Deletion operations (O(log n))

Flexible size

Can be efficiently implemented as an array

Suitable for real-time applications

Disadvantages of Heaps:

Not suitable for searching for an element other than maximum/minimum (O(n) in worst case)

Extra memory overhead to maintain heap structure

Slower than other data structures like arrays and linked lists for non-priority queue operations.







