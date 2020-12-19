# Ex2
> Implemets Runnable.

## Data Structor & Fields:
* A MyFrame [_win_](Frame) which is the frame of the game.
* An Arena [_ar_](Arena).
* A dw_graph_algorithms [_algo_](Graph's%20Algorithms) which is the graph.
* A game_service game which is the server object.
* A boolean _firsRun_ which represents the first time the function moveAgents is being called.
* A boolean _change_ which represents whether or not the location of the pokeballs or pokemons has been change.
* A long _dt_ which represents when the server is being called again and when the frame is being repaint again.
* An int _id_ which is the user's ID.
* A PriorityQueue<Container> _queue_ which represents every combination of pokemon and pokeball there is.

## Functions:
* The main fucntion: which initializing the id and scenario number and then starts the game. First checks if there are arguments in the args array if here isn't calls the [popUp](Pop%20Up%20Frame).
* The run function: while the game is still running calls moveAgents function and repaint the _win_. After the game ends calls creat a [_score_](Score%20Frame) to show the score of the game.
* Init function first initializing all of the variables. To initialize the graph uses the function "saveAsString" and the _algo_'s function "load".
Also the function is "breaking" the game.toString to information in order to know number of agents to locate. Afterwards it is giving every pokemon the edge it is on using the "updateEdge" function. In order to locate the agents smartly 
