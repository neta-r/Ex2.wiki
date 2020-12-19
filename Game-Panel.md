# Game Panel
>  extends JPanel.

## Data Structor & Fields:
* A Graphics2D _g2D_.
* Image _agent_, _pikachu_, _mew_, _back_ the images the panel draw.
* Arena _ar_ the arena the panel is workingon.
* directed_weighted_graph _gr_ which represents the graph.
* Range2Range _w2f_ to adjust the graph to the panel size.

## Functions:
* A regular constructor.
* UpdatePanel is the function that set the size of the panel and the graph size according to the given hight and width (uses w2f function of the [arena](Arena))
* Paint function is the function that draws everything in the graph. in order to divide the work it uses functions such as "drawGraph", "drawPokemons", "drawAgants", "drawInfo".
* drawNode is the function that draws the vertices in the shape of a circle. Uses the geoLocation of the nodes in the graph and the fillOval function of the JPanel.
* drawGraph is the function that draws the graph, it goes over _g_'s vertices and edges and calles drawNode and drawEdge functions when needed.
* 
