This section describes the procedure to "dockerize" the development environment created from Yocto
## Goals
Use the [sdk](https://drive.google.com/drive/folders/13hiqzQsh7MsyqODqTsUsaQTXYwuUCQYV) generated from yocto to create a docker-based development environment for future integration with CI-CD tools.

To use docker as a cross-compile tool, the buildx plugin already included in recent docker versions will be used.

## Get the tools

## Prerequisites
* Using the latest LTS version of Ubuntu, install docker from the official [guide](https://docs.docker.com/engine/install/ubuntu/).
* Make sure to follow the instructions to be able to use docker without root privileges.
* Clone the repository [CI-CD](https://github.com/andref796/CI-CD) and enter in the `Docker` folder

## Set up the environment
### Set up the builder
Run the following command to see the buildx instances
```
docker buildx ls
```
A "default" version must be found, this instance must be selected with the command
```
docker buildx use <instance name>
```
If there is no default version, the instance must be created with the command
```
docker buildx create --name my-builder --driver docker --use
```
Finally inspect it and bootstrap the instance with the command
```
docker buildx inspect --bootstrap
```
### Set up base images
The `Dockerfile.cross` file contains all the basic specifications (like the packages that must be installed) for create an environment that supports building binaries from any yocto sdk, not just limited to the sdk built for this example.

To build the image you must execute the command
```
docker buildx build -f Dockerfile.cross --tag cross-yocto .
```
The **cross-yocto** image will be used later to build the base of the other modules.

The `Dockerfile.cross-pi` file contains the instructions to download and install the sdk created with yocto based on the **cross-yocto** image, in this layer you can add other libraries that are necessary for the compilation of the application if necessary.

To build the image, you must execute the command
```
docker buildx build -f Dockerfile.cross-pi --tag cross-pi .
``` 

Finally the `Dockerfile.hello-aws` file contains the instructions to compile the source code of the application, the result will be stored inside the `bin` folder.

To demonstrate the functionality of the skd built with yocto (which includes the IoT sdk from [amazon](https://github.com/aws/aws-iot-device-sdk-cpp-v2)), the repository includes the example `basic_pub_sub` used to send and receive messages via an MQTT connection. The complete sample can be found [here](https://github.com/aws/aws-iot-device-sdk-cpp-v2/tree/main/samples/pub_sub/basic_pub_sub)

To compile the application, you must execute the command

```
docker buildx build -f Dockerfile.hello-aws -o type=local,dest=./bin .
```

It is important to note that the file **Dockerfile.hello-aws** and the source code of the application must be in the same folder

The build process should show a similar result

```
[+] Building 9.7s (9/9) FINISHED
 => [internal] load .dockerignore                                                                                                          0.0s
 => => transferring context: 2B                                                                                                            0.0s
 => [internal] load build definition from Dockerfile.hello-aws                                                                             0.0s
 => => transferring dockerfile: 511B                                                                                                       0.0s
 => [internal] load metadata for docker.io/library/cross-pi:latest                                                                         0.0s
 => [internal] load build context                                                                                                          0.0s
 => => transferring context: 283B                                                                                                          0.0s
 => [builder 1/3] FROM docker.io/library/cross-pi                                                                                          0.0s
 => CACHED [builder 2/3] COPY basic_pub_sub /code/                                                                                         0.0s
 => [builder 3/3] RUN mkdir -p /tmp/bin &&   mkdir -p /code/build &&   cd /code/build &&   . /opt/poky/4.0.10/environment-setup-cortexa7t  9.4s
 => [stage-1 1/1] COPY --from=builder /tmp/bin /                                                                                           0.0s
 => exporting to client directory                                                                                                          0.0s
 => => copying files 2.38MB
```

Finally copy the `bin/basic-pub-sub` file to the raspberry through the scp command




