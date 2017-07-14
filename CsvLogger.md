The [`CsvLogger`](https://github.com/FRC-Team-955/Team955RobotLib/blob/master/src/util/logging/CsvLogger.java) class is used for logging data periodically. This is helpful for creating graphs of data where one axis is time. When you register data to be logged, it will be logged periodically everytime that the `logData()` method is called. It uses `MethodHandles` so that you give it a method, and it will periodically log the return value of that method. This is helpful because you can register a method in `robotInit()` and forget about it, and it will be logged periodically while the `CsvLogger` loop is running. 

# Viewing Log Files

The log files are just in a standard csv format, so you can view them in any program that can accept that, such as excel or google sheets. We have also put together a program specifically for viewing our log files, which can be found [here](https://github.com/FRC-Team-955/CsvDataViewer)

# Initialize Logger

There is no need to call the `init()` method, as it is automatically called when the Loop is started. What you do need to initialize the logger however is add logging fields. You can do this in `robotInit()` by specifying the methods that you want to log. You should log the time as the first row to make interpretation easy.

```Java
CsvLogger.addLoggingFieldDouble("TIME", "sec", "getFPGATimestamp", Timer.class);
CsvLogger.addLoggingFieldDouble("Match_Time", "sec", "getMatchTime", ds);
CsvLogger.addLoggingFieldDouble("PDP_Voltage", "V", "getVoltage", pdp);
CsvLogger.addLoggingFieldBoolean("DriverStation_Attached", "bit", "isDSAttached", ds);
```

This logs `Timer.getFPGATimestamp()` to the first row, with the name TIME and units as sec. You can log both static and non-static methods, but have to pass either the .class or an instance of the class.

# Starting and Stopping the Logger

The Logger already has Loop functionality built in, so all you need to do to use it is initialize it as seen above, and then start the logger looper during auto and teleop.

```Java
Looper logLooper = new Looper(new LoopConfig());

@Override
public void robotInit() {
    logLooper.register(CsvLogger.getLoop());
}

@Override
public void teleopInit() {
    try {
        logLooper.start();
    } catch (Exception e) {
        System.out.println(e.getMessage());
    }
}
```

And to close the file all you need to do is stop the looper.

```Java
@Override
public void disabledInit() {
    logLooper.stop();
}
```