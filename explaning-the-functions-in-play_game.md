<br>

## Expalnation to the functions in play_game

### start_game
we will start the client and get the graph.
<br>we will find the center of teh graph and tell the server to start the agents on the center node.
<br>we will start the client
<br>while the client is running:
<br>  we will clear pokD
<br>   we will run the gui
<br>   we will reload the pokemons and agents from the server
<br>   we will call the function attach_pokemon_gui
<br>   we will loop through the agents and tell them to change there dest
<br>   and we will print the client info

### create_graph
this function takes the json string and makes the objects Node and Edge that represent the graph
<br> and then adds the nodes and edges to the graph dictionaries of nodeD and edgeD


### add_pokemons
this function takes the json string and makes the object Pokemon
<br>and then adds the Pokemon to the dictionary pokD

### add_agents
this function takes the json string and makes the object Agent
<br>and then adds the Agent to the dictionary agD


### shortest_path
Returns the shortest path from node id1 to node id2 using Dijkstra's Algorithm
<br>we will check if id1 and id2 are in the graph.
<br>if they arent in the graph we will return (inf,[])
<br>we will checkif they are the same, if they are we will return (0,[id1])
<br>if they are in the graph we will run dijsktra
<br>dijsktra will return a tuple with 2 dictionarys
<br>we will accesses the dictionary and get the values that we need.
<br>we will put them in a tuple and return them
<br>the run time is O(|v|^2) v=vertexes



### centerPoint
Finds the node that has the shortest distance to it's farthest node.
<br>we will run dijesktra for each node.
<br>we will find the longest path in each dictionary and add it to a new dictionary.
<br>that holds the node and the distance.
<br>we will go through the dictionary and find the the smallest value.
<br>and return the key and value
<br>the run time is O(|v|^3) v=vertexes



### dijasktra
an algorithm to find the shortest distance and path from 1 node to all other nodes in the graph
<br>we implemented this algorithm with a priority queue
<br>to reed more about this algorithm https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm
<br>the run time of this function is O(|v|^2+|e|)


### find_distance
finds the distance between 2 points in a 2D surfice

### find_correct_edge
finds the edge that the pokemon is on
<br>we will go through the edges in the graph till we find the correct one
<br>we will calculate the distance from the ends of the edge =d1
<br>we wll calculate the distance from the pokemon to each edge =d2+d3
<br>if d1+eps>d2+d3>d1-eps than this is the correct edge we just need to check if this the correct type
<br>we will do that by seeing if the dest-src had the same sign as the pokemon, if theye do they are a match
<br>other wise the edge from dest to src is the correct edge
<br>once we find the correct edge we will add the edge to the pokemon

### attach_pokemon_agent
we will put all of the Agents into a list and do the same for the pokemons
<br>we use 2 loops to try to connect the agents to the pokemons as best as possible.
<br>the outer loop will go through the list of agents, the inner loop will gp through the list of pokemons
<br>we will use digasktra to find the shortset path from where the agent is to the src of the edge that the pokemon is on
<br>than we will take the distance between them and divide by the agents speed and than we will divide by the pokemons value,
<br>all this will give us a small number we will find the lowest number and the agent will be paired with that pokemon.
<br>this way the agent will go the pokemon that is relatively closest but that will also make the agents speed get higher faster.
<br>we will take the list from the dijsktra and by the size of it we will decide what the dest of the agent should be.
<br>than we will remove the pokemon from the list so that we don't have 2 agents going after the same pokemon


### run_GUI
this function will run the GUI
<br>we will make simple objects for the nodes, edges,agents and pokemons
<br>we will find the min and max x and y in the graph to make  a scalar for all the objects
<br>we created in event for the end of the game that will stop it if you prees the x to close the window
<br>and there is a button to press to end the game.
<br>on the top of the of the GUI there is a counter for the mover and grade, and a count down for the time
<br>we will plot all the objects on the graph than we will show it.


### scale
get the scaled data with proportions min_data, max_data relative to min and max screen dimentions

### my_scale
 gets a value and returns the changed value from the scaler