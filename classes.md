### In this project we have 5 classes:

<b>node</b>
<br>the node has a (x,y,z) coordinance Id, Tag and Dictionaries.
<br>there is dictionary to hold all the edges going into the node and another for all the edges leaving the node.
<br>the node has getters for all the attributes and a setter for the tag.

<b>edges</b>
<br>the edge is made up of 2 nodes-src and dest and a weight.
<br>there is a getter for all of attributes, and a seeter for the weight.

<b>DiGraph</b>
<br>the DiGraph has 2 dictionaries, 1 for the nodes the other for the edges, it also has a mode counter. the functions in this class are:
<br>v_size returns the amount of nodes in the graph
<br>e_size returns the amount of edges in the graph
<br>get_all_v returns a dictionary of all the nodes in the graph
<br>all_in_edges_of_node returns a dictionary of all the edges that go into this node
<br>all_out_edges_of_node returns a dictionary of all the edges that leave this node
<br>get_mc returns the mode count of the graph - each time that the graph changes the mode count gets 1 bigger
<br>add_edge adds an edge to the graph
<br>add_node adds a node to the graph, if the node given doesnt have a coordinance, we will give it random values between 0 and 1 for each element in the coordinance.
<br>remove node removing the node from the graph
<br>reomve edge removeing the edge from the graph and from all dictionary that may have the edge in it.

<b>Agent</b>
<br> the agent has an id, value, src, dest , speed, (x,y,z) coordinance, and a pokemon.
<br> there are getters for all areibutes and setters for src,dest, coordinance and pokemon

<b>Pokemon</b>
<br>the pokemon has a type, value,(x,y,z) coordinance, and an edge.
<br>there are getters for all areibutes and setters for the edge.

<b>playgame</b>
<br>the calss playgame has the algorithms and the GUI. the GUI is its own function in the calss so that the GUI and algorithm are intertwined as little as possible.
<br> the atributes of this calss are graph=DiGraph, agD- Dictionary of agents, pokD- Dictionary of Pokemons
<br> this class has the function:
<br> start game - this function runs the game, its connects with teh server, runs the alogorithms to get all the data from the srever, runs algorithms to find the next dest for the agent, and call the run_GUI function.
<br>create_graph - this function gets a json string from the server and creats a graph.
<br> add_pokemon - this function gets a json string from the server, creats a Pokemon and adds it to pokD.
<br> add_agent - this function gets a json string from the server, creats a Agent and adds it to agD.
<br>shortest_path - find the shortest distance between 2 nodes in the graph. 
<br>dijsktra - finds the shortest distance and path from 1 node to all other nodes in the graph. 
<br>centerPoint - finds the most center point in the graph by weight.
<br>find_distance - finds the geometrical distance between 2 2d point on a sufrace.
<br>find_correct_edge - finds the edge that the pokemon is on.
<br>attach_pokemon_agent - find the best pokemon for each agent to go after
<br>run_Gui - runs the GUI
<br>scale - scales a value, so that it is in between 0 and 1
<br>my_sacle - calls the function scale with the correct values
