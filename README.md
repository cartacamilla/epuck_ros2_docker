# Instructions

We would like to recreate some of the Webots examples using the E-Puck, but we are missing the URDF file.

The ROS2 package of the E-Puck was downloaded from [here](https://gitlab.com/umrob/epuck/epuck_ros2).

## Setting up the Docker
Assuming `docker` is already installed, we need to create an image that contains the ROS2 environment.

The base Dockerfile used for this container is found from the tutorials of [automaticaddison](https://github.com/automaticaddison/mycobot_ros2/tree/jazzy/docker) and slightly modified for our usecase.

```bash
docker image build -f epuck_ros2/Dockerfile -t epuck:latest .
```

Once the build is done, we can run a container of the image:
```bash
docker run -it epuck:latest
```
    

## Creating the URDF from the XACRO

On the docker image:
```bash
cd /root/ros2_ws/src/epuck_ros2/urdf

xacro -o epuck.urdf epuck.urdf.xacro
```

On the local, to download the urdf:
```bash
docker ps -a # obtain the container ID of the docker you are running

docker cp <containerID>:/root/ros2_ws/src/epuck_ros2/urdf/epuck.urdf .
```

Congrats, you now have the URDF of the E-Puck!


