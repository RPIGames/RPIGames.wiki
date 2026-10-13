# Setting up Docker/Podman

## What is Docker?

Docker is a containerization system, that allows you to run programs under a 'virtual operation system'. This ensures that your individual Operating System, installed software, and other personal configurations do not affect your testing environment, and guarantees that everyone sees the same results when the test PRs.

## What is Podman?

Podman is a *daemonless* containerization system (like docker) that runs as your local user. On Linux, we use podman so that we don't need to run all the commands as a superuser.

## How to install Podman.
Installing Podman depends on what operating system you are using.

### Linux
- Using your installed package manage (`apt`, `dnf`, `pacman`, or other), install `podman`. (e.g. `sudo apt-get install podman`)
- Finally, build and start the container with podman in the root directory of your `RPIGames` folder, by running: `./docker/start.sh`.
- Once this is done, visit [`http://localhost`](http://localhost) to check that the website is online and functioning.
- When you aren't testing the website, turn off the container by running: `./docker/reset_db.sh`.

### Windows/MacOS
- Go to the [docker desktop download page](https://podman-desktop.io/downloads), click on "show other platforms" and download the installer for your platform.
- TODO: Show how to navigate the UI to run the RPIGames podman-compose container in `./deploy/docker/dev/`

