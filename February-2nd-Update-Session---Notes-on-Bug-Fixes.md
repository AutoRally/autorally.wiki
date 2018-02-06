NOTE: Make sure you're in the kinetic-devel branch (use `git checkout kinetic-devel`) from the cloned repository

ISSUE 1:
- If you get an error about requiring OpenCV 2.4 in step 2 of the instructions ("Clone or Fork Repositories"), the solution is to comment out the third line (`find_package(OpenCV 2.4 REQUIRED)`) in this file: 
~/catkin_ws/src/autorally/autorally_control/src/path_integral/CMakeLists.txt

ISSUE 2:
- If you have an issue with `rosdep update`, you may get a suggestion to run `rosdep fix-permissions`. If you do, then actually execute that line and the one suggested immediately after...

Also remember to create the following alias in your ~/.bashrc:
`alias Local="source ~/catkin_ws/src/autorally/autorally_util/setupEnvLocal.sh"`