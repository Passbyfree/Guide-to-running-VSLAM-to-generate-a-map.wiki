Note: 
This repository serves as a guide for running VSLAM in a specific scenario. Although you could use it as a guide for running your program most of the time, do understand that some parts only work in the situation I mentioned(I will leave a warning when that time comes)
In this guide, I will provide some links to documentation that may be helpful, but please note that they may expire or become outdated. At the very least, I will mention where I get it.
Also, this guide assumes that you have already finished the computer, hardware, and development setup.
If not, please refer to the Isaac_ros_visual_slam documentation and follow the setup instructions.
https://nvidia-isaac-ros.github.io/getting_started/index.html


Test Run
Okay, if you've already done all that, then for starters, how about a test run?

https://nvidia-isaac-ros.github.io/getting_started/dev_env_setup.html

If you set up everything on your own, please note that this link will direct you to the development environment page of the VSLAM documentation.

If someone has already done that for you, but they did not create the workspaces directory and the environment variables as in the guide, you should try to do it.

In any case, do pay attention to the last step of this guide, where you need to create a ROS 2 workspace for experimenting with Isaac ROS. Essentially, this is to create a directory and an environment variable to save that directory, to make it easier to access.

Not only that, everything after this step depends on whether the directory and the environment variable exist correctly. I suggest that you review or study these subjects to ensure they function as intended.

Here is the code I used to accomplish it
Warning: This code is according to my situation(x86_64 and Jetson without SSD)
mkdir -p  ~/workspaces/isaac_ros-dev/src
echo "export ISAAC_ROS_WS=${HOME}/workspaces/isaac_ros-dev/" >> ~/.bashrc
source ~/.bashrc


Now that is done, following this link to the quick start section of VLSAM documentation: https://nvidia-isaac-ros.github.io/repositories_and_packages/isaac_ros_visual_slam/isaac_ros_visual_slam/index.html#quickstart

Depending on what you want to do, you may need to adjust your approach. For this guide, I created a binary package and utilized the rosbag launch file. 

However, the section where you need to download the asset from NGC does not clearly explain the necessary steps. Considering the size of the code, it means you have to create a script, copy the code into it, and then run the script.


After that, do pay particular attention to this code, especially the run_dev/sh script:

cd ${ISAAC_ROS_WS}/src/isaac_ros_common && \
./scripts/run_dev.sh

This code will directly take you to the directory we are working with and start the “run_dev.sh” script, which essentially automatically builds a Docker container that can run the VSLAM application.

At the end of the “run_dev.sh” script is the command Docker run with various options to modify the container that will be created. Try to understand what those modifications do; it will help you learn more about the container you used, as well as its features. You may have to modify it later on to suit your needs.

In any case, from now on, you need to run the “run_dev.sh” script, as we will be working within the container it builds. Additionally, suppose you are unable to use the sudo command due to permission issues. In that case, you can now execute it inside the container without any trouble, and any other command after it.

Overall, you need three terminals: one to launch the VSLAM code, another to receive your rosbag input, and finally to launch the RViz application to visualize your map. 

Don’t worry about whether those three terminals connect or not; all you have to do is run the same “run_dev.sh” script for each terminal, and it will take care of all of that.

In any case, simply follow the quick start guide. However, note that when running the example rosbag, it is extremely fast; you probably could not see anything by the time you launch the RViz application. Therefore, consider doing this step after launching the RViz application.

As for playing the Rosbag, they have a specific command to run the bag. Additionally, you may not notice that the rosbag is not a single file, but rather a folder containing multiple files to be run simultaneously. So, when I say 'run rosbag,' it means using the command 'ros bag play' for the entire folder, not a single file. After that, run the guide to launch the RViz application.


If you have reached this point, congratulations —you have completed your trial run. Now, in case there is a hiccup, such as a problem preventing you from launching the RViz application. Please note that we perform all these steps inside a container, which may prevent you from launching the RViz application on your computer. In that case, you will likely need to take steps to enable RViz to launch from the container.

Note: You can now try running your VSLAM. The steps are generally the same, but may vary depending on your specific situation. However, the guide I showed you is outdated, so it probably won't work as you expected.

For example, cloning VSLAM, your best approach is to go to the “src” directory and clone Isaac_ros_Visual_SLAM from their GitHub repository; then, everything should work normally.

The example also lacked some of the updated features, which may result in the code being used being different from now on.

Here is the link to a guide that is up to date as of now: https://wiki.seeedstudio.com/isaac_ros_visual_slam/



