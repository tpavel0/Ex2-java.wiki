This project is about Directed Weighted Graphs. 
Developing it into data Structure by creating nodes and edges and than handling them
to create a file and than the ability to upload it as well.
in addition to all of that , there are many functions you can use on the Graphs like checking what ever the graph is connected, shortest path between 2 nodes and etc.

### Data Structure classes ### 

1. ## nodes + edges   
basic form of data Object oriented - contains needed information to construct graph.

## nodes Contains:
1. int key - the number of the node -act as primeKey.
2. int tag - assistant tag for functions.
3. double weight - weight of the node.
4. String info - save info (can be empty).
5. Point3D location - node location on the graph.

as well as get/set functions

## edge contains 
1. int src - the source node of this edge.
1. int dest - the destination node of this edge
1. int tag - assistant tag for functions.
1. double weight - the weight of the edge.
1. String info - save info (can be empty).

## DGraph contains ## 
HashMap<Integer, node_data> nodesMap - contain all the nodes in the graph.
HashMap<Integer, HashMap<Integer,edge_data>> edgesMap - contain all the edges in the graph.
int edgeCount.
int MC (mode counter).

as well as other function like get/set/remove/add/connect and etc.

### Algorithms class  
## Contains Parameters 
DGraph graph -which is the graph we want to draw or do others activities on it.

## Methods 
the methods we told to make(since it implements graph_algorithms) as well as get/set and some extra
methods like DFS algorithm and Dijkstra algorithm. 

