In order to visually evaluate the precision of PUTSLAM estimate it is possible to use FastFusion software created by F. Steinbruecker, J. Sturm and D. Cremers.

First, we need to download the software from git. Go to the wanted directory and then write:

```git clone https://github.com/tum-vision/fastfusion.git```

When finished write:

```cd fastfusion && cmake . && make```

If everything goes ok, the fastfusion system is ready to be used. We will need the file with trajectory, e.g. graph_trajectory.res, that is created everytime the PUTSLAM system is executed. We can also use 
