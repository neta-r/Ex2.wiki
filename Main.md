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
Also the function is "breaking" the game.toString to information in order to know number of agents to locate. Afterwards it is giving every pokemon the edge it is on using the "updateEdge" function. In order to locate the agents smartly the function is marking groups of close pokemons and locate the agents close to them using the functions "markClosePkms" and "locateAgents".
* markClosePkms is going over all of the pokemons in the graph and each's neighbors and marks the distance between them using _algo_'s shortestPath function. If the distance is bigger then edges the pokemons are not close to each other.
* locateAgents is devided to a case where the graph is connected and to a case it's not. To determine that the function is using _algo_'s "isConnected" function.
* * If the graph is connected the function is creating a priority queue of pokemons (the comperation is based on the number of close pokemons) then simply locating the agents to the first pokemon in the queue and poll it and then to the second etc..
* * If the graph is not connected the function is creating a list of components using _algo_'s "getComponents" function. then simply locate agent in each component. If there are agents left to locate the function is locating them in the component with the maximun number of vertices (beacuse there a bigger chance a pokemon will appear there).
* saveAsString function is simply saves the given Json graph as a String using the "FileWriter" library.
* moveAgents is the main function of the game. First it is communicating with the server in order to get the most update information about the agents and the pokemons. It sets the data in the _ar_ then check if the new information is any different then the old one using the "checkChange" function. If there was a change or it is the first run the function determines the targets to all the agents using the "setWays" function. Afterwards it choses the next edge for each agent using the "chooseNextEdge" function.
* checkChange function is going over all of the agents' paths in the arena and checking if even one of them has finished the path. Returns true of that is the case.
* setWays function is going over all of the agents and the pokemons and the arena and adding each combinaion of them as a [_Container_](Container) object. Then calls the function of "chooseTarget" and finally sets _firstRun_ to false.
* chooseTarget is the function that determines the next target to each agent. The function is going over the _queue_ of Containers and askes if in this certain combination of agent and pokemon the agent has no target and the pokemon has no agent to eat it. If this is the case this pkemon will be eaten by this agents. *reminder:* the queue is order by the distance between the pokemon and the agent to get the best match to each agent. The function also check the distance to the pokemon and the speed of the agent and if needed lower the _dt_ so the agent won't miss the pokemon because of it's speed using the "set_SDT" function on [Agent](Agent)'s class.
* nextNode is the function that determines the next eage to go to in the agent's path. It is taking the list of edges the agent has to go over in order to get to the pokemon and tell him which is next. It sets the agent's path to the new path.