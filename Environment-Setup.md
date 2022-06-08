In order to use Fault, you have two options:

* Using the Docker Image
* Building from Source

We'll only be covering the former in this tutorial: to build from source, you can follow the Readme at your own pace. You will need basic Unix skills to follow that guide.

This here is a much simpler tutorial.

# Installing Docker
For those with hardware-only backgrounds who are not aware, Docker is virtualization software that allows small virtual machines called "containers" to be run at will. It works on Windows, macOS and Linux.

For instructions on how to install Docker, check [Docker's website](https://docs.docker.com/install/). 

# Getting the Fault Docker image
After installing Docker, run the following command in your terminal of choice:

```sh
docker pull ghcr.io/aucohl/fault:latest
```

You can then run Fault commands using that image. For example, to run `fault -V`:

```sh
docker run -ti --rm ghcr.io/aucohl/fault:latest fault -V
```

This should print something like `Fault X.X.X. ©Cloud V 2019. All rights reserved.`. If you see that, you have successfully set the Fault environment up on your machine.

To use the current folder inside the Docker container, you need to add these options to the command:
```sh
-v </path/to/folder>:/mount -w /mount
```

Obviously, replacing `</path/to/folder>` with your current path. For example, if your current folder is `/Users/me/Code`, your options would be `-v /Users/me/Code:/mount -w /mount`.

This makes the final command:

```sh
docker run -ti -v </path/to/folder>:/mount -w /mount --rm ghcr.io/cloud-v/fault:latest fault -V
```

# Tip on Unix-based systems
You can set what is known a shell alias so you can avoid typing the long command repeatedly.

```sh
alias fault='docker run -tiv `pwd`:`pwd` -w `pwd` --rm ghcr.io/aucohl/fault:latest fault'
```

Then, you can invoke fault's options, by directly typing `Fault`. An equivalent to the command above for example would be:

```
fault -V
```

Note that this command mounts the existing folder with an identical path, and not to `/mount`.

If you're on Windows, this section will not work as paths on that operating system are incompatible with the Linux virtual machine. Not to mention, no default Windows shells support bash aliases.