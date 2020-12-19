# CL_Agents

This class represents a single occurence of an agent inside the game.

## Data Structors & Fields
*  _id_ - represents the unique id of a specific agent.
*  _pos_ - represents the current geo location of the agent.
* _speed_ - represents the speed of the agent , it increaces as the agent "eat" more pokemons.
* _current edge_ represents the edge on which agent is currently on.
* _current node_ represents the node on which the agent is currently on , if its on the middle of the edge then current node represents the source node of said edge.
* _directed weighted graph_ - the graph on which the agent operats on.
* _current fruit_ - represents the current pokemon the agent is headed to.
* _value_ - the value of the agent , the value is increased by "eating" more pokemons.
* _path_ - the path of the agent from it's current node to the destination node of the current pokemon.
* _lastEaten_ - a String which saves the geolocation of the last eaten pokemon , it is used later to check if the agent is "stuck " on a pokemon and cant eat it.

## Functions:
* _normal Constructor_ - for a new agent, initialize the graph, the value , current node, position , id , path , and speed.
* _update_ - update the current agent in refrence to the status of the game and server , it receive the current agent status via the server in JSON format and translate it to an agent object.
* _toJSON_ - turns the current agent's status and values to JSON.
* _SDT_ - a function which have a getter and setter , it receive a long and pokemon and if the said pokemon is a pokemon in which the agent is having a hard time to eat , SDT caculates the new number to send to the server so the agent will succeed to eat the pokemon.
* _getters and setters_ for curr edge, curr fruit, path , value , speed, last eaten,id and geolocation.


