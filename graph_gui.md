this class is a gui thats give the user to display a graffic show of a graph and manipulate it with a nubmer of algoritms 
using jframe and stdDraw.

for a start after you build your graph you can call the gui builder in your main program using for exaple: 

1.  *graph_gui g = new graph_gui(DGrahp1);*
2.  		g.setVisible(true);

in the window that pops up you will have a menu that you can use do impliements the algorithms.
menu:

* draw graph - will draw the graph in a new window.

* shortest Path way - will open an input window and ask you to enter a searce point and destenation point ,
then draw the graph with the path you wanted in color green.
also show in  the botton of the window the distance of the shortest path.

* tsp - in the input window you can enter the list of point that must be on the way of the 'travel' and to finnish enter -1.
then a graph will be drawn with the choosen way collored in green.

* is Connected - draw the graph and write at the bottom of the screen if its connected or not.

file:

* save to file - open a window witch lets you named the file and choose where in your operation system to save it 

* draw from file - open a window that let you look and search the file you want to load from your os and then draw the graph.
(the file must be from the same type it was saved )

 