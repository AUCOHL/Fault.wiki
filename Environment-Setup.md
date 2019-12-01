In order to install Fault, you have two options: installing Fault's docker image or building from source. The docker installation will install all the dependencies, thus it is faster and easier. 

#### Docker Image

In order to proceed with this installation, you have to have docker installed. For instructions on how to install docker, check [Docker.](https://docs.docker.com/install/linux/docker-ce/ubuntu/) 

After installing docker, run the following command which will install fault's docker image. 

```sh
docker run -tiv `pwd`:`pwd` -w `pwd` --rm cloudv/fault:latest fault -V
```

To avoid typing ```docker run -tiv `pwd`:`pwd` -w `pwd` --rm cloudv/fault:latest fault``` every time fault is invoked, you could add an alias in your bash profile as follows: 

```sh
alias fault='docker run -tiv `pwd`:`pwd` -w `pwd` --rm cloudv/fault:latest fault'
```

Then, you can invoke fault's options, by directly typing ```fault```. For example, invoking fault's version would be :

```
fault -V
```