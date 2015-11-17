
***
This is an example which shows how to compile project sources.

In **win** you need to do next steps:
1. Create ../EV3USBConnect/src folder and clone this repository in it.
2. Compile sources (an example of the ms visual studio compiler and jdk 1.8  x64)
cl -LD "EV3USBConnect.cpp" -LD "hid.cpp" -Fe"..\..\build\classes\cpp\EV3USBConnect.dll" -I"C:\ProgramFiles\Java\jdk1.8.0_25\include\win32" -I"C:\Program Files\Java\jdk1.8.0_25\include" /link "setupapi.lib"
3. add EV3USBConnect.jar file in your project and load dll with native code like this: 
public class YourClassImplementation {
    static {
        System.load("..\\EV3USBConnect\\build\\classes\\cpp\\EV3USBConnect.dll");
    }
}
***
