# Runnable example
[Runnable example for the Static Calibration](../blob/main/implementation/examples/VisualizeStaticCalibration.cpp)

## Extract objects from HD map
This is already done and the result included. To reproduce do:
1. Follow the instructions in https://github.com/Brucknem/OpenDRIVE
2. Run the standalone mode of the converter
3. Copy the resulting `objects.yaml` to the [implementation/misc/](../blob/main/implementation/misc) folder

## Mark the pixels in the reference frame
This is also already done for the [example frame](../blob/main/implementation/misc/test_frame.png). The segmentation of the pixels is in [this YAML](../blob/main/implementation/misc/pixels_sorted_by_y.yaml). To reproduce:
1. Install OpenCV according to the [README](../blob/main/README.md)
2. Follow the instructions in https://github.com/Brucknem/DataAnnotationTools
3. Run the standalone mode of the watershed algorithm 
4. Copy the resulting `pixels.yaml` and `pixels.yaml.png` to the [implementation/misc/](../blob/main/implementation/misc) folder

## Create the mapping
This is also already done for the [example frame](../blob/main/implementation/misc/test_frame.png). To reproduce:
1. Open RoadRunner and import the HD map
2. Open `pixels.yaml` and `pixels.yaml.png`
3. Look at the ids of the objects in `pixels.yaml.png` and find the corresponding object ids in the RoadRunner view
4. Find the object with the id from `pixels.yaml.png` in `pixels.yaml` and change the id to the found id from the HD map (RoadRunner view) 

## Run the calibration
1. Install OpenCV and Ceres according to the [README](../blob/main/README.md)
2. `cd implementation`
3. `mkdir build && cd build`
4. `cmake ..`
5. `cmake --build . -j8`
6. `./examples/VisualizeStaticCalibration`

# Main library

The main functionality for the Static Calibration is in [implementation/lib/](../blob/main/implementation/lib) in the files:
- [ObjectsLoading.hpp](../blob/main/implementation/lib/ObjectsLoading.hpp) & [ObjectsLoading.cpp](../blob/main/implementation/lib/ObjectsLoading.cpp)
- [WorldObjects.hpp](../blob/main/implementation/lib/WorldObjects.hpp) & [WorldObjects.cpp](../blob/main/implementation/lib/WorldObjects.cpp)
- [Residuals.hpp](../blob/main/implementation/lib/Residuals.hpp) & [Residuals.cpp](../blob/main/implementation/lib/Residuals.cpp)
- [RenderingPipeline.hpp](../blob/main/implementation/lib/RenderingPipeline.hpp) & [RenderingPipeline.cpp](../blob/main/implementation/lib/RenderingPipeline.cpp)

# Static Calibration wrapper

The whole pipeline is wrapped in a `CameraPoseEstimation` class: 
- [CameraPoseEstimation.hpp](../blob/main/implementation/lib/CameraPoseEstimation.hpp) & [CameraPoseEstimation.cpp](../blob/main/implementation/lib/CameraPoseEstimation.cpp)

***

# Steps to proceed

1. We need to establish the mapping automatically. This will remove the need for the [DataAnnotationTools](https://github.com/Brucknem/DataAnnotationTools) and the by hand marking of the pixels. It can be implemented by using the initial calibration as a starting point and search around the projected locations of the landmarks for their respective mapping.
    1. This includes implementing an algorithm to classify the pixels as (not a ) landmark.
    2. We need to extend the functionality to apply the search in a defined radius/box around the projected positions
    3. The found pixels should then be written to the `pixels.yaml` with their respective id from the HD map
2. The whole procedure should be wrapped in a ROS service that receives the `pixels.yaml` & `objects.yaml` & camera intrinsics and returns the optimal extrinsic camera parameters.
3. We need to create an initial mapping in `pixels.yaml` for each camera. This will result in `pixels_s40_n_cam_far.yaml` etc. for the other cameras. This is needed for an initial calibration.