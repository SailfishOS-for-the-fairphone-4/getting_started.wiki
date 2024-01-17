
# Handover wiki page 449: Creating a functional Sailfish OS port for the Fairphone 4

## Project overview

This wiki page serves as an introduction for future development teams that want to get started working on the HU Fairphone project. In this wiki page you will find an overview of where the project stands and what still needs to be done to finish the implementation of the Sailfish OS port for the Fairphone 4. 

On this page you will find an overview of the project components as well references to more detailed information regarding the component. 

### Project description 
To create an alternative to the dominant mobile operating systems, Android and Apple's iOS, Hogeschool Utrecht initiated an innovation project. This project integrates the Fairphone, emphasizing ethical production, durability, and a commitment to reducing social and environmental impacts in the electronics industry. Incorporating it with Sailfish OS, renowned for its privacy-centric approach and open-source nature.

The goal of this project is to create a fully functional port of Sailfish OS for the Fairphone 4. Over the course of one year, there were two different teams working on this. The first team set up the infrastructure necessary to build an image of Sailfish OS for the Fairphone 4. With this they managed to build an image and flash this onto the Fairphone 4. The basic functionality like Wi-Fi, fingerprint scan, camera and making phone calls were also implemented. The goal for the second team was to expand upon this and make more functionalities available.

The figure blow provides a rough overview of the current state of the project. 

![Progress overview](files/chartFairPhone.png)

## Finished

### Installation build environment 

To build Sailfish OS the user needs to install the build environment first using the following guide: [Installation guide](https://github.com/SailfishOS-for-the-fairphone-4/getting_started). This guide contains a set by step overview of the installation of the build environment. Additional information regarding errors and troubleshooting can be found here: [SailfishOS HADK - Fairphone 4](./Groep-499%3A-Sailfish-OS-HADK-For-The-Fairphone-4) & [Build Server](files/Buildserver%20user%20guide.pdf).

The image resulting from the completed build contains the conditions noted in the table above.

### Build Server

For building and compiling we used a build server. Details on usage and additional information van be found in the following wiki: [Build Server](./Group-499%3A-Build-Server).

## In progress

### Build Server

For building and compiling we used a build server. Details on usage and additional information van be found in the following wiki: [Build Server](./Group-499%3A-Build-Server).

### Docker 

To make the installation environment we decided to implement the environment in a Docker container. The setup and current state can be found here: [Docker/Podman](./Group-499%3A-Podman). This wiki page includes a description of choices, errors and fixes we implemented/tried to implement.

### Waydroid

Our initial idea for getting Android apps to work on SailfishOS was an application called "Waydroid". Our progress and problems regarding the implementation of Waydroid can be found in the following wiki: [Waydroid](./Group-499%3A-Waydroid).

### Audio

Somewhere along the line during the development the audio stopped working. To fix this issue we tried a couple things. The current state and our view on the issue van ben found here: [Audio](./Group-499%3A-Audio).

## Additional references

When the information above doesn't provide enough insight and further questions surface. We would like to reference to the following wiki. This wiki is a fork of the installation guide and provides a more detailed explanation of the different steps of the installation process: [SailfishOS HADK - Fairphone 4](./Groep-499%3A-Sailfish-OS-HADK-For-The-Fairphone-4).

To further elaborate on the choices we made during the semester our accountability documents can provide further insight.

- [Remy de Bruijn](files/groep-499/Verantwoordingsdocument_v4_Remy_de_Bruijn.pdf)
- [Rinske Heeren](files/groep-499/VerantwoordingsdocumentRinskeHeerenV4.0.pdf)
- [Joshua Veens](files/groep-499/Verantwoordings_Document_-_Joshua_Veens.pdf)
- [Vincent van Setten](files/groep-499/Verantwoordingsdocument_-_Vincent_van_Setten_-_Definitief.pdf)
- [Franky Yang](files/groep-499/Verantwoordingsdocument_Franky.pdf)



## Contact information
If additional information is required please feel free to contact one of us.

| Student     | Discord     | Mail                   | Nummer        |
|-------------|-------------|------------------------|---------------|
| Remy de Bruijn |@internetmedley | remy.debruijn@student.hu.nl |+31648375545|
| Rinske Heeren | @rinskinator | rinske.heeren@student.hu.nl |+31657129480|
| Joshua Veens | @josjuwa|joshua.veens@student.hu.nl |+31642844970|
| Vincent van Setten | @.vvamp | vincent.vansetten@student.hu.nl|+31644945378|
| Kalong Franky Yang | @Kalong#2220 | franky.yang@student.hu.nl |+31619488980 |

