# Graphs
## Objective

In this lab, you will write a `Graph` class that represents a simple, undirected graph. 

A graph object carries a set of vertices. To your project, you will need to add two classes: 
## `Vertex` 

- Each vertex will carry a label/name, an indicator of whether or not this vertex has been visited, and an adjacency list (what other vertices is it connected to?) 
- To make an instance of this class, the client must provide a label/name 
- Contains appropriate mutators/accessors for the fields
- toString method for the vertex (gives the name of the vertex followed by a list of its neighbors in this format: A \[C, D, F, G\] //A is the vertex; it is connected to C, D, F, and G) 

## `Graph` 

-  Each graph has a HashMap of vertices (label is the key, vertex object is the value). 
- Contains a default constructor that creates an empty set of vertices
- The following methods: 
	- `void addEdge(String startLabel, String endLabel)` 
		- Adds an edge between the vertices by the given names (updates their adjacency lists)
		- If a vertex does not exist in the graph, then it will be added to the graph before the adjacency lists are updated
	- `void addEdgesFromFile(String fileName)` 
		- Reads from the file of the specified name and adds the edges listed in the file
		- The file will contain several lines of text. Each line will contain two vertex labels (separated by a space) between which an edge exists. 
	- `ArrayList<Vertex> depthFirstTraversal(String label)`
		- Generates a list of vertices in the order of visitation that is a valid depth first traversal of all vertices starting at the vertex with the given label
		- If the vertex does not exist, an empty list will be returned
	- `ArrayList<Vertex> breadthFirstTraversal(String label)`  
		- Generates a list of vertices in the order of visitation that is a valid depth first traversal of all vertices starting at the vertex with the given label
		- If the vertex does not exist, an empty list will be returned
		- String toString()
		- Returns information about each of the vertices contained in the Graph (the values() method in HashMap will be useful to you) 
