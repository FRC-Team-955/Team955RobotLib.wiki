When you get a new roboRIO or need to update its firmware, you first need to flash it, then install java to it. 

# Flashing Firmware

When flashing the roboRIO, make sure to use a USB cable. __DO NOT flash over ethernet__. To flash the roboRIO, you want to use the flashing tool. It can be found here
```
C:\Program Files (x86)\National Instruments\LabVIEW 2016\project\roboRIO Tool\roboRIO_ImagingTool.exe
```
![roboRIO imaging tool](https://s3.amazonaws.com/screensteps_live/image_assets/assets/000/309/344/original/100f607b-46e5-44e4-ac94-68793345f595.png?1484677915)

1. Make sure the roboRIO is selected in the top left pane
2. Enter your team number in the box in the top right
3. Make sure the Disable RT Startup App box is unchecked in the bottom right
4. Check the box to Format Target and select the latest image version in the box.
5. Click Reformat to begin the imaging process.

After flashing the roboRio, make sure to reboot or click the reset button before moving on to the next step

# Installing Java

FIRST also provides a tool for installing Java on the roboRIO, which can be found at 
```
C:\Users\USER\wpilib\tools\java-installer.jar
```
Run the tool and follow the instructions to download java and install to the roboRIO. After you have finished installing the JRE, you are free to download code to the robot and run it.

# Additional Links
- [Flashing the roboRIO](https://wpilib.screenstepslive.com/s/4485/m/13503/l/144984-imaging-your-roborio)
- [Installing Java for the roboRIO](https://wpilib.screenstepslive.com/s/4485/m/13503/l/599747-installing-java-8-on-the-roborio-using-the-frc-roborio-java-installer-java-only)
- [FRC 2168 roboRIO beta testing](http://khengineering.github.io/RoboRio/faq/java/)