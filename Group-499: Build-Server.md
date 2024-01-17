# Build Server user guide 

This wiki provides additional information on the usage of the build server. 

To make the compilation process more efficient, we set up a build server. By utilizing this server, we were able to speed up the compilation process significantly. The server runs in the background. Anyone with access can observe the server, compile, contribute ideas and make modifications.

The build server runs the exact same development environment as the developers. The user can log into the build server using an SSH connection. 
Using the 'screen' application, users can work simultaneously in the same terminal instance. Additionally, when disconnecting from the server the terminal instance remains intact. 
Once connected, the server functions the same as the local development environment.

## Build server connection 

Build server connection

1. Create an SSH key if you don’t have one already (GitHub)
2. Retrieve SSH key  
```cat ~/.ssh/<ssh_key>.pub```
3. Add the SSH key to the build server in the ```~/.ssh/authorized_keys``` file.
4. The user is now able to join the server using the command below (password: sfos):  
```ssh -p 2222 sfos@204.168.189.183```
5. To work on the build server the application GNU screen is used. 
- Command to create new screen: ```screen -S “name”```
- Command to join an existing screen:  ```screen –x “name”```

6. The user is now able to use the build server as a development environment.To leave the screen use the following command:  ``` Ctrl + A ; D```. 
7. To disconnect from the server use the following command:
```exit```


## Manual creation of a new build environment
First and foremost the user needs to determine the Sailfish OS version to build. This guide was written for Sailfish OS version 4.5.0.24. (For more information about changing the OS version see [Installation guide](https://github.com/SailfishOS-for-the-fairphone-4/getting_started))

1. Connect to the build server.
2. Remove existing files to start a clean build.  
    a. Remove the ‘/srv’ folder:  
    ```sudo chattr –i /srv/sailfishos/sdks/sfossdk/var/log/lastlog ```  
    ```sudo rm –rf /srv```
   
    b. Remove remaining files in the home directory(~):  
    ```rm –rf hadk .hadk.env bin .mersdkubu.profile .scratchbox2 .mb2```
3. Follow the steps in the getting started guide.
4. When errors occur  consult the chapter ‘Troubleshooting’ in this guide.

## Rebuilding after changes

Once the build environment is installed on the build server and the user wants to create a new Sailfish OS image, the images can be rebuild using the following steps. 

1. Follow the ‘installation guide’ from the chapter ‘Building Boot and Recovery Image’ and onward. 
2. Skip the following steps:  
    a. In the chapter ‘Install SDK-targets and SDK-tooling’ the sdk-assistant commands can be skipped. Only run these commands when explicitly updating the sdk-assistant.   
    b. In the section ‘Cloning the Standard Configurations’ the git clones already exist, they don’t need to be cloned again.   
    c. In the section ‘Building the Middleware Packages’ the git clones can be skipped. When changes are made the build commands need to be ran. 
3. After running ‘Package Sailfish OS, there are new images available. The terminal shows the paths to the output files. 

## Troubleshooting

When building the image and setting up the build environment, several problems can occur. These errors are often caused by syntax errors or incorrect configurations. In the section below, the errors we occurred are described including the solutions found to solve the problem. 

### Problems with SFOSSDK

Using the SFOSSDK (Sailfish SDK) environment the following errors can occur. 
1. Double ‘Sailfish SDK’ text in SFOSSDK environment.  
    a. This problem causes other errors further down the line. The error can be solved by looking at the .bashrc in the home directory. The end of this file contains a section of duplicated code. It occurs when running the start of the installation guide multiple times. Remove the duplicate code to solve this problem. 

### Problems with ubu-chroot

The following problems can occur when chrooting to the HADK environment.

1. Missing ubu-chroot.  
    a. When the terminal displays the message ‘missing ubu-chroot’, the command ‘install tools’ needs to be ran first. This is the following command: ```zypper install <packages>```
2. (…) is likely not an android environment.  
    a. This occurs when ubu-chroot doesn’t run in the Sailfish SDK environment. Change the environment first using the command ```sfossk```. Afterwards the ubu-chroot command can be used. 

### Not found files/executables

When trying to build an image it often happens that certain files or directories aren’t found. 

1. $HOME/.profile does not exist  
    a. When running the ‘install-tools’ section this error will likely show up. If the file doesn’t exist it’s not necessary to source this file. The error can be ignored. All the necessities are in the .bashrc.
2. Repo: command not found   
    a. When running the ```repo``` command in the ‘syncing the android base’ paragraph, the error can occur that the repo isn’t found. This error occurs because the application is downloaded to the ~/bin folder. This folder is based in the home directory. This directory isn’t included in the PATH by default. The folder needs to be added manually using the following command:  
        ```export PATH=~/bin:$PATH```


### Problems packaging the fingerprint deamon

When packaging the fingerprint deamon, an error can occur when running the build-packages command. The issue van be solved by simply continuing to build SailfishOS. The initial build will fail, because one of the dependencies for the fingerprint deamon is still missing. Continuing the build will result in the building of the necessary dependencies. Run the build again, and the finger print deamon should now be installed successfully. 

### File conflicts

The final step ‘Packaging Sailfish OS’ can result in conflicts. This error occurs because the specific Fairphone configurations can clash with the generic configurations. The generic configurations can be removed. 
1. For ofono-configs-binder  
``` $ SFOSSDK ```  
```sb2 -t $VENDOR-$DEVICE-$PORT_ARCH -R -msdk-install zypper remove ofono-configs-binder```
2. For bluez5-configs-mer  
``` $ SFOSSDK ```  
``` sb2 -t $VENDOR-$DEVICE-$PORT_ARCH -R -msdk-install zypper remove bluez5-configs-mer```


