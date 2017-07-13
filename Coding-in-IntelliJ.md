# How to Write code in IntelliJ
- Create a new directory to be the "top level" of your IntelliJ project. I call mine `~/team955/robot`
- Check out this repo into that directory:
```
~ $ cd ~/team955/robot/
~/team955/robot $ git clone https://github.com/FRC-Team-955/Team955RobotLib.git
~/team955/robot $ ls
Team955RobotLib
```
- In IntelliJ, create a new empty project (not a java project, just an empty project) at your "top level". This Should create a `.idea` folder if you did it in the right spot
```
# after making the project:
~/team955/robot $ ls -a
.  ..  .idea  Team955RobotLib
```
- In intelliJ, you should be in the "project settings" window. Create a new module from existing sources on the `Team955RobotLib` folder, IntelliJ should pick up `src/` as the content root.
- In the project settings window, add a new Java library for wpilib. Select all the jars in `~/wpilib/java/current/libs/`. It'll give it a wonky name like "networktables", but that doesn't matter. Choose to include it in the `Team955RobotLib` project.
- In project settings, under the "project section" set your JDK to Java 1.8
- You can now write code with auto-complete in IntelliJ, but not build/deploy
- In IntelliJ, in the "ant build" pane, add `Team955RobotLib/build.xml`. To deploy code to the robot, double click `athena-project-build.build`