## Data Cleaning:  
The input format of `Activity` file has 5 attributes:   Activity ID, Longitude, Latitude, Edge start node id and Edge end node id. The edge here is the one that contains the activity. Attributes are separated by `;`   
In some cases, the activity file is separate with the road net work file. In other word, the activity file will only contain it own location information but no edge information. In this case the [`OriginalActivity`](https://github.com/SpatialUMN/LinearHotspot-Java/blob/master/SampleData/OrigianlActivity.txt) file only has 3 attributes:   Activity ID, Longitude and Latitude, separated by `;`.  
[MapMatching](https://github.com/SpatialUMN/LinearHotspot-Java/blob/master/Add-ons/MapMatching.java) add on can help prepare a readable `Activity` file. Open the `MapMatching` file, change Line 12 - 15.   
`nodePath` is the path to the node file.  
`edgePath` is the path to the edge file.  
`activityPath` is the path to the original activity file.  
`activityPathWrite` is the path of the output.  

## Statistic Measure:
There are plenty of ways to define "hotspot". The method we use is calculate the [density ratio](https://github.com/SpatialUMN/LinearHotspot-Java/wiki/Basic-Concepts/#Definition 5)
