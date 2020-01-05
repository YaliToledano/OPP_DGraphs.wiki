# Graph_GUI
uses StdDraw in order to draw 
## Variables(static)
**graph LastGraph** - used to save the last graph that was drawn.

**int mc** - saves the Mode count of LastGraph.

## Methods
### void save(filename)
saves Lastgraph as a seralizable file with the given file name.

### void load(filename)
loads and draws a seralizable file with the given file name.

### void draw(graph)
draw a given graph and makes it Last graph, also calculates correct dimensions so the graph can be drawn properly.
### run 
this class should be run as a Theard in order to notice if changes were made to LastGraph
and draw them accordingly.