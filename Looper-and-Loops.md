We use the [`Looper`](https://github.com/FRC-Team-955/Team955RobotLib/blob/master/src/util/loops/Looper.java) class to run each [`Loop`](https://github.com/FRC-Team-955/Team955RobotLib/blob/master/src/util/loops/Loop.java) in a separate thread at a rate that we specify in our [`LoopConfig`](https://github.com/FRC-Team-955/Team955RobotLib/blob/master/src/config/LoopConfigDefault.java). We do this because the roboRIO's main thread is only run everytime that it receives a packet from the driver station, which is roughly 20hz, but an incosistent amount of time. Having a much faster more consistent loop allows us to have more control over our subsystems. 

# Setting up a Loop 

You want to create a loop object within the class that you want to loop code for. Some of the main classes already have this implemented, such as Drive and `CsvLogger`. Implementing loops on your own classes is very simple. Just create a new Loop object and initialize it. Because Loop is an interface, you are going to have to implement its three methods - `onStart()`, `onLoop()`, and `onStop()`. `onStart()` is run once when the loop is started by the `Looper`, `onLoop()` is run periodically, and `onStop()` is run when the `Looper` stops the loop. You should also implement a `getLoop()` method so that you can get the loop when adding it to the `Looper`.

```Java
/**
 * Main loop that will log data periodically when running
 */
private final Loop loop = new Loop() {

    @Override
    public void onStart() {
        
    }

    @Override
    public void onLoop() {
        
    }

    @Override
    public void onStop() {
        
    }
};

/**
 * Use for starting loop through Looper class
 * @return main control loop
 */
public static Loop getLoop () {
    return loop;
}
```

# Using the Looper

It is recommended that you use multiple `Loopers`, and split up loops between them based on performance hit and probability to crash. We recommend to put `CsvLogger` and `VisionSocket` each in their own `Looper` respectively, as if either crashes they won't affect any other functions, and both are highly demanding.

```Java
Looper looper = new Looper(new LoopConfig());
```

This creates a new `Looper` from your `LoopConfig`, but it isn't running and doesn't have any loops associated with it to run. This is where the `getLoop()` method comes in.

```Java
/**
 * This function is run when the robot is first started up and should be
 * used for any initialization code.
 */
@Override
public void robotInit() {
    looper.register(drive.getLoop());
}
```

You want to register all Loops that you want to run to their `Looper` in the `robotInit()` method. These Loops will be tied to their `Looper` for the duration that the robot is powered on, even when it is enabled and disabled. Now you need to start the loops.

```Java
@Override
public void teleopInit() {
    try {
        // Start subsystem loop
        looper.start();
        
    } catch (Exception e) {
        System.out.println(e.getMessage());
    }
}
```

Make sure that you start the `Looper` inside a try catch block as they can throw exceptions. You should start the loopers in any of the op mode init functions, such as `teleopInit()`, `autonomousInit()`, and `testInit()`. You also need to make sure to stop the loops when the robot is disabled. You can do this in `disabledInit()`.

```Java
@Override
public void disabledInit() {
    looper.stop();
}
```










