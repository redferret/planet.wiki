### Getting to know the system

The simulation has gone through some revisions in the past and it reached a point where it needed to be rebuilt and reorganized. 
The current system may not be as robust but it still needs some time to measure it's inefficiencies when rendering a surface.

#### Units
The simulation's units are still pretty arbitrary but right now all the units are in metric.
 * Mass is in kilograms 
 * Volume is in cubic meters
 * Density is in grams per liter OR kilograms per cubic meter
 * The Height is in meters
 * The Base of each cell is in square meters

#### Basic Layout

The simulation is still being planned out on how it will be built but the system is laid out as follows:

The BasicJView extends a JFrame and uses a Frame object which is a modified JPanel that can render the data given by the simulation. The BasicJView also implements a DisplayAdapter that implements the method `repaint()`. The simulation internally will call this repaint method.

The BasicJView also encapsulates TestWorld, a world test object used for writing unit tests and for other various testing purposes. The default constructor for TestWorld builds a world with 256x256 cells. Otherwise the parameter is the size of the world being simulated. 

The TestWorld object extends the abstract object Planet and there are a few bits of code needed to get a world started. Planet encapsulates a Surface that it works on. A Surface extends from a SurfaceMap which is also a thread that posts updates on the time scales and the age of the planet as well as calling that repaint method given by the DisplayAdapter.
The SurfaceMap encapsulates a Map of cells and other various methods for accessing this map. The map is a ConcurrentHashMap used for multithreading. The simulation can be setup to have multiple threads working on the surface at the same time, therefore the simulation can also be setup to have a high resolution surface, possibly 2048x2048, by creating multiple SurfaceThreads that act on a section of the map, this can just be specified by the Planet constructor. There are collisions of shared resources but it is still limited to only the edges of each section. To read more about the simulation and multithreading [read this page](https://github.com/redferret/planet/wiki/Threads).

More to be written...  

#### The TestWorld and DisplayAdapter

In the constructor of the BasicJView you can see how to connect a display to the simulation.
```Java
testWorld = new TestWorld(); // Instantiate a world (a)
testWorld.getSurface().setDisplay(this); // This object implements DisplayAdapter (b)
        
renderFrame = new Frame(SIZE, SIZE);
renderFrame.registerMap(testWorld.getSurface()); // Register the world's surface with the Frame (c)
add(renderFrame);
        
addWindowListener(new JAdapter());
setDefaultCloseOperation(DISPOSE_ON_CLOSE);
setSize(SIZE, SIZE);
setLocationRelativeTo(null);
setVisible(true);
        
testWorld.play(); // Start the simulation (d)
```
(a) - There will most likely be other types of world objects to instantiate but the TestWorld is the only one so far and you are able to create your own too.

(b) - This is what connects the simulation and your display together. When the simulation is finished updating the surface it will signal your display by calling the `update()` method.

(c) - This is just for the Frame object so that it can access and render the surface. Your display will also need access to the surface to get data.

(d) - Nothing will happen unless the simulation is started.

