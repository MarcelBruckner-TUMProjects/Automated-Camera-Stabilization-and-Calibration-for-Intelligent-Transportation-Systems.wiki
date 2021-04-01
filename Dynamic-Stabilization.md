# Runnable example
[Runnable example for the Dynamic Stabilization](../blob/main/implementation/examples/VisualizeDynamicStabilization.cpp)

1. Install OpenCV according to the [README](../blob/main/README.md)
2. `cd implementation`
3. `mkdir build && cd build`
4. `cmake ..`
5. `cmake --build . -j8`
6. `./examples/VisualizeDynamicStabilization <MP4_VIDEO_FILE_WITH_RECORDINGS_FROM_THE_TESTSITE>`

# Main library

The main functionality for the Dynamic Stabilization is in [implementation/lib/](../blob/main/implementation/lib) in the files:
- [FeatureDetection.hpp](../blob/main/implementation/lib/FeatureDetection.hpp) & [FeatureDetection.cpp](../blob/main/implementation/lib/FeatureDetection.cpp)
- [FeatureMatching.hpp](../blob/main/implementation/lib/FeatureMatching.hpp) & [FeatureMatching.cpp](../blob/main/implementation/lib/FeatureMatching.cpp)
- [FrameWarping.hpp](../blob/main/implementation/lib/FrameWarping.hpp) & [FrameWarping.cpp](../blob/main/implementation/lib/FrameWarping.cpp)
- [BackgroundSegmentation.hpp](../blob/main/implementation/lib/BackgroundSegmentation.hpp) & [BackgroundSegmentation.cpp](../blob/main/implementation/lib/BackgroundSegmentation.cpp)

# Dynamic Stabilization wrapper

The whole pipeline is wrapped in a `DynamicStabilization` class: 
- [DynamicStabilization.hpp](../blob/main/implementation/lib/DynamicStabilization.hpp) & [DynamicStabilization.cpp](../blob/main/implementation/lib/DynamicStabilization.cpp)

***

# Steps to proceed
1. Split the `DynamicStabilization::stabilize(frame)` into a `DynamicStabilization::findHomography(frame)` and `DynamicStabilization::stabilize(frame)` function to separate the concerns. Then we can extract the homography without having to warp the frame. This is handy for the stabilization after object detection. 
2. The `DynamicStabilization::stabilize(frame)` function expects as an input the current video frame. The `DynamicStabilization` class should be wrapped into a ROS node so that the real camera stream can be input.
3. The `DynamicStabilization::stabilize(frame)` currently uses the first frame it receives as the reference frame. This should be changed to a dynamic update scheme or something appropriate to react to changing lighting or weather conditions.  