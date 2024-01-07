# Docker

## Docker install on local machine
1. Install _Rancher Desktop_ tool
2. Switch on **_docker(moby)_** option in Rancher settings
    - > **macOS:** Open preferences dialog > Container Engine > _switch on_ docker(moby)
    - > **Windows:** _click_ settings icon > Container Engine > _switch on_ docker(moby)
3. Restart Rancher

## Docker Commands
```docker
docker pull alpine                                             # download latest Alpine Linux image

docker run -it alpine                                          # run Linux on this same terminal

docker build -t <docker_name> .                                # building the Docker image based on Dockerfile
                                                               # Dot means the path where the Dockerfile is located 

docker build --build-arg ARG_NAME=<value> -t <docker_name> .   # building docker image with arguments
                                                               # you need add 'ARG ARG_NAME' to the Dockerfile, 
                                                               # then "ENV ENV_NAME ${ARG_NAME} if you want use this
                                                               # argument in ENTRYPOINT command. 
                                                               
docker run -it <docker_name>                                   # run Docker image on this same terminal. 
                                                               # You need add 'ENTRYPOINT <command>' to  Dockerfile to 
                                                               # run command on console.
                                                               
docker run -it <docker_name> -c "<new_command>"                # overwriting the command in ENTRYPOINT 
                                               
docker tag <docker_name> <full_name>:<version>                 # creating a tag with the name and version of the image
                                                               # <full_name> = <artifactory_base_url>/<target_artifact_directory>/<cointainer_name>

docker push <full_name>:<version>                              # push image to artifactory

docker login <artifactory_base_url>                            # you can't push without logging in
                                                               # after correct authorization, new credentials will 
                                                               # appear in the .docker/configuration.json file.                                                                 
```


## Dockerfile

| Keyword        | Description                                                                                                                                                                                                                                                                                                |
|----------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **FROM**       | declaration of the image and its version. You can download the image directly from the docker repository or create your own and place it, for example, in the artifactory <br/> you can use a specific version or use the keyword 'latest' <br/>alpine - small, simple Linux version good to dockerization |
| **ENV**        | Environment variable                                                                                                                                                                                                                                                                                       |
| **ARG**        | Argument declaration (read example command section)                                                                                                                                                                                                                                                        |       
| **RUN**        | RUN apk -> Alpine linux command reference                                                                                                                                                                                                                                                                  |
| **COPY**       | linux copy command                                                                                                                                                                                                                                                                                         |
| **ENTRYPOINT** | Result command after run the container                                                                                                                                                                                                                                                                     |
| **USER**       | User declaration. In this case, it's best to declare root                                                                                                                                                                                                                                                  |
| **WORKDIR**    | Home path after starting the container                                                                                                                                                                                                                                                                     |

> If you have already built the image locally - you can use it in the FROM command  
> ex. FROM <image_name>:latest

### Example Dockerfile with Linux, Java 17 and Maven
```dockerfile
FROM alpine:3.18

ENV JAVA_VERSION 17
ENV MAVEN_VERSION 3.8.1

# update and install java
RUN apk update && \
    apk add openjdk${JAVA_VERSION} tar

# install Maven
RUN mkdir -p /usr/share/maven /usr/share/maven/ref && \
    wget http://archive.apache.org/dist/maven/maven-3/${MAVEN_VERSION}/binaries/apache-maven-${MAVEN_VERSION}-bin.tar.gz && \
    tar -xzf apache-maven-${MAVEN_VERSION}-bin.tar.gz -C /usr/share/maven --strip-components=1 && \
    rm -f apache-maven-${MAVEN_VERSION}-bin.tar.gz && \
    ln -s /usr/share/maven/bin/mvn /usr/bin/mvn

USER root
WORKDIR /root    

ENTRYPOINT java -version 
```