### Timing Tasks
Each task represents something that needs to be done to the surface. When you setup your Surface you need to specify how much time in milliseconds must be delayed between each simulation frame. You can do 1 millisecond, which is a good number because from there you can time each task easier.

#### The Delay object
The Delay object is used to delay a task for a given number of simulation frames.
Examine the code snippet below:
```Java
private class GeologicalUpdateFactory implements TaskFactory {

    @Override
    public Task buildTask() {
        return new GeologicalUpdate();
    }

    private class GeologicalUpdate implements Task {

        private Delay geologicDelay;

        public GeologicalUpdate() {
            geologicDelay = new Delay(15);
        }

        @Override
        public void perform(int x, int y) {
            updateGeology(x, y);
        }

        @Override
        public boolean check() {
            return geologicDelay.check();
        }
    }
}
```
The ```geologicDelay``` is set up to delay until the 15th frame then it will reset and count again. The reason why you may want each simulation frame to be delayed at 1 millisecond is because each task that has a delay will actually wait to run based on this speed. If we did wait 1 millisecond for each frame on a thread then the above task will be expected to run every 15 milliseconds. If we slow down the simulation to wait 10 milliseconds then the above task will be expected to run every 150 milliseconds.



