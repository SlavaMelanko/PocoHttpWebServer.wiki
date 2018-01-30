There are a couple of ways to launch the server:

1. ## As executable

[Build the project](https://github.com/SMelanko/PocoHttpWebServer/wiki/How-To-Build-The-Project) and then go to the `build` folder where there is a `bin` directory.
Start executable file as usual.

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

So now you can start the container

``` sh
$ sudo docker run -d -p 4000:9980 0f17df913f7c
```

As a result, the server has been launched and last but not least check the result

// TODO: Image here

Fortunately there is [Docker Hub](https://hub.docker.com/r/smela/gcc-dev/) where current image has been uploaded and now you can simply pull it

``` sh
$ docker pull smela/gcc-dev:v1
```