# 1. Open the `auv-sim-unity` project in Unity


# 2. Check that the ROS TCP Connector package is installed

Go to/open the package manager window (Window > Package Manager), and check that the **ROS TCP Connector (v0.7.0)** package is installed in the project.

![image](https://github.com/user-attachments/assets/e933dc25-4353-4dc4-b8e8-052bff905f7e)
![image](https://github.com/user-attachments/assets/5d2c81ec-8933-4764-bc09-b3148ccbd932)

If it is not installed, click the `+` to add a package and choose 'Add package from git URL', and use this URL: https://github.com/Unity-Technologies/ROS-TCP-Connector.git?path=/com.unity.robotics.ros-tcp-connector#v0.7.0

![image](https://github.com/user-attachments/assets/1c18682a-0cff-418e-a6ab-bbba2a7d5779)
![image](https://github.com/user-attachments/assets/665e2d9b-dcf6-4bc4-b7e1-00a179c8eb90)


# 3. Check that the `Ros Connection` GameObject exists and is set-up correctly 

Make sure that the `Ros Connection` GameObject exists in the scene you want to run (e.g. SquarePool, Quali), and that on the GameObject, the `ROSConnection` component has the field `Ros IP Address` set to `127.0.0.1` and the field `Ros Port` set to `10000`.

![image](https://github.com/user-attachments/assets/7cd3c933-dda2-4a55-8bb9-eae899c28769)


# 4. Run the Docker container

First, make sure you have pulled the [mcgillrobotics/auv_2025:sim](https://hub.docker.com/r/mcgillrobotics/auv_2025/tags) image from the [mcgillrobotics](https://hub.docker.com/u/mcgillrobotics) Docker Hub. You can do this either through Docker Desktop, or in the CLI via `docker pull mcgillrobotics/auv_2025:sim`.

Then, from the `AUV-2025/docker/sim/` directory, launch the docker container with `docker compose up`. This will take a few minutes the first time around because of dependency downloads.

![image](https://github.com/user-attachments/assets/9bbd5184-0f0a-402c-8ea2-7fbdad228f00)

Subsequent executions of `docker compose up` will be a lot faster, e.g.

![image](https://github.com/user-attachments/assets/075607da-0f01-4a3d-a2cc-e519df28a74e)

**NOTE**: If the `docker compose up` command is failing with an `error during connect` message, it may be because your Docker Engine's daemon is not running (put simply, Docker is not actively running on your machine).
- If you installed Docker via Docker Desktop then the fix is as simple as checking that the Docker Desktop app is running, and that you see the **Engine running** status in the app:

![image](https://github.com/user-attachments/assets/da69e481-3a9c-4614-bf87-3228488763c4)

- If you didn't install Docker via Docker Desktop, see the Docker Docs page for [starting the daemon](https://docs.docker.com/engine/daemon/start/).


# 5. Connect/attach to the container

Now that the container is running, we need to attach a terminal to the container so that you can run commands in its shell.

You can do this using VS Code by opening the **Docker** panel on the primary sidebar, then right clicking on the running AUV sim container, and clicking 'Attach Visual Studio Code'.

![image](https://github.com/user-attachments/assets/7f0bf804-28f6-4d4b-9e77-b67bb2f49c48)

This will open up an entirely new VS code window, from which you can open a terminal (`Ctrl + J` is the default shortcut to do that) which will be in the container. Once the terminal is opened, you need to `cd ..` to go back from the home directory (`~`) to the root directory (`/`) where all the files have been installed.

![image](https://github.com/user-attachments/assets/3afa463b-2391-406f-9e4a-01dfc770bd93)

From there is where you can execute commands in the container.

More Docker info can be found in the [AUV-2025 repo's wiki](https://github.com/mcgill-robotics/AUV-2025/wiki).


# 6. Launch the ROS endpoint in the container

From the container's terminal, run `roslaunch sim endpoint.launch tcp_ip:=127.0.0.1` to launch the TCP endpoint for Unity to connect to.

![image](https://github.com/user-attachments/assets/02d928cf-842b-4509-8a78-75d26b45b90f)

**NOTE**: If the `roslaunch` command does not work, you may need you first `cd AUV-2025/catkin-ws/` and run `catkin build`, followed by `source devel/setup.bash`.

![image](https://github.com/user-attachments/assets/d78e97bd-16af-4c3c-8973-94e432d9687e)


# 7. Play the Unity sim

Go back to Unity, and press play. In the container's terminal, check that subscribers/publishers were registered (this means the Unity sim robot is connected to the ROS endpoint), and your simulation is set up and working!

Subscriber/publisher registrations look like this:

![image](https://github.com/user-attachments/assets/0e6d6ba4-2eb1-4b06-b837-9f7973ecf45d)

**NOTE**: If your are not getting any subscribers/publishers, and in Unity you are getting the following message(s) in the console:

![image](https://github.com/user-attachments/assets/32328c45-f0f2-468c-a71c-08b49ed17d2a)

then try to establish the ROS connection on a different port, e.g. `10001`.

To do this, follow the previous steps, changing the `ROSConnection` component's `Ros Port` field to `10001`, and for step 6, specify the port explicitly in the `roslaunch` command, i.e. run `roslaunch sim endpoint.launch tcp_ip:=127.0.0.1 tcp_port:=10001` - this will override the default value for the `tcp_port` arg in `AUV-2025/catkin_ws/src/sim/launch/endpoint.launch` (i.e. this line: `<arg name="tcp_port" default="10000"/>`).

![image](https://github.com/user-attachments/assets/7d9bfc3c-04ff-4bd9-a280-cb0d8a13fd9c)

If this happens to you - and changing the port fixes the problem - bring it up, so that if we realise it is a recurring issue, we will change the default port to something else, making everyone's lives just a little easier.


If this guide wasn't enough, and/or you want a video guide, see [this video](https://www.youtube.com/watch?v=pdMxLxolQuo).
