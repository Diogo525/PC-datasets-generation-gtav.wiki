After automatically generating the point cloud data, execute the batch script [_JoinAllDataIntoAFolder.bat](https://github.com/Diogo525/DL-Classification-using-3D-Point-Clouds/blob/master/Data%20processing%20scripts/_JoinAllDataIntoAFolder.bat). 

This executable:
1. generates the colored point clouds (for day, night and cloudy weather) from the data inside the "LiDAR_PointCloudX" directories
2. copies the generated point clouds to a new directory called "\_EveryPointCloud"
3. and removes all "LiDAR_PointCloudX" directories and their content