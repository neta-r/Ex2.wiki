# Arena

This class implements the arena of the game where the specific graph is saved, and the current pokemons and agents status is being saved and worked on,
it represents a multi agents arena which moves on a graph and tries to catch the pokemons.

# Data Structor & Fields:
* _directed weighted graph_ which represents the graph which is used in the arena.
* _agents_ a list of agents which represents the agents in the game.
* _pokemons_ a list of pokemons which represents the current pokemons in the game.
* _info_ a list of Strings which contains information about each agents , and the time left for the game.
* _time_ which represents the time left for the game.

## Functions:
* _normal constructor_ which initilizes the info and time , pokemons,agents and graph are being added later in the game.
* _updateAgents_ which reads agents from a Jsonfile and creates,or updates all the agents in the game and returns a list of agents which represents the game's agents current status.
* _json2Pokemons_ function which reads the status and number of pokemons from the server in the format of Json and turns it into actual objects of pokemons , the function returns a list of pokemons which represents the current status of all the current pokemons in the game , the function only reads the pokemon and does not actually put it in the graph.
* _update edge_ a function which is used after json2Pokemon which updates each pokemon's edge based on their geolocation in the game and puts each pokemon on the graph.
* _w2f_ fuction to turn the graph's "world" (by Geolocation and such) to actual visualisation that can be read in the GUI.
* Getters and setters of _agents_ , _pokemons_ , _info_ ,  _time_.


