### Prerequisites

To install necessary applications on Ubuntu 14.04 run command:
```
sudo apt-get install valgrind kcachegrind
```

### Compiling PUTSLAM

To add debugging information to a compiled code, modify `CMAKE_CXX_FLAGS` in _CMakeLists.txt_ file and add `-g` option. After the modification, the appropriate line should look like this:
```
...
SET(CMAKE_CXX_FLAGS "-std=c++11 -pthread -g")
...
```

Compile the PUTSLAM with a command executed in the main directory:
```
./build.sh
```

### Running the profiler

To run the application and gather a profiling information, go to _build/bin_ directory and execute:
```
valgrind --tool=cachegrind ./demoMatching
```
The program will run slowly and, at the end, the file _callgrind.out.PID_ will be created (where _PID_ is the PID of the process that was executed). The file contains informations about the application's run.

To visualize results run (substitute PID with a correct number):
```
kcachegrind callgrind.out.PID
```