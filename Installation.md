In order to use Fault, you have two options:

* Using the AppImage (Linux)
* Using the Docker Image (Windows, macOS, Linux)

> Binaries for Fault are only available on x86-64 devices for now. If you're on an ARM-based platform such as Apple Silicon, we recommend building from source using [this guide](https://github.com/AUCOHL/Fault/blob/main/Installing.md).

# Using the AppImage
If you're on a reasonably recent Linux distribution, you can use the Fault AppImage. The Fault AppImage can be downloaded from the [releases page](https://github.com/AUCOHL/Fault/releases) for versions 0.5.0+ of Fault.

Using them is incredibly simple, you just download them using your web browser, then you can use them in your terminal as such:

```sh
cd ~/Downloads
chmod +x ./Fault-0.5.0-x86_64.AppImage
./Fault-0.5.0-x86_64.AppImage --help
```

That's it. You now have Fault with all batteries included: IcarusVerilog, Pyverilog, Yosys, the works.

If you'd like to verify that everything's working, run:

```sh
./Fault-0.50-x86_64.AppImage smoke-test
```

If the last thing printed out is `Fault test successful.`, congratulations. You're ready to use Fault.

# Installing Docker
For those with hardware-only backgrounds who are not aware, Docker is virtualization software working at the OS level that allows small environments called "containers" to be run at will. It works on Windows, macOS and Linux, where for the first two, a Linux virtual machine is used.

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

This should print something like `Fault X.X.X. ©The American University in Cairo 2019-2022. All rights reserved.`. If you see that, you have successfully set the Fault environment up on your machine.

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