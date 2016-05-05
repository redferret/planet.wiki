### Getting to know the system

The simulation has gone through some revisions in the past and it reached a point where it needed to be rebuilt and reorganized. 
The current system may not be as robust but it still needs some time to measure it's inefficiencies when rendering a surface.

To get started clone the repository like normal and import the project into NetBeans, or clone the src directory and use what ever IDE you want. 
The object of interest is the BasicJView. Simply instantiate this to build a very basic test world with a surface that has a height map generated with random noise. Water is also added to the surface so you may see flickers of blue as the water tries to move around and equalize.

#### Layout

The simulation is still being planned out on how it will be built but the system is laid out as follows.

The BasicJView extends a JFrame and uses a Frame object which is a modified JPanel that can render the data given by the simulation. The BasicJView also implements a DisplayAdapter that implements the basic method `repaint()`.

The simulation internally will call this repaint method after the surface is updated. The draw method may be named repaint but it really is a post update method that is called after the surface has an iteration over it.

The BasicJView also encapsulates TestWorld, a world test object used for writing unit tests and for other various testing purposes. The default constructor for TestWorld builds a world with 256x256 cells. Otherwise the parameter is the size of the world being simulated. 

The TestWorld object extends the abstract object Planet and there are a few bits of code needed to get a world started. The Planet is it's own thread that performs updates to the surface. Planet also encapsulates a Surface that it works on. A Surface extends from a SurfaceMap which is also a thread that posts updates on the time scales and the age of the planet.
The SurfaceMap encapsulates a Map of cells and other various methods for accessing this map.

The simulation can also be setup to have a high resolution surface, hopefully 2048x2048, by creating multiple SurfaceThreads that act on a section of the map. There are collisions of shared resources but it is still limited to only the edges of each section and the Map is concurrent and thread safe.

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

(b) - This is what connects the simulation and your display together. When the simulation is finished updating the surface it will signal your display by calling the `repaint()` method. The code snippet is inside a constructor that constructs an object that extends JFrame. Naturally this also contains the `repaint()` method.

(c) - This is just for the Frame object so that it can access and render the surface. Your display will also need access to the surface to get data.

(d) - Nothing will happen unless the simulation is started.

