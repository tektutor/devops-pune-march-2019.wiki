# **Welcome to the devops-pune-march-2019 wiki!**

**You can check my blog for useful technical articles here**<br>
http://tektutor.org/blog

**You may also subscribe to my YouTube channel below**<br>
https://www.youtube.com/user/BulletJegan/videos

**You can install Docker latest version on Ubuntu with the below commands**<br>

1. sudo apt-get update<br>
1. sudo apt-get install apt-transport-https ca-certificates curl gnupg-agent software-properties-common<br>
1. curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -<br>
1. sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"<br>
1. sudo apt-get update<br>
1. sudo apt-get install docker-ce<br>

**You can install Docker latest version on CentOS with the below commands**<br>
1. sudo yum install -y yum-utils device-mapper-persistent-data lvm2<br>
1. sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo<br>
1. sudo yum install docker-ce<br>

**Listing docker images**<br>
docker images<br>

**Deleting a docker image**<br>
docker rmi ubuntu

**Pulling/Downloading a docker image from hub.docker.com docker remote registry**<br>
docker pull hello-world<br>

**Creating a new container in the foreground mode**<br>
docker run -it --name ubuntu1 --hostname ubuntu1 ubuntu /bin/bash<br>

**Creating a new container in the background/daemon mode**<br>
docker run -dit --name ubuntu1 --hostname ubuntu1 ubuntu /bin/bash<br>

**Listing only currently running containers**<br>
docker ps<br>

**Listing only currently running container ids**<br>
docker ps -q<br>

**Listing all containers including the exited ones**<br>
docker ps -a<br>

**Listing all container ids including the exited ones**<br>
docker ps -aq<br>

**Finding the IP adress of a container**<br>
docker inspect ubuntu1 | grep IPA<br>
docker inspect -f {{.NetworkSettings.IPAddress}} ubuntu1<br>

**Building a docker image from a Dockerfile**<br>
docker build -t tektutor/ansible-ubuntu .<br>

**Deleting a currently running container graciously**<br>
docker stop ubuntu1 && docker rm ubuntu1<br>

**Deleting multiple containers graciously**<br>
docker stop $(docker ps -q) && docker rm $(docker ps -aq)<br>

**Deleting an image**<br>
docker rmi hello-world<br>