# Container
> Implemets Comparable.

## Data Structor & Fields:
* A CL_Pokemon _pok_ which represents the pokemon that was chosen.
* A CL_Agent _agent_ which represents the pokeball that was chosen.
* A double _dist_ which represents the distance between them.
* A dw_graph_algorithms _algo_ which represents the graph.

## Functions:
* A regular constructor. (The _dist_ field is determined by the shortestPathDist function in the [graph Algorithms](Graph's%20Algorithms).
* Getters to _pok_ , _agent_ and _dist_.
* An implemintation of the compareTo function that comparing two containers by their _dist_ field.