Warning: This is the specific situation I mentioned earlier, so use it as a guide only when it fits your situation. Don’t try to apply it directly; it will likely cause more harm than good. 

Generally, everything should work exactly as described in the guide. However, there is a need to change and modify the launch file if you have a situation like mine, where we have a rosbag data, but that data is using the realsense cameras to record. So, if you use a rosbag launch file, it won’t work.


Here are the steps to modify the launch file:

First, go to the directory: /opt/ros/humble/share/isaac_ros_visual_slam/launch
If you can’t find that directory, you need to sudo apt-get update and then sudo apt-get install -y ros-humble-isaac-ros-visual-slam

What you want to modify is isaac_ros_visual_slam_realsense.launch.py
The command is: sudo vim isaac_ros_visual_slam_realsense.launch.py, to access and modify it

Modify this section exactly like these images:
def generate_launch_description():
    """Launch file which brings up visual slam node configured for RealSense."""
    realsense_camera_node = Node(
        name='camera',
        namespace='camera',
        package='realsense2_camera',
        executable='realsense2_camera_node',
        parameters=[{
            'enable_infra1': True,
            'enable_infra2': True,
            'enable_color': False,
            'enable_depth': False,
            'depth_module.emitter_enabled': 0,
            'depth_module.profile': '640x360x90',
            'enable_gyro': True,
            'enable_accel': True,
            'gyro_fps': 200,
            'accel_fps': 200,
            'unite_imu_method': 2
        }],
    )
Note: Comment out everything from realsense_camera_node to the “ ) “

Comment out this last line of the file as well:   return launch.LaunchDescription([visual_slam_launch_container, realsense_camera_node])

And below it write: return launch.LaunchDescription([visual_slam_launch_container])
Note: for this one, do pay attention to the indentation when writing a new “return” line

Now, all you have to do is launch that file: ros2 launch isaac_ros_visual_slam isaac_ros_visual_slam_realsense.launch.py

Then, play the ROSbag and visualize it using Rviz.

When running Rosbag, you may encounter a warning saying it is missing some packets. Normally, you could ignore them. To resolve that case, simply download the package by running sudo apt install ros-humble-theNameofPackage. Try replacing some symbols with a dash (“-”) if it cannot find the package you want.

Additionally, some packages are obsolete and will be discarded; in such cases, you will not be able to download them, so please ignore those warning messages.

Finally, there are cases with error messages that you may not notice, such as trying to input rosbag data again even though you only stopped the RViz application, which may cause problems. If you need to input different ROSBag data, please try to stop all three processes. Another case, some error that may not affect you, but trying to use sudo apt-get upgrade may help clear those away.

Save map
Here is the link: https://nvidia-isaac-ros.github.io/concepts/visual_slam/cuvslam/tutorial_isaac_sim.html

The section to save the map should be at the end. Scroll down.

Now, if you need to save the map that you drew in RViz, wait until the rosbag is done. Then, use this command in a separate terminal, of course: ros2 service call /visual_slam/save_map isaac_ros_visual_slam_interfaces/srv/FilePath "{file_path: /path/to/save/the/map}"

First, this command requires an existing path, and you should not use it lightly.

"{file_path: /path/to/save/the/map}", this is the path that will contain the map you specify. Pay extra attention to this because this command automatically deletes everything in that path before saving your map. Best practice is to create an empty directory solely for keeping the map.

Normally, you can undo this by exiting the container. However, remember that I mentioned you should learn about the Docker command in the ”run_dev.sh” script? Well, there is an opinion inside that command that leads to certain commands that may affect your real computer. So, don’t think about saving the map recklessly.

Anyway, after doing that, following the guide to the command input that saves the map back to Rviz to test if the map is being saved correctly or not.

ros2 service call /visual_slam/localize_in_map isaac_ros_visual_slam_interfaces/srv/LocalizeInMap "
  map_folder_path: '/path/to/save/the/map'
  pose_hint:
    position:
      x: x-position
      y: y-position
      z: z-position
    orientation:
      x: 0.0
      y: 0.0
      z: 0.0
      w: 1.0"


Replace the positions and all orientations with the starting positions and orientation you obtained from the map you created.

Use this command when you start the rosbag: ros2 topic echo /visual_slam/tracking/odometry.

Unfortunately, this is where I stop. I have encountered a problem that I have not yet figured out. I hope you figure it out.

Thank you for sticking with this until the end.
