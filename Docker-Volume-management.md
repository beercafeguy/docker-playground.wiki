One of the impotent concept within Docker is data management. Like files generated during process, logs, or source code files etc. As docker runs on dockers hosts and may run on a different host in a different run so we can not directly store data in a container. Here is where concept of volumes comes into picture.

Docker has two main volume options.
* Bind mount a volume to host
* Mount a directory to a docker managed volume

##### Bind mount a volume to host
This Case is mainly used for source file sharing withe host etc. At the time of issuing `docker run` command, we need to mention volume details as follows. <br>
`docker run -it --name ubuntu-host -v <host dir>:<container dir> ubuntu bash` <br>
`docker run -it --name ubuntu-host -v /c/Users/hchandra/Desktop/docker:/data ubuntu bash` <br>

**Note:** If directory does not exists in container, it will be created at run time. <br>
After this, Files in the local directory will be visible in container dir and vise versa. <br>

To verify this, you can use `docker inspect` command. <br>
`docker inspect centos-host` <br>

Above command will return a JSON. Volume mount details can be found in Mount section of JSON. <br>

#### Mount a directory to a docker managed volume
Above mentioned volumes are host specific purpose only. If you want to persists the data, that should be done through docker managed volumes. For details please check `docker volume --help`. These volumes can either be created before use using `docker volume create <volume name>` or will be automatically created if you won't provide absolute file path for source in `-V/--volume` option. These volumes won't be visible directly from host. To check the data in these volumes, we need to run another simple container and mount the volume to that container.<br>

**Note:** We can map one volume to multiple containers. <br>

First, Lets check already existing volumes. <br>
`docker volume ls` <br>

Now lets create a volume before using it with a container. <br>
`docker volume create log-volume` <br>

Lets use this volume in our docker run. <br>
`docker run -it --name ubuntu-host -v log-volume:/apps/logs ubuntu bash` <br>

If log-volume does not exists with docker, it will create a docker managed local volume for you. <br>

Now we can start another container and mount the same volume to that container and see teh content of the directory. <br>

#### Mounting volumes from the specified container(s)

This is mostly used for processing a specific volume from all the container like log aggregation etc. <br>

`docker run -it --name log-aggregator --volumes-from fedora-host --volumes-from ubuntu-host ubuntu bash`
