# Runnable example
[Runnable example for the Dynamic Stabilization](../blob/main/implementation/examples/VisualizeDynamicStabilization.cpp)

1. Install OpenCV according to the [README](../blob/main/README.md)
2. `cd implementation`
3. `mkdir build && cd build`
4. `cmake ..`
5. `cmake --build . -j8`

# Main library

The main functionality for the Dynamic Stabilization is in [implementation/lib/](../blob/main/implementation/lib) in the files:
- [FeatureDetection.hpp](../blob/main/implementation/lib/FeatureDetection.hpp) & [FeatureDetection.cpp](../blob/main/implementation/lib/FeatureDetection.cpp)
- [FeatureMatching.hpp](../blob/main/implementation/lib/FeatureMatching.hpp) & [FeatureMatching.cpp](../blob/main/implementation/lib/FeatureMatching.cpp)
- [FrameWarping.hpp](../blob/main/implementation/lib/FrameWarping.hpp) & [FrameWarping.cpp](../blob/main/implementation/lib/FrameWarping.cpp)
- [BackgroundSegmentation.hpp](../blob/main/implementation/lib/BackgroundSegmentation.hpp) & [BackgroundSegmentation.cpp](../blob/main/implementation/lib/BackgroundSegmentation.cpp)

# Dynamic Stabilization wrapper

The whole pipeline is wrapped in a `DynamicStabilization` class: 
- [DynamicStabilization.hpp](../blob/main/implementation/lib/DynamicStabilization.hpp) & [DynamicStabilization.cpp](../blob/main/implementation/lib/DynamicStabilization.cpp)