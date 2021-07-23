  **The store runs on java, make sure you have Java Runtime Environment (JRE) first.** Any version 8+ 
(also called 1.8+) should be convenient.
 
### Windows
In Releases, download the latest isntallation `.exe` file - it is an installer that will install the store for you: follow the instructions.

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


## In the future:
### Windows
Simply download and run the Windows installer. If Windows try to prevent you from running the installer, it is because we are no verified distributor. Just search for 'more' or 'advanced' options and run it anyway.

Note: you need two things installed first:
- Java JDK 11.0.2+. The installer will try to install java manually if missing (or not in your PATH). You can download java manually also from [here](https://bell-sw.com/pages/downloads/#/java-16-current).
- Optional (recommended): [GnuPG](https://gnupg.org/). This is not a standard part of windows. It is not necessary for JCAppStore to work, but it will make things more secure for you.


### Linux
Simply download and run the Linux installer (`.run` file). You will probably have to allow execution of that file: you can either
- right click and select `Properties`, there under permissions allow execution, or 
- run `chmod 755 [installer file name]` in terminal

Note: you need two things installed first:
- Java JDK 11.0.2+. Linux installer is an exception, java will not be automatically installed if missing. You can install java easily using terminal, for example: `sudo apt install openjdk-11-jdk` (do not install `jre` versions, but `jdk` ones).
- A smart card driver `opensc`. This is not required by the installation process, but the smart card detection cannot work (and the application will tell you itself). For example `sudo apt-get install -y opensc`.

In case a desktop shortcut was not created and instead, you see a text file `JCAppStore.desktop`, simply allow execution as described above and if it does not work, then perform right-click and select `Allow Launching`.

### MacOS


### FAQ
**No smart card service enabled**
- Windows: try to insert your card first. The service is not running because it is not required. If it does not work, there are plenty of tutorials on how to [enable smart card services](https://www.youtube.com/watch?v=dBt5bIV7Ziw&ab_channel=Win10User).
- Other platforms: Install a smart card driver such as `opensc`.


