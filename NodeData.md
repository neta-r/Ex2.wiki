# NodeData
> Implemets node_data and Comparable.

## Data Structor & fileds:
* A GeoLocation _loc_ which represents the geographical location of the vertex in the graph.
* A String _info_.
* A double _weight_ which represents the weight of the node.
* A boolean _isVis_ which represents whether or not the vertex has been visited in the Tarjan's algorithm.
* A NodeData _pred_ which represents predecessor (father) node.
* A HashMap of Integer and node_data _neighbors_ which represents the edged that are *coming out* of the vertex.
* An ArrayList of Integer _cToMe_ which represents the edged that are *coming in* the vertex.

## Functions:
* A regular constructor.
* An override of the equals function- allowing to compare to vertices based on their weight, location and list of neighbors. Will be used later on DWGraph_DS.
* 