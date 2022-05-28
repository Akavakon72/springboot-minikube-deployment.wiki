# Dockerise Spring boot application

create Dockerfile with base image
copy jar file from target to container
start application 

# Sample docker file

```
FROM openjdk:11-jdk
VOLUME /tmp
COPY target/springboot-minikube-deployment-0.0.1-SNAPSHOT.jar app.jar
ENTRYPOINT ["java", "-jar", "/app.jar"]

```
```
create docker image with tag <username>/<application-name>:<version>
```
push image to docker hub. so can use it while deploying or can use local image too.

[now will move to deployment of application](https://github.com/Akavakon72/springboot-minikube-deployment/wiki/Deploy-spring-boot-on-minikube)
