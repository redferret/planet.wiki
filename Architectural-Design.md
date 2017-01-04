### Framework
The simulation is built on the SurfaceMap which wraps several key elements, the Map<Integer, AtomicData<Cell>> and an ExecutorService which creates a pool of threads that will work on the Map.

A Surface extends the SurfaceMap to organize a low-level abstraction of the planet's surface. A Surface extension would be the Geosphere, Hydrosphere, etc. Inside of these extensions are task factories that will wrap an extended class called *Task where * is the name of the task. A simple example is shown below.

Inside the Geosphere:
```Java
private class GeologicalUpdateFactory implements TaskFactory {

    @Override
    public Task buildTask() {
        return new GeologicalUpdate(Geosphere.this);
    }

    private class GeologicalUpdate extends GeologicalUpdateTask {

        private Delay geologicDelay;

        public GeologicalUpdate(Geosphere geosphere) {
            super(geosphere);
        }

        public void construct() {
            geologicDelay = new Delay(250);
        }

        @Override
        public void perform(int x, int y) {
            PlanetCell cell = waitForCellAt(x, y);
            updateGeology(cell);
            release(cell);
        }

        @Override
        public boolean check() {
            return geologicDelay.check();
        }

        @Override
        public void before() {
        }

        @Override
        public void after() {
        }
    }
}
```

The actual Task, GeologicalUpdateTask, is another file to help keep code short and readable. 

```Java
public abstract class GeologicalUpdateTask extends Task {

    private Geosphere geosphereRef;
    
    public GeologicalUpdateTask(Geosphere geosphere) {
        geosphereRef = geosphere;
    }
    
    public void updateGeology(PlanetCell cell) {

        // Update the geosphere
        if (instance().isTimeScale(Geological)) {
            cell.cool(1);
        } else if (!instance().isTimeScale(None)) {
            if (checkForGeologicalUpdate()) {
                cell.cool(1);
                cell.updateHeight();
                timeStamp();
            }
        } else {
            cell.updateHeight();
        }
    }

    private void timeStamp() {
        long curPlanetAge = planetAge.get();
        geosphereRef.setAgeStamp(curPlanetAge);
    }

    public boolean checkForGeologicalUpdate() {
        long curPlanetAge = planetAge.get();
        long diff = (curPlanetAge - geosphereRef.getAgeStamp());
        return diff > GEOUPDATE;
    }
}
```

The actual code for the task is in this class (above). The code is rather short but it helps, as mentioned, keep the code short. 
What is happening here? The Geosphere, which is the Surface, wraps factories or basic tasks that will be generated when the constructor of the Geosphere is invoked. The factories will produce unique instances for each thread if each task hold some kind of resource that should be used by only one thread, such as Delay objects. 

When the task is performed the high level class ```GeosphereUpdate``` will grab a resource from the Surface, or the Geosphere in this case, and send it to the ```GeosphereUpdateTask``` where the actual work is performed.

This is the required structure for the simulation. Very simple tasks may not need a separate file but it won't hurt to follow the required layout for the framework for each Surface extension.


Factories are named *Factory, the resources they produce are *Resource which extend a *Task. (* = the name of the task.
For instance * = "Evaporate"... EvaporateTask -> EvaporateResource -> EvaporateFactory
