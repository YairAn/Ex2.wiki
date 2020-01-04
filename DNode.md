**This class represents the set of operations applicable on a node (vertex) in a (directional) weighted graph.**

**parameters**:

key - the id of the node.

Location(3D) -  the location (of applicable) of this node,

HashMap edged- contian all the edges that the node have and all te Neighbors he has.

In addition the following Dynamic parameters that are useful for other callss.

int Tag;
   String Info.
   boolean Visited;
   List<node_data> ShortestPath;