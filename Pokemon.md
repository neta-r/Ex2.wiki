# CL_Pokemon

## Data Structor & Fields:
* A edge_data _edge_ which represents the edge the pokemoon is on.
* A double _value_ which represents the worth of the pokemon.
* A int _type_ which represents whether it's on a upward and downward edge.
* A Point3D _pos_ which represents the geographic location of the pokemon.
* A double _min_dist_ which represents the minimal distance between the pokemon and it's next eater.
* A CL_Agent _nxtEater_ which represents the next agent that is going to eat this pokemon.
* An int _closePkm_ which represents the number of pokemos that are close to this pokemons. Will be used to locate the agents smartly.

## Functions:
* A regular constructor.
* Getters and Setters to _closePkm_ , _edge_ , _pos_ , _type_ , _value_ , _nxtEater_.
* An override of the equals and hashCode function allowing to compare to pokemons based on their locations.