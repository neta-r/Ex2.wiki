# EdgeData
> Implements edge_data and Serilizable

## Data Structor & Fields:
* _src_ and _dest_ int which represent the id of the source and destination nodes of the edge
* int _tag_ which used for algorithms in the graph
* double _w_ which represents the weight of the edge
* String _info_ which helps algorithms in the graph

## Functions:
* _equals_ and _hashCode_ are being overriden in order to compare between the diffrent edges and to be used in graph algorithms
* _getters_ and _setters_ for every field of the edge
