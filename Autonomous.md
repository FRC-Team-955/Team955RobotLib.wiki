For auto mode, we use a collection of `Actions` to create an `AutoMode`, which is then executed by the `AutoModeExecutor`. Doing it this way provides a few benefits. It makes it very easy to add new auto modes. You should have all the actions you need, and you can just piece them together quickly in a new class that extends `AutoModeBase`, then pass that to the `AutoModeExecutor`. Also, the `AutoModeExecutor` runs all of the code in a separate thread, so it isn't susceptible to the heartbeat that the main thread is. 

# Actions

To create a new actions, all you need to do is make a new class that implements the `Action` interface

```java
public class TimedMoveAction implements Action {
```

Actions are made up of 4 methods
- `isFinished()` - run each loop, and exits the action and moves on if it returns true
- `start()` - run the first time the action is started. Use for initialization
- `update()` - run each loop
- `done()` - run when the `isFinished()` returns true before moving onto next action

You can use a constructor to pass in any information that you may need, such as distance or time.

# AutoMode

To create a mode, just create a new class that extends the `AutoModeBase` class

```Java
public class DoNothingMode extends AutoModeBase {
```

The `AutoModeBase` only has one abstract method that you need to implement, `routine()`. To add an action, just pass in a new instance of the action to the `runAction(Action action)` method. Because each action runs its code in a while loop, you can just list each action one after another, and it will only move on to the next one when the current one exits its while loop, which only happens when `isFinished()` returns true.

```Java
@Override
protected void routine() throws AutoModeEndedException {
	runAction(new FollowPathAction(MiddleGearDefaultPath.leftPath, MiddleGearDefaultPath.rightPath));
	runAction(new DropGearAction());
	runAction(new TimedMoveAction(.3, .3, 1));
}
```

# AutoModeExecutor

To run the `AutoMode`, all you need to do is create a new `AutoModeExecutor` in the `Robot.java`, pass it a new instance of a `AutoMode` through the `setMode(AutoModeBase mode)` method, and then call the `start()` method inside `AutonomousInit()` method. This will spawn a new thread which execute auto. If you want to end it prematurely, you can run the `stop()` method, but you do not need to run any code within the `AutonomousPeriodic()` method to run auto.

```Java
autoModeExecutor.setMode(new DoNothingMode());
autoModeExecutor.start();
```

We recommend that you make sure that the executor is stopped when the robot is disable in `disabledInit()`

```Java
if (autoModeExecutor != null) {
	autoModeExecutor.stop();
}
autoModeExecutor = null;
```