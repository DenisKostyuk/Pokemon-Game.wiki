### DWGraph_Algo Class

This class represents some algorithms that can be done on a directional weighted graph.
The methods that are implemented in this class are : 

• `DWGraph_Algo() :` this method creates an object of this class.

• `init(directed_weighted_graph g) :` this method gets a graph as argument and initializes the class object so that the algorithms that are writen in this class will work on.

• `copy() :` this method makes a deep copy of a graph which creates a new graph with the same information as the graph that called this function.
copies all the nodes and all the edges and all the connections between them with adding all the weights on all related edge.

• `isConnected() :` this method returns true or false either there is a way to get from each node to any other node on this graph (in other words , it will return true only and only if you can travel along the graph from every node you want to any other node you choose ).

• `shortestPathDist(int src , int dest) :` this method return the shortest path from a src node to a dest node which their keys were given in the argument by returning the minimum sum of weights which counted by the shortest path to get from the source node to the destination node. 
if there is no path between source to the destination , the function will return -1.
this method uses the BFS algorithm which counts the shortest path by counting the weight for each edge.

• `shortestPath(int src , int dest) : ` this method return a list of the shortest path distance between the source node to the destination node which their keys were given as arguments.
the list will include all the path including the source node and the destination node and ofcours whats between them that the method returns.
this method uses the BFS algorithm which counts the shortest path by counting the weight for each edge.

• `save(String file) :` this method saves the graph in a JSON format and saves it by the name that is written in the argument.

• `load(String file) :` this method gets a name of file in the argument and loads the JSON file that is related to this file on the computer .

• `reverseGraph() :` this method makes a reverse to a specified graph (by saying revere the meaning is the nodes are the same , but this method makes the connections backwards and because of that the graph is reversed).

• `compare(ed1 , ed2) :` this method compares the weights of two nodes that were given as arguments. 
