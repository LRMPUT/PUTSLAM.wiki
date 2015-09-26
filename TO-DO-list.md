# TO DO!
For now:
* ~~3D point -> remove camera distortion every time (especially before depth usage)~~
* ~~Prepare program to use 2D features~~
* ~~Do the evaluation instruction~~
* Kinect/Xtion/Pgrey -> initPose from file (right now everytime identity)
* LDB as 3rd party
* Detector parameters
* Core dumped when closing in matching
* Detection on BGR image
* ~~DBScan~~
* ~~removing features with depth > 6m~~
* test solution using mean error in RANSAC
* depthless features in optimization
* octomap from ROS
* Use some kind o adjusting mechanism in detection step
* ~~Separate folder for Demo sources~~
* Uncertainty model in RANSAC
* RANSAC on reprojection error
* Map historia dodać cech???
* Garbage collector in map
* Cechy pobierane jedynie z póz bliskich euklidesowo/kątowo
* Usage of patches; incremental correction based on patches
* What happens when VO is lost
* ~~Main PUTSLAM class~~
* ~~Remove PCL dependency~~

Later:
* OpenCV
* ROS
* Dataset MiT
* ~~Visualization OpenGL~~

KLT parameters used in SVO:
* winSize = 30
* maxIter = 30
* eps = 0.001
* maxLvl = 4