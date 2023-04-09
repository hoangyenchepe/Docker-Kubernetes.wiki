
`Learn by youtube.com/c/nbstudio2`

Docker is a technology allows us to wrap the application and its dependencies into one package, which are portable (run anywhere) and executable (run anytime).
Those packages are called images

**What is kernel**

• Kernel is the core program, the heart of the
operating system.

• It controls over everything in the system.

• It facilitates interactions between hardware and software components


![image](https://user-images.githubusercontent.com/22677953/230758766-b30276d0-6acb-4d7b-801a-051222989e32.png)
![image](https://user-images.githubusercontent.com/22677953/230758820-a9d4bdda-fa9e-4b3f-9156-185bc6d74d28.png)
![image](https://user-images.githubusercontent.com/22677953/230758849-9c059114-faa8-4695-a4c1-c7c93d1f38ae.png)
![image](https://user-images.githubusercontent.com/22677953/230758863-946ad350-5e46-45f1-b022-a51401a0047d.png)
![image](https://user-images.githubusercontent.com/22677953/230758879-08434c2c-94fc-49c0-bc90-7bd45cc25d0e.png)
![image](https://user-images.githubusercontent.com/22677953/230758895-73e8bfe7-e720-49d6-b914-9fade059abd4.png)
![image](https://user-images.githubusercontent.com/22677953/230758919-3fb2a0b4-12af-4c5d-8eda-609c9bd17f7d.png)
![image](https://user-images.githubusercontent.com/22677953/230758930-ef4a593d-6a13-4df7-b3ba-0a193874f263.png)
* Basic commands: image

docker image pull <image>

docker image pull <image>:<tag>

docker image push <image>:<tag>

docker image ls | docker images

docker image prune

* Basic commands: Container

**docker container run <image>**

**docker container ls | docker container ls –a**

**docker ps | docker ps -a**

**docker container stop <container_id>**

**docker container prune**

**docker container exec <container_id> <command>**

* Container Life Cycle

![image](https://user-images.githubusercontent.com/22677953/230759033-74389245-20f1-4dc2-b188-87ded652c3d5.png)

docker run alpine

• Why does the container exit immediately?

docker run -it alpine

• -i or --interactive: keep STDIN open even if not attached

• -t or --tty: allocate a pseudo-TTY (TeleTYpewriter)

• To exit the shell within a container, press Ctrl + D because Ctrl + C does not
work.

• Exit the shell also makes the container exit. How to keep the container alive?

• Attach – detach mode: press Ctrl + P + Q to detach container from local
terminal; 

docker attach <container_id> to re-attach container stdin and stdout into local terminal.

docker run -d <image>: to run a container in detach mode

• **docker exec <container_id> <command>**

Example

• docker exec <container_id> echo Hello World

• docker exec <container_id> echo $PATH

• docker exec <container_id> sh -c “echo $PATH”

• docker exec <container_id> cat /etc/os-release

**Good To Remember**
To SSH into any container, use exec shell or bash with -it

• docker exec -it <container_id> sh

• docker exec -it <container_id> bash

* Port Mapping
![image](https://user-images.githubusercontent.com/22677953/230759106-99bc6bdf-0ad3-4752-b7f4-54782e15e4a5.png)

* Logs Trace

docker logs -f <container_id>

• -f : keep following the log output

* Volume

Syntax

docker volume create [volume_name]

docker run -v [local_dir/volume]:[container_dir] ...

Example

docker volume create pgdata

docker run -v pgdata:/var/lib/postgresql/data -p 5432:5432 postgres

docker run -v /usr/data:/var/lib/postgresql/data -p 5432:5432 postgres


* Dockerfile
Dockerfile is a template that allows us to instruct Docker to build our own

image step by step.

docker build -t <image_name>:<tag> .


• “Build context” refers to the folder that contains Dockerfile. All contents insides that folder is call build context.

• Docker client will send build context to Docker Daemon insides Linux machine to build the image.

• Be careful: remember put all necessary resources (files, images...) into the build context, as well as remove all unnecessary things, in order to utilize the size of request payload.

.dockerignore

• When sending build context to Docker Daemon, it will ignore files and
folders listed in the .dockerignore – just the same as .gitignore

docker build -t my-alpine .

docker tag <image_name> <new_name>

FROM <image>

RUN <command>

WORKDIR <directory>

COPY <src> <dest>

ADD <src/URL> <dest>

EXPOSE <port>

CMD command argument1 argument2...

CMD [“command”, “argument1”, “argument2”, ...]

* Why use docker compose

Multiple containers: configurations and communication

docker-compose build <service_name>

docker-compose up

docker-compose up <service_name>

docker-compose up -d <service_name>

docker-compose logs -f <service_name>

docker-compose stop <service_name>

docker-compose down



