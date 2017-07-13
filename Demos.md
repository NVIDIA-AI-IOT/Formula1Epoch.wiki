# Working Demos

## SteerNet Demo
SteerNet runs two sub-networks, one for evaluating image data and one for evaluating LIDAR data, and then combines the result to output a joystick value to steer the car.

Included in the Demo is a dataset with the following structure:
- Data/
    - Images/
        - 0.png
        - 1.png
        - ...
    - LidarData.txt
    - timestamps.txt

Each image has a corresponding joystick value and LIDAR equivalent.

**Note** See dependencies for system requirements before running this project. **Note**

## PeopleNet Demo
PeopleNet uses the DetectNet script from JetsonInference, PeopleNet has been fine tuned on top of GoogleNet to detect both people and segments of people and creates bounding boxes around them. You can test this model with either a camera in realtime, or simply test against a single image.

Included in the Demo is a dataset with the following structure:
- Data/
     - Images/
         - 0.png
         - 1.png
         - ... 