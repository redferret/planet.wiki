#### Configuration
The planet doesn't need much configuration. By default, when a new Planet is created there is no rock on the surface and there is no time scale.

Looking at the BasicJView constructor you can see that the planet is configured slightly

```Java
testWorld.setTimescale(TimeScale.Geological);
testWorld.getSurface().addToSurface(Layer.BASALT, 10000);
        
testWorld.play();
// Example of changing the render speed and planet age update
testWorld.getSurface().setDelay(500);
```

The update to the surface set on the last line doesn't change the actual thread delay that works on the surface, this is just changing the update to the display and the planet's age.

The timescale is set to Geological and we simply ass 10000 kg of basalt across to get a small crust formed.

To change the internal thread speed, that ultimately updates the surface, is accessed using the following line
```Java
testWorld.getSurface().setThreadsDelay(delay);
```
This will cause all the threads to be set to the given delay in milliseconds.

The final piece that can be changed while the simulation is active is the display settings.
```Java
Planet.self().getSurface().displaySetting
testWorld.getSurface().displaySetting
```
The two lines above are equivalent, but keep in mind each new instantiation of the Planet class will reference the newest instance of the object using `Planet.self()`. 

`Planet.self()` is a quick reference to your planet without having to store a reference in all your classes.