
this class perform set of graph's theory operation on a graph.

## Variables
**graph graph** -  the graph this class sets it's operations on it
## Methods
### void init(graph g)
gets a graph for initiation, sets it's core of operations on it.

### void init(String file_name)
gets a java stream file on a graph and init the graph of this class with it.

### void save(String file_name)
save this graph to a java stream file.

### graph copy()
returns a copy of the graph.

### boolean isConnected()
return if every vertex is reachable from every other vertex.

### double shortestPathDist(int src, int dest)
given source and destination, returns the weight of the shortest path between this source and destination. if there isn't a path the function returns **Double max value as infinity**.

### List<node_data> shortestPath(int src, int dest)
given source and destination, returns List of nodes of the shortest path between this source and destination.

### List<node_data> TSP(List targets)
computes a the **shortest path which visit each node in the targets List**. If no possible route exists returns an **empty list**.
we implement this problem by calculate all possible routes that include the targets' node (taking the sum of the shortest path of every combination between those nodes, That is different from calculate every possible existing route on the graph) and we take the shortest route. because no restrictions have been told about the efficiency of the code we chose a a less efficient algorithm in order to always get the best answer.

