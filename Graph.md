## DWGraph_DS
>Implements directed_weighted_graph
this class represents the directed weighted graph in the repo

## Fields and Data Structors:
* Hashmap _graph_ which represents all the nodes of the graph and their keys.
* Int _numOfEdges_ which represents the total number of edges in the graph being.
* Int _ModeCount_ which represents the number of changes made to the graph.

## Functions:
* a _normal_ constructor and a _copy constructor_ to deep copy another graph.
* _equals_ method is being overridden in this class in order to compare between 2 graphs by all their nodes.
* _hashcode_ is being overridden in this class to use number of edges, mode count ,and hashmap.
* _getNode_ function is used to get a specific node from the graph by their unique key.
* _getEdge_ function is used to get a specific edge between 2 nodes.
* _addNode_ function is used to add a node to the graph by given a pointer to said node.
* _connect_ function is used to connect between 2 nodes and with a given weight of the edge , if one of the nodes isn't in the graph ,or is null then nothing is done, if there is already an edge between 2 nodes given ,then _connect_ only changes the weight of the graph.
* _getV_ function returns a collection of all the nodes in the graph.
* _getE_ function returns a collection of edges connected to a given node , if no node is given as a parameter then the function returns a collection of all the edges in the graph.
* _removeNode_ fuction is used to remove a node from the graph ,delete all the edges connected to it and coming out of it and returns the node
if the node is not in the graph nothing is being done and null is returned.
* _removeEdge_ function disconnect between 2 given nodes and returns it , if one of the nodes is null or the edge dosent exist ,nothing is done and returns null , if edge was removed then the number of edges in the graph is reduced.
* _getters_ for the graph's number of nodes, edges and changes in the graph.
