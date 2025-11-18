# Docker

## Docker Image: Ubuntu + JDK + Maven

This Docker image contains:
- Ubuntu 22.04 (base image)
- OpenJDK 21 (latest LTS)
- Apache Maven 3.9.6

## Build the image
```bash
docker build -t ubuntu-jdk-maven .
```

## Run the container
```bash
docker run -it ubuntu-jdk-maven
```

## Verify installations
```bash
docker run ubuntu-jdk-maven java -version
docker run ubuntu-jdk-maven mvn -version
```
