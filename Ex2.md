## Ex2 Class

This class implements the game running process which in this class there is an implementation of an algorithm that makes the Agent to catch as many pokemons as he can on each stage of the game.
This class implements the following methods : 

• `run() :` this method implements all the running process of the game which.

• `init() :` this method initializes the beginning of the game on each level .
Places the agents at the right places  , initializes the pokimons on their right places.
Initializes the Arena of the game .

• `moveAgents() :` this method implements the chase of the agents after the pokemons , moves the agents along the arena , and sends each agent to an other pokemon.

• `setingTheHashMap() :` this method initializes each agent with the shortest path distance to a pokemon with the highest priority which is the value of the pokemon.


• `agentRunShortestPath(CL_Agent) :` this method gets an agent as argument and sends him to the pokemon with the highest priority to catch and eat him .

• `queuePokemons() :` this method uses a data structure priority queue to add all the pokemons that are available at each level of the game and makes the priority so that the pokemon with the highest value will be the first to poll out of the queue.

• `buildGraph() :` this method gets a JSON information and this method builds the graph from this JSON information.

