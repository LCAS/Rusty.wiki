First Time:

DO:

* `sudo apt-get install ros-indigo-husky-simulator ros-indigo-husky-navigation ros-indigo-husky-gazebo ros-indigo-husky-viz`

* `curl -s http://lcas.lincoln.ac.uk/repos/public.key | sudo apt-key add - `

* `sudo apt-add-repository http://lcas.lincoln.ac.uk/repos/release`

* `sudo apt-get update`

* `sudo apt-get install ros-indigo-strands-desktop`

create your workspace:

* `mkdir -p ~/catkin_ws/src/`

* `cd ~/catkin_ws/src/`

* `catkin_init_workspace`

Then in your workspace:

* `git clone https://github.com/LCAS/Rusty.git`
* Compile your workspace

Run:
`rosrun rusty_simulation start_sim.sh`

Then:
* Execute tab 0
* In Tab 1 change the path to your mongodb folder and run.
* In a separate terminal run:
`rosrun topological_utils load_yaml_map.py $(rospack find rusty_simulation)/resources/rusty_sim.yaml`
* Run all remaining tabs in order.



Inspired by:
http://wiki.ros.org/husky_gazebo/Tutorials/Simulating%20Husky
http://wiki.ros.org/husky_navigation/Tutorials/Husky%20Move%20Base%20Demo