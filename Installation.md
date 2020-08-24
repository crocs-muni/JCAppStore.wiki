  **The store runs on java, make sure you have Java Runtime Environment (JRE) first.** Any version 8+ 
(also called 1.8+) should be convenient.
 
### Windows
In Releases, download the latest windows zip file. Extract contents of the zip and open it. Inside, double click 
JCAppStore-[version]-win.jar file - it is an installer that will install the store for you: follow the instructions.

You should be able to run the installer by double-clicking; if it asks for the software to run the .jar with, select JRE
from `C:\Program Files\Java\jre_[version]\bin\java.exe`.

>
>  Note: if you are unable to run the .jar file, use command line: `java -jar FileToRun.jar` instead. We are working on delivering the .exe versions, these are going to be introduced in the next release v1.2 in September 2020.
>

### Unix/Linux
For ubuntu/debian, a `.deb` package is available. Just install the package and run the application twice: for the first time using `root`:
```
$ sudo jcapp
```
The store has to change access rights for the JCAppStore sources folder. We are unable to do it when installing as we can't 
get the user name we should change the rights to. All necessary setup is done and the shell exits. Now run jcappstore again: `jcapp`

> 
> We use a command line from time to time. You need to have `bash` installed so that the store can run `PGP`, `JCAlgTest` and other software. We
> are going to work on this a little to make JCAppStore more portable in the future.
>

##### Universal UNIX
1. Download the tar ball for unix from the latest release and extract it.
2. Decide on where to put the application data. We recommed to choose folder such as: **/usr/share/java**
3. Inside your selected folder, create another folder called **JCAppStore** and move here all files from the package except launcher.sh file.
4. Modify **launcher.sh** file: set `DIR=path_to_the_sources`. For example: `DIR=/usr/share/java/JCAppStore`
5. Put the launcher script anywhere you like and launch the app with it. You can put it inside `/usr/bin` folder so that it is 
visible from anywhere and rename it conveniently (**jcapp**, for example). You may have to set executable rights to the launcher as follows: 
**chmod u+x launcher.sh**. It is up to you where the script is located and how the application will be launched. 
All you need to do is execute the shell script.

##### Apple OS-x
Apple is also a UNIX system. Use the guide above.

Advanced:
We are going to introduce Apple-specific .tar distribution (some GUI features), but now we are unable to build it because
we have no access to a mac computer. You can build yours version: in the `AppletStore` class, uncomment the applet-specific
lines and build the application.