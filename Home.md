# Home

Welcome to the PCLSegmentation wiki!

![rviz_ml](https://user-images.githubusercontent.com/5880684/192795946-db46346d-e5b7-47e0-8f03-5939d39dbff6.png)



## Clone ACDC Repository
Start a terminal on your Linux/MacOS system and navigate to a directory where you want to store the acdc repository. If you have never used a Unix-Shell (terminal) before, we strongly suggest you to do an [online tutorial](https://ubuntu.com/tutorials/command-line-for-beginners#1-overview) before you start this course. 

We suggest you to navigate to the directory `~/Documents` which is located in you home directory and clone the acdc repository there with the following command

```bash 
git clone --recurse-submodules git@github.com:ika-rwth-aachen/acdc.git
```
* Note that we use `--recurse-submodules`, because we are using several other open source repositories that we have integrated into our repository as a [submodule](https://git-scm.com/book/de/v2/Git-Tools-Submodule). If you do not use that flag, you might experience problems when compiling the workspace.
* Note that you can clone the repository to any directory on your machine you want. This might be `~/Documents/acdc` or `~/acdc` or some other directory. In the following exercises we will use the placeholder `${REPOSITORY}` to denote the location of your own `acdc` repository on you machine. 


After cloning, your local `acdc` directory should have the same contents like you can see in the following:

```
.
├── assets
│   └── header_image.png
├── bag
│   ├── .gitkeep
├── catkin_workspace
│   └── src
├── colcon_workspace
│   └── src
├── docker
│   ├── dockerfile
│   ├── Makefile
│   ├── ros_entrypoint.sh
│   └── run.sh
├── .git
├── .gitignore
├── .gitlab-ci.yml
├── LICENSE
└── README.md
```


## Install Docker
Docker is a tool designed to make it easier to create, deploy, and run applications by using **containers**. Containers are a **standardized unit** of software that allows developers to isolate their application from its environment and distribute safely it to any other environment. For the ACDC course, we created such a standardized container that allows every student to run our code without any manual installations of libraries or other programs. The requirements to use our container are an installation of **Docker Version 19.03 or later**. 

For the installation of docker, we refer to the official installation guide:
 
- **Ubuntu**: [https://docs.docker.com/engine/install/ubuntu/](https://docs.docker.com/engine/install/ubuntu/)
- **MacOS**: [https://docs.docker.com/desktop/install/mac-install/](https://docs.docker.com/desktop/install/mac-install/)
- Test your installation of docker with 
    ```bash
    sudo docker run hello-world
    ```
- **Note** that you will have to execute the docker commands with **root-privileges** (`sudo`) if you have not added your user to a docker group [https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user)
- Now it should work without `sudo`(You need to restart your machine after the previous step): 
    ```bash
    docker run hello-world
    ```
- Enable GUI for docker by executing
  ```bash
  xhost +local:root
  ```
- Check out the [official documentation](https://wiki.ros.org/docker/Tutorials/GUI) for more details and in case this does not work.
- If your machine has a **Nvidia GPU**, and if you want to use that GPU for faster computation you can also try to install [nvidia-docker](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html). However, this is **not required** as all exercises can be executed on CPU.


## Task 1

Replace the `ros::spin()` command with the following lines:
```c++
// START TASK 1 CODE

ros::Rate loop_rate(50); // 20ms --> 50Hz
ROS_INFO("Vehicle controller is running...");

while (ros::ok())
{
  ros::spinOnce();
  loop_rate.sleep();
}

// END TASK 1 CODE

```

Notes:
- 20ms corresponds to a rate of 50Hz
- the `ros::spin()` command is replaced with a while-loop for setting `ros::spinOnce()` as well as a sleep timer, which triggers an execution of 50Hz.

## Task 2
Add some `ROS_INFO` statements for logging the lidar processing:
```c++
void callbackLaserSensor(const sensor_msgs::LaserScanPtr &msg) {
  // START TASK 2 CODE

  ROS_INFO("Solution: log message on receipt of a new Lidar message.");
  ROS_INFO("Solution: Lidar distances: right=%2f, front=%2f, left=%2f.",
           msg->ranges[0],
           msg->ranges[1],
           msg->ranges[2]);
           
  // End TASK 2 CODE

```


