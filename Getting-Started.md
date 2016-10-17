### Getting to know the system

The simulation has gone through some revisions in the past and it reached a point where it needed to be rebuilt and reorganized. 
The current system may not be as robust but it still needs some time to measure it's inefficiencies when rendering a surface.

#### Units
The simulation's units are still pretty arbitrary but right now all the units are in metric.
 * Mass is in kilograms 
 * Volume is in cubic meters
 * Density is in kilograms per cubic meter
 * The Height is in meters
 * The Base of each cell is in square meters

There will be a factor of 1,000 to all measurements for scaling reasons. This means that 1 kilogram will be representing 1,000 kilograms. i.e. mass = 1; // Actually means 1,000 kilograms
height or altitude = 1; // Actually means 1 kilometer or 1,000 meters.
#### Basic Layout
The simulation has surfaces like Geosphere and Biosphere that all extend each other and ultimately the Surface which extends the SurfaceMap data structure that contains the actual data.
This helps organize code and also organize Tasks that will work on the Surface. Each Task is nested as an inner member class so that each thread will contain it's own resources like delays or other data that shouldn't be shared between other threads, otherwise Atomics needs to be used.

##### BasicPlanet

The BasicPlanet extends a JFrame and uses a Frame object which is a modified JPanel that can render the data given by the simulation. The BasicPlanet also implements a DisplayAdapter that implements the method `update()`. The simulation internally will call this update method.

The BasicPlanet also encapsulates TestWorld, a world test object used for writing unit tests and for other various testing purposes. The default constructor for TestWorld builds a world with 256x256 cells.

The TestWorld object extends the abstract object Planet and there are a few bits of code needed to get a world started. Planet encapsulates a PlanetSurface. The PlanetSurface extends from a SurfaceMap which is also a thread that posts updates on the time scales and the age of the planet as well as calling that update method given by the DisplayAdapter.
The SurfaceMap encapsulates a Map of cells and other various methods for accessing this map. The map is a ConcurrentHashMap used for multithreading. The simulation can be setup to have multiple threads working on the surface at the same time, therefore the simulation can also be setup to have a high resolution surface, possibly 2048x2048, by creating multiple SurfaceThreads that act on a section of the map, this can just be specified by the Planet constructor. There are collisions of shared resources but it is still limited to only the edges of each section. To read more about the simulation and multithreading [read this page](https://github.com/redferret/planet/wiki/Threads).

##### Inheritance

The base for a planet is the SurfaceMap. Inside the map is a hashmap that is concurrent, `ConcurrentHashMap`, which is a favorable data structure for concurrency. Inside the map is a high level abstraction called a PlanetCell. This object extends ( -> ) as follows:

PlanetCell -> AtmoCell -> BioCell -> HydroCell -> GeoCell -> Mantel -> Cell

There is a similar layout for the SurfaceMap.

PlanetSurface -> Atmosphere -> Biosphere -> Hydrosphere -> Geosphere -> Surface -> SurfaceMap

The idea of this type of inheritance is to make the connection between all the systems on the planet. The HydroCell is a GeoCell but in a sense that the HydroCell extends the GeoCell and can act on the Geosphere.
The Hydrosphere and Geosphere are just classes that get instantiated and encapsulate code that works on the surface in their own way. The Geosphere contains code that does geological things like sediment deposition, volcanoes, plate tectonics etc.

This hierarchy is mostly useful to organize code. If all these abstractions were in one file, like Cell, or Surface, then these files would be _huge_.

But this raises concerns about design with implementation inheritance rather than the better practices of interface inheritance. Interface inheritance makes sense and can be a much better design pattern than implementation inheritance because of the tight coupling issue that can be created but this simulation at it's core has tightly coupled systems. The design is to make each inheritance as loosely coupled as possible while still using implementation inheritance patterns to keep the code organized and small in each file.
 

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

### Design of engine
The Planet Engine is a simple data structure called a ```SurfaceMap``` that wraps a Map data structure instantiated as a ConcurrentHashMap for multithreaded capabilities. The SurfaceMap is itself a TaskRunner that can run it's own set of tasks and contains a set of SurfaceThreads that work on the Map. Contained in a Map is a Cell that is very generic and contains only an X and Y coordinate to make it's place on the map. Although the hash map being used is mapped with an Integer index. This index maps to an X and Y value and visa versa using the equations i = x + (w * y), x = i % w, and y = i / w where w is the width of both sides of the map. 

The BioCell is a more complex cell because it contains a simplified SurfaceMap<BioNode>. Each map is small and only contains 9 cells but this expands the surface 3 times for greater resolution.


### Framework
A SurfaceMap contains threads and each thread has a set of Tasks to perform. Each task is wrapped as an inner-member class, usually private, to work on the surface. Each task is assigned a thread when the task is added and/or produced by a factory. 
Each task that is added to a TaskManager the ```construct()``` method is invoked. Constructors for tasks are ok to use but in some cases the constructor of a task may not work especially if you are using CompoundTasks