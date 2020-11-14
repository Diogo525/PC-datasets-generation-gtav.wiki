The configuration file specifies the characteristics of the simulated LiDAR sensor. In the case of the project, the settings were chosen to better match the [Velodyne HDL-64E LiDAR sensor](https://velodynelidar.com/hdl-64e.html) specifications.

LiDAR GTA V.cfg:

```
Horizontal_FOV_Min = 0
Horizontal_FOV_Max = 360
Vertical_FOV_Min = -15
Vertical_FOV_Max = 12
Horizontal_Step = 0.1
Vertical_Step = 0.5
Range(m) = 200
Filename = LiDAR_PointCloud
Error(m/%) = 0.1
ErrorDist(0-Error_in_meters/1-Error_relative_to_distance/2-Error_from_csv_file) = 0
```

This settings will affect:
1. The **Horizontal_Step** parameter specifies the angular resolution (azimuth) of the LiDAR which, in this case, is 0.1º. Determines the number of points detected horizontally:
   - **(Horizontal_FOV_Max - Horizontal_FOV_Min)/Horizontal_Step** = 3600 steps/angles

which means that, at each vertical step, there will be a maximum of 3600 points horizontally.

2. The **Vertical_Step** parameter specifies the vertical resolution of the LiDAR which, in this case, is 0.5º. Determines the number of points detected vertically:
   - **# Vertical Channels = (Vertical_FOV_Max - Vertical_FOV_Min)/Vertical_Step** = 64 steps

which means that, at every horizontal step, there will be a maximum of 54 points vertically.

3. The maximum size of the point cloud, if every raycast intercepted an object, is determined by the formula:
   - **# Vertical Channels * Horizontal FoV / Azimuth** = 54 \* 360 / 0.1 = 194400 points

4. The LiDAR will only detect an object if it's, at maximum, 200 meters away. In the simulation, the **Range** is the length of each raycast.

5. The **Filename** parameter only specifies the name of the directory that will hold the point cloud data and the name of the file that will store the ideal point cloud.

6. The **Error** parameter specifies how much noise to apply to every point in the point cloud, in order to create a point cloud with measurement errors.

7. The **ErrorDist** parameter is used to specify the method that will be used to generate the error that is added to each point:
   - 0: generate a random depth error
   - 1: generate an error relative to the distance
   - 2: generate an error from the dist_error.csv file
