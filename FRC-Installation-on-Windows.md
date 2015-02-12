After installing the FRC Update Suite as well as the FRC Eclipse plugin, there is still a build error because Eclipse cannot find g++ in the PATH variable. Fix is as follows:

From Eclipse, Window > Preferences > C/C++ > Build > Environment  
Ensure "Append variables to native environment" is selected.  
Click "Add..."  
In the Name: field, enter PATH  
In the Value: field, enter C:\frc\bin  
Click "OK"  
Click "Apply"  
Click "OK" to exit the Preferences dialog.  

When building, you are going to encounter a warning about "missing libstdc++.so.6." This can be safely ignored as per [this link](https://wpilib.screenstepslive.com/s/4485/m/13810/l/145320-building-and-downloading-a-robot-project-to-the-roborio#BuildConsole).