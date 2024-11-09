https://www.youtube.com/watch?v=pdMxLxolQuo

Steps:
### 1. Open the `auv-sim-unity` project in unity


### 2. Check that the `ROS TCP Connector (v0.7.0)` package is installed

Go to/open the package manager window (Window > Package Manager), and check that the `ROS TCP Connector` (v0.7.0) package is installed in the project.

![image](https://github.com/user-attachments/assets/e933dc25-4353-4dc4-b8e8-052bff905f7e)
![image](https://github.com/user-attachments/assets/5d2c81ec-8933-4764-bc09-b3148ccbd932)

If it is not installed, click the `+` to add a package and choose 'Add package from git URL', and use this URL: https://github.com/Unity-Technologies/ROS-TCP-Connector.git?path=/com.unity.robotics.ros-tcp-connector#v0.7.0

![image](https://github.com/user-attachments/assets/1c18682a-0cff-418e-a6ab-bbba2a7d5779)
![image](https://github.com/user-attachments/assets/665e2d9b-dcf6-4bc4-b7e1-00a179c8eb90)


### 3. Check that the `Ros Connection` GameObject exists and is set-up correctly 

Make sure that the `Ros Connection` GameObject exists in the scene you want to run (e.g. SquarePool, Quali), and that on the GameObject, the `ROSConnection` component has the field `Ros IP Address` set to `127.0.0.1` and the field `Ros Port` set to `10000`.

![image](https://github.com/user-attachments/assets/7cd3c933-dda2-4a55-8bb9-eae899c28769)


### 4. Run the docker container

First, make sure you have pulled the [mcgillrobotics/auv_2025](https://hub.docker.com/r/mcgillrobotics/auv_2025/tags) image from the [mcgillrobotics](https://hub.docker.com/u/mcgillrobotics) docker hub (specifically the `sim` tag), either via Docker Desktop or the CLI (`docker pull mcgillrobotics/auv_2025:sim`).

Then, launch the docker container with `docker compose up` from the `AUV-2025/docker/sim/` directory, and enter the container (e.g. via your code editor) - more docker info can be found in the [AUV-2025 repo's wiki](https://github.com/mcgill-robotics/AUV-2025/wiki).


### 5. Launch the ROS endpoint in the container

From the container, run the command `roslaunch sim endpoint.launch tcp_ip:=127.0.0.1` to launch the TCP endpoint for Unity to connect to.

**NOTE**: If the roslaunch command fails, you may need you may need to first run `catkin build` and then `source devel/setup.bash` from the `AUV-2025/catkin-ws/` repo in the container.

![image](https://github.com/user-attachments/assets/d78e97bd-16af-4c3c-8973-94e432d9687e)


### 6. Play the Unity sim

Go back to unity, and press play. Verify that subscribers were registered in the container's command line (this means Unity is connected to the ROS endpoint), and your simulation is set up!