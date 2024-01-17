# Fairphone 4 Sailfish OS Docker Environment

The Docker repository environment is designed for Sailfish OS development on the Fairphone 4. This environment has been tailored to simplify the inclusion of custom software packages and streamline the creation of Sailfish OS images.

This Docker environment is based on the getting started guide available at [SailfishOS-for-the-fairphone-4/getting_started](https://github.com/SailfishOS-for-the-fairphone-4/getting_started).


## Prerequisites
### hardware
- ~200gb of storage
- Minimum of 4 gb RAM, preferably 16gb of RAM
### Software
- Docker engine (Podman)
    - for Windows refer to: https://github.com/containers/podman/blob/main/docs/tutorials/podman-for-windows.md (this guide will help setup a Podman machine (VM))
    - for Linux refer to: https://podman.io/docs/installation

## Directory Structure
The repository comprises six directories, each representing a different stage of building the Sailfish OS for Fairphone 4:
### 1. `Image1_SettingUpSDKs`
- **Purpose:** Sets up the foundational environment for Sailfish OS development on Fairphone 4.
- **Contents:**
  - `Dockerfile`: Defines instructions to set up a Linux (Ubuntu) environment and installs Linux commands which will be used throughout the build 
  - `SettingUpTheSDKs.sh`: Script executed when running the image. Handles setup and initial configurations for this stage, including:
    - Configuring environment variables for Sailfish OS development.
    - Fetching and setting up the Sailfish OS Platform SDK.
    - Setting up the Android build environment for Sailfish OS.
    - Installing necessary tools and dependencies.

### 2. `Image2_SourcingBuildingAndroidBase`
- **Purpose:** Performs actions related to sourcing, building, and syncing the Android base for the Fairphone 4 Sailfish OS development.
- **Contents:**
  - `Dockerfile`: Creates a new image based on the image from the previous stage where the SDK and build environment is set up and executes SourcingBuildingAndroidBase.sh when ran
  - `SourcingBuildingAndroidBase.sh`: This script handles the initial setup and synchronization of the Android base necessary for the Fairphone 4 Sailfish OS development within the Docker environment. This includes:
    - Configuration and setup for sourcing the Android base.
    - Initializing the Android repository and with specific branch `hybris-18.1`
    - Creating local manifests for the Fairphone 4 within the Android repository.
    - Syncing the Android base using the `repo sync` command, utilizing multiple cores for efficient synchronization.

### 3. `Image3_PackagingTheAndroidBase`
- **Purpose:**  Executes tasks related to patching and building the Android base for the Fairphone 4 Sailfish OS development.
- **Contents:**
  - `Dockerfile`: Creates a new image based on the image from the previous stage after syncing the android base and executes PackagingTheAndroidBase.sh when ran
  - `PackagingTheAndroidBase.sh`: This script handles the essential steps involved in patching and building the Android base required for the Fairphone 4 Sailfish OS.
    - Patching the Android base by applying necessary patches using `apply-patches.sh`.
    - Modifying specific files using `sed` command for adjustments.
    - Building boot and recovery images for Fairphone 4 using build commands within the Android root directory.

### 4. `Image4_ConfiguringBuildKernel`
- **Purpose:** Handles configuring the build kernel process for the Fairphone 4 Sailfish OS development.
- **Contents:**
  - `Dockerfile`: Creates a new image based on the image from the previous stage after patching the Android base and building the boot and recovery images and executes ConfiguringBuildKernel.sh when ran
  - `ConfiguringBuildKernel.sh`:This script manages the essential configurations necessary for the build kernel process required in the Fairphone 4 Sailfish OS.
    - Checks and verifies kernel configurations for the build using `mer_verify_kernel_config`.
    - Commits changes to the kernel flags within the Fairphone kernel repository.

### 5. `Image5_CloningStandardConfiguration`
- **Purpose:** Handles setting up the user configurations and creates Sailfish OS SDK assistants for specific versions.
- **Contents:**
  - `Dockerfile`: Creates a new image based on the image from the previous stage after configuring the build kernel for the Fairphone 4 and executes CloningStandardConfiguration.sh when ran
  - `CloningStandardConfiguration.sh`:This script serves the purpose of preparing the SDK environment, creating necessary user configurations, setting up required Sailfish OS SDK assistants (Target and tooling) and cloning essential configuration repositories for Fairphone 4 Sailfish OS development.
    - Sets up non-root user, password configuration for root and non-root users.
    - Creates Sailfish OS SDK assistants for specific versions using `sdk-assistant create`.
    - Clones standard configurations from repositories for Fairphone 4.

### 6. `Image6_BuldingMiddlewarePackages`
- **Purpose:** Sets up the Android dynamic partitions for the Fairphone 4.
- **Contents:**
  - `Dockerfile`: Creates a new image based on the image from the previous stage after cloning the standard configurations for building.
  - `BuildingMiddlewarePackages.sh`:This script is responsible for initiating the setup of the Android dynamic partitions for the Fairphone 4.
    - Configures the environment for Android dynamic partitions.
    - Clones the necessary repository for parsing Android dynamic partitions.
    - Builds packages and checks the list of available SDK targets using `sdk-assistant target list`.

## Usage
Developing Sailfish OS for Fairphone 4 involves implementing changes across various stages of the build process, particularly after syncing the Android base. Refer to the [SailfishOS-for-the-fairphone-4/getting_started](https://github.com/SailfishOS-for-the-fairphone-4/getting_started) guide to determine the stage where your modifications should be applied.

**Note:** When using Podman on Windows, ensure that the Podman Machine is operational. You can start the Podman Machine by selecting the "Run Podman" button within the Podman Desktop dashboard (provided the machine has been set up). Also the command in this document are written for Linux, in order to use them on windows copy and paste without `sudo`.

### Making Changes
**Note:** When modifications are made in a particular stage of the build process, it's essential to rebuild the subsequent stages images. This ensures that the changes are integrated into the final Sailfish OS image.

### Building a Docker Image
To construct a Docker image for a specific stage, navigate to the respective directory and execute the following command. Replace `<image_name>` with your preferred image name and `<tag>` with the desired tag (e.g., `image1sdk:1.0`):

```bash
sudo podman build --no-cache -t <image_name>:<tag> .
```

To check if the image has been build succesfully run:

```bash
sudo podman images -a
```


### Running the Docker Image
To execute the image and run the bash script defined in the `CMD` of the Dockerfile, use the following command:

```bash
sudo podman run --privileged=true -it <image_name>:<tag>
```

To check if the container has been created succesfully, run:

```bash
sudo podman ps -a
```

### Converting a Container to a New Docker Image
To apply modifications made by the bash script within the container to the subsequent stage, it's necessary to convert the container into a Docker image. Follow these steps:

1. Find the ID of the container you want to use as the base for the new image by running `sudo podman ps -a`.
2. Create a new Docker image using the command: `sudo podman commit <container ID>`
3. Check if the image has been created successfully with: `sudo podman images`
4. Name and tag the new image using the ID from above with: `sudo podman tag IMAGE_ID <image_name>:<tag>`
5. To save the image as a .tar file for storage, use: `sudo podman save -o "<image_name>.tar" image_name>:<tag>`

### What could be the issue?
While trying to implement the middleware packages in Docker, we kept stumbling upon permission issues.
This makes sense, as we run everything as the root user and in the root home folder `/root|`. We originally did this, because we needed super user permissions for a number of things during the installation process.
Eventually we had to run apps as non-root, so we made a new user called 'non-root'. This way, we could run processes as a non-root user. However, we still stumbled upon issues due to the non-root not having permissions to modify files or directories in the root's home folder. While we *could* change ownership for each of those directories, that proved to be quite the hassle. Thus, we decided to modify where the working directory for the entire installation environment from `/root` to `/sfos`. To do this, we had to go all the way back to image 1 and modify the paths. Unfortunately, once we got to image 2 again, we stumbled upon an issue we never had before.
Image 2 is mostly using Google's `repo` tool to clone numerous repositories and check them out to the same state. With a few repositories, it breaks. The tool starts cloning the repository, but halfway it breaks and says the repository or the branch couldn't be found. However, when going to this repository manually using our web browser, the repository and the branches do exist and are public. So far, we haven't found why this happens and we aren't sure why, yet. Even when going back to older commits, that did use to work, we now get that error. This happened despite no changes being made to either our code, or any upstream code (as far as we could find). We even tried using an older version of the `repo` tool, which didn't yield other results.