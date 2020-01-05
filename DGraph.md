represents a graph.

## Variables
**HashMap<Integer , node_data> hashMap** - represents the nodes of this graph.

**int MC** - number of changes that have been made on this graph.


## Methods
constructor (empty and copy)

get and set for every variable

### node_data getNode(int key)
return a node given it's key. if doesn't exist returns null.

### node_data getNode(int src, int dest)
return en edge given it source's key and it destination's key. if doesn't exist returns null.

### void addNode(node_data n)
get a node given it's key.

### void void connect(int src, int dest, double w) 
get a node given it's key.

### Collection<node_data> getV()
returns a list of the graph nodes

### Collection<node_data> getE(int node_id)
returns a list of the node edges given its key.

### node_data removeNode(int key)
remove this node from the graph and returns it.

### edge_data removeEdge(int src, int dest)
remove this edge from the graph and returns it.

### int nodeSize()
return the number of nodes on this graph

### int edgeSize()
return the number of edges on this graph