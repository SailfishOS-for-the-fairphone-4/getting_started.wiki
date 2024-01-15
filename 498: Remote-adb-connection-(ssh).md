# Debugging with adb on the buildserver

Using adb on the buildserver can speed up debugging, installing rpm packages and other adb functions.
This wiki page is inspired by this [webpage](https://www.waynepiekarski.net/blog/2015/11/android-remote-adb.htm).

# Installing adb
Install adb from [android platform tools](https://developer.android.com/tools/releases/platform-tools). On windows make sure the folder containing adb.exe is added to the system environment variables. If the adb command runs from the command line the install is successful. 

Make sure the local and remote version match.

```Shell
adb --version
Android Debug Bridge version 1.0.41
Version 34.0.4-10411341
Installed as $ENV_PATH\platform-tools\adb.exe
Running on Windows 10.0.19045
```

# Setting up SSH bridge (OpenSSH)
The following section has been tested with OpenSSH (OpenSSH_for_Windows_8.1p1 & OpenSSH_8.9p1), other ssh versions might work but require different command switches.

Before opening the bridge, kill all running adb servers.

on remote and local run
```Shell
adb kill-server
```
on local shell run
```Shell
adb devices
```
This has restarted the adb server on the local host.

To start the ssh bridge run the following command, replace the following
* remote.host -> ssh remote adress
* username -> ssh username to use for login
* id_rsa_keyfile -> ssh keyfile on local machine
* sshportnumber -> ssh service remote port
```Shell
ssh -R 5037:127.0.0.1:5037 remote.host -l username -i .\id_rsa_keyfile -p sshportnumber -v
```

If the local or remote adb server is not running on the default port replace 5037 by the correct port. IF you want to instead connect a remote phone connected on the build server use the -L switch instead of -R. [(OpenSSH man page)](https://www.openssh.com/manual.html)

# Using the bridge
Use adb as if the device is connected locally.

For example using logcat to view log messages live from the connected phone.

On remote execute the following command:
```Shell
adb logcat -b all -v color -d
#or to view live log values
adb shell logcat 
```
[Logcat info](https://developer.android.com/tools/logcat)

# Getting root permision with adb shell
If you want to get root permision with adb shell to excecute commands that need elevated permission use the following command:

make sure to exit from the shell first

```Shell
adb root
adb shell
```