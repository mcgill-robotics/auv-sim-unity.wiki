1. Run the Docker container and image
2. Open two terminals and run the following commands:

```
docker exec -it sim-douglas-1 bash
cd AUV-2024/catkin_ws
catkin build
source devel/setup.bash
```

3. Open the Unity Editor or go to auv-sim-unity/Builds/[your OS]/sim
4. Run `roslaunch planner missions.launch` in one terminal
5. Run `roslaunch sim sim.launch` in the other terminal

