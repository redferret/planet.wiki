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