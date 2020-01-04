**This class represents a directional weighted graph.**
**The class has a road-system or communication network in mind - and should support a large number of nodes (over 100,000)**.This class implements the graph interface, representing a basic graph that contains edges and verticles.

This graph contains HASH MAP of Dnodes(the graph Vertices)  And enables the following functions.


**DGraph class-** _public DGraph(DGraph g)deep copy constractor

**public node_data getNode**(int key)-return the node_data by the node_id,(key)

**edge_data getEdge**(int src, int dest)-return the edge_data

**public void addNode**(node_data n) - add a node to the graph

**public void connect**(int src, int dest, double w) -connect between two dots

**public Collection**<node_data> getV() -return the collection of the node data

**public Collectio**n<edge_data> getE(int node_id) - return all the edge of this node data

**public node_data removeNode**(int key) -remove node by key

**public edge_data removeEdge**(int src, int dest) -remove edge

**public int nodeSize**()-return the number of the nodes in the graph

**public int edgeSize**()- return the number of the edgein the graph