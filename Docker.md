# How to copy a file from a docker container to a host and viscera: 

## 1. Container -> Local Host
$ docker cp <containerId>:/file/path/in/container/file /host/local/path/file

## 2. Local Host -> Container
$ docker cp /host/local/path/file <containerId>:/file/path/in/container/file
