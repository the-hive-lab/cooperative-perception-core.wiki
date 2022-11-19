Welcome to the cooperative-perception-core wiki!

# Setting up your development environment

We develop this project on Linux (Ubuntu and Fedora) using Visual Studio Code (VS Code) and development containers (devcontainers). This development environment is also working on Mac OS X with Apple Silicon. You are of course free to develop using any environment you want as long as the code you produce meets our conventions and standards. Note, however, that we will not track any configurations besides those for VS Code, devcontainers, or configurations common to all environments.

## Installing Docker or Podman

Before we can configure VS Code to use the devcontainer, we must install a container engine. Podman is our engine of choice, but Docker should work too. The installation process is slightly different for each system, so check out the [Podman docs](https://podman.io/getting-started/installation) and [Docker docs](https://docs.docker.com/engine/install/) for instructions. We recommend using rootless mode for added security.

## Installing VS Code

You can find the download link and installation instructions on the official [download page](https://code.visualstudio.com/Download).

## Configuring VS Code

VS Code by itself is essentially a fancy text editor, but we can install extensions to add features. The only extension we need to install right now is called Dev Containers. To do so, follow these steps:

1. Open VS Code.
2. Open the *Extensions* tab.
3. In the *Search Extensions in Marketplace* box, type `dev containers`.
4. Click on the *Dev Containers* extension by Microsoft.
5. Click the *Install* button.

If you plan on using Docker as your container engine, then you are all set. If you are using Podman, you need to tell VS Code about that. To update the Dev Container settings, follow these steps:

1. Open VS Code.
2. Click on *File*.
3. Hover your mouse over *Preferences*.
4. Click *Settings*.
5. In the *Search settings* box, type `docker`. You should see at least two settings. We are concerned with *Docker Compose Path* and *Docker Path*.
6. Replace the text in *Docker Compose Path* with `podman-compose`.
7. Replace the text in *Docker Path* with `podman`.
8. Close VS Code and reopen it for the settings to take effect.

## Opening the project in a devcontainer

After cloning our repository, you can open the project in VS Code by opening the `cooperative_perception_core` folder. After opening the project, VS Code might automatically ask if you want to reopen the project in a devcontainer. If you agree, VS Code will create the devcontainer image and reopen the project in it.

If VS Code does not automatically prompt you, you can manually reopen the project in a devcontainer. To do so, follow these steps:

1. Click on the blue square icon in the lower left corner of the VS Code window. If you hover over it, a tool tip box should appear that says, "Open a Remote Window."
2. In the drop down list, select *Reopen in Container*. VS code will create the devcontainer image and reopen the project in it.
3. You are ready to start developing in the container.