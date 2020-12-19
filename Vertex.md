# NodeData
> Implemets node_data and Comparable.

## Data Structor & Fields:
* An int _key_ which represents the uniq key of the vertex.
* An int _tag_ to be used freely.
* A GeoLocation _loc_ which represents the geographical location of the vertex in the graph.
* A String _info_ to be used freely.
* A double _weight_ which represents the weight of the node.
* A boolean _isVis_ which represents whether or not the vertex has been visited in the Tarjan's algorithm.
* A NodeData _pred_ which represents predecessor (father) node.
* A HashMap of Integer and node_data _neighbors_ which represents the edged that are *coming out* of the vertex.
* An ArrayList of Integer _cToMe_ which represents the edged that are *coming in* the vertex.

## Functions:
* A regular constructor.
* An override of the equals, hashCode and compareTo functions- allowing to compare to vertices based on their weight, location and list of neighbors. Will be used later on DWGraph_DS.
* Getter and setters. to _key_ , _loc_ , _weight_ , _info_ , _tag_ , _isVis_ , _pred_

## Inner Class:
### GeoLocation

> Implemets geo_location.
### Data Structor & Fields:
* A double _x,y,z_ represents the location on a 3D graph.
 
### Functions:
* An override of the equals and hashCode functions- allowing to compare to locations based on their x,y,z.
* Getter and setters. to _x_, _y_, _z_.
* Distance which returns the distance between the currenct location anda given location.