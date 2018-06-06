There are a couple of ways to launch the server:

1. ## As executable

[Build the project](https://github.com/SMelanko/PocoHttpWebServer/wiki/How-To-Build-The-Project) and then go to the `build` folder where there is a `bin` directory.
Start executable file as usual.

To verify the results open http://localhost:4000/ link.

2. ## As [Docker](https://www.docker.com) Container (Linux)

In order to build an image please use [Dockerfile](https://github.com/SMelanko/PocoHttpWebServer/blob/master/docker/Dockerfile), e.g.

``` sh
$ sudo docker image build -t gcc-dev .
```

After building finished ensure that everything okay, e.g.

``` sh
$ sudo docker image ls

REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
gcc-dev             latest              0f17df913f7c        11 minutes ago      1.92GB
```

Now you can start the container

``` sh
$ sudo docker run -d -p 4000:9980 0f17df913f7c
```

As a result, the server has been launched.

Last but not least check the result using the same link as above

![](https://github.com/SMelanko/PocoHttpWebServer/blob/master/doc/imgs/launch-in-docker-container-v1.png)

Fortunately there is no need to build the image every time. There is [Docker Hub](https://hub.docker.com/r/smela/gcc-dev/) where current image has been uploaded and now you can simply pull it

``` sh
$ docker pull smela/gcc-dev:latest
```

The latest version is built automatically by [cloud.docker.com](https://cloud.docker.com/swarm/smela/repository/docker/smela/gcc-dev/general)

Useful links:

- [Get started with Docker](https://docs.docker.com/get-started/)
- [Docker Deep Dive](https://www.pluralsight.com/courses/docker-deep-dive)