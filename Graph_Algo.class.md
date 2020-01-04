**this class represents the "regular" Graph Theory and methods.**

this algo graph will contain DGraph Object and  enable to perform the following functions



**Init(graph)** - a method thats initialize this graph_algo graph with the given graph.

**.Init (file)** - a method that’s initialize this graph from a txt. file.

**.Save** - a method that’s save this graph as a txt. File.

 **graph copy**-  Compute a deep copy of this graph.
	 
**isconnected**- Returns true if and only if (iff) there is a valid path from EVREY node to each
 other node. ( assume directional graph - a valid path (a-->b) does NOT imply a valid path (b-->a)).

**shortestPathDist**t- a method that calculate the shortest path from given source point to given destination point, in form of the lowest total weight. (This**** function's algorithm is base on the Dijkastra algorithm.)

**shortestPath**(int src, int dest) - return a list of nodeד that is the shortest way from src to dest

**all0**-this fuctin set all the vertexes in a graph to "unvisited" nodes(boolean condtion.) The goal - to know if a particular function has previously passed the same vertex

**TSP**(List targets) - return the short path that include every node in the input list 'targets'
