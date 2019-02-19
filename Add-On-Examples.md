## Data Cleaning:  
The input format of `Activity` file has 5 attributes:   Activity ID, Longitude, Latitude, Edge start node id and Edge end node id. The edge here is the one that contains the activity. Attributes are separated by `;`   
In some cases, the activity file is separate with the road net work file. In other word, the activity file will only contain it own location information but no edge information. In this case the [`OriginalActivity`](https://github.com/SpatialUMN/LinearHotspot-Java/blob/master/SampleData/OrigianlActivity.txt) file only has 3 attributes:   Activity ID, Longitude and Latitude, separated by `;`.  
[MapMatching](https://github.com/SpatialUMN/LinearHotspot-Java/blob/master/Add-ons/MapMatching.java) add on can help prepare a readable `Activity` file. Open the `MapMatching` file, change Line 12 - 15.   
`nodePath` is the path to the node file.  
`edgePath` is the path to the edge file.  
`activityPath` is the path to the original activity file.  
`activityPathWrite` is the path of the output.  

## Statistic Measure:
There are plenty of ways to define "hotspot". The method we use is to calculate the [density ratio](https://github.com/SpatialUMN/LinearHotspot-Java/wiki/Basic-Concepts#Definition-5). You can replace this method with your own way in [`StatisticMeasure.java`](https://github.com/SpatialUMN/LinearHotspot-Java/blob/master/src/StatisticMeasure.java) file.
To define your own function, the input of the function contains two variables: `count` and `weight`. The data type for both variables are **double**.  
`count` is the number of activities between two specific nodes(or activities) that is waiting to be checked as a hotspot.  
`weight` is the total length of each road segments between two specific nodes (or activities)that is waiting to be checked as a hotspot.   
Other build in variables that maybe used to define your own calculation:  
`NetworkDataset.numTotalActivities`: Total number of activities in the input activity data.  
`NetworkDataset.totalWeight`: Total length of the road segment in the input edge data.   
