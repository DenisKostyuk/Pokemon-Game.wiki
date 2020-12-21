## DWGraph_DS Class 

This class implements a directional weighted graph and implements several functions that can be used on the graph.
The following methods that are in this class : 

• `DWGraph_DS() :` this method creates a new directional weighted graph object .

• `getNode(int key) :` this method return the specified node which his key was given as argument.

• `getEdge(int src , int dest) :` this method return the edge between a source node and a destination node which their keys were given as argument.

• `addNode(node_data n) :` this method gets a node object as argument and adds this specific node to the graph.

• `connect(int src , int dest , double weight) :` this method gets a source and a destination keys of specified nodes and connects them with , also the edge is initialized with a weight which was given as argument.

• `getV() :` this method return all the nodes that were added to a specified graph.

• `getE(int node_id) :` this method gets a key and return all the neighbors of this specified node with the key that was given as argument.

• `removeNode(int key) :` this method gets a key of a node and removes this node from a specified graph.

• `removeEdge(int src , int dest) : ` this method gets a source and destination nodes and removes the edge between the two nodes which their keys were given as arguments.

• `nodeSize() :` this method return the number of nodes that are in a specified graph.

• `edgeSize() :` this method return the number of edges that are in a specified graph.

• `getMC() :` this method return all the changes that were done on a specified graph.

• `equals(Obejct obj) :` this method return true or false if there is an equation between two graphs.

• `toString() :` this method print the graph information.