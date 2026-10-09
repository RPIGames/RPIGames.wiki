# What is Docker?
Docker is a containerization system, that allows you to run programs under a 'virtual operation system'. This ensures that your individual Operating System, installed software, and other personal configurations do not affect your testing environment, and guarantees that everyone sees the same results when the test PRs.

# How to install Docker.
Installing Docker depends on what operating system you are using.

## Linux
- Using your installed package manage (`apt`, `dnf`, `pacman`, or other), install `docker`. (e.g. `sudo apt-get install docker`)
- Then, enable and start the docker daemon with the following command: `sudo systemctl enable --now docker`. 
- Finally, build and start the custom docker container in the root directory of your `RPIGames` folder, by running: `sudo ./docker_start.sh`.
- Once this is done, visit [`http://localhost`](http://localhost) to check that the website is online and functioning.
- When you aren't testing the website, turn off the docker container by running: `sudo ./docker_restart.sh`.

## Windows
TODO

## MacOS
TODO
