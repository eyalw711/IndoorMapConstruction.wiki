Welcome to the _IndoorMapConstruction_ wiki!

### _IndoorMapConstruction_  
_IndoorMapConstruction_ is a tool for Indoor Map Construction From Crowd-Source.  
The project is still in progress, and is done as a final project for a B.Sc degree in Electrical Engineering at Tel-Aviv University.  
In our project the Map-Constructor will build navigable indoor map objects of the buildings floors  
given a data-base of pedestrians trajectories.

### _IndoorMapConstruction_ inputs:  
A data-base of pedestrian trajectories inside a certain area.  
We assume the fixes are made using a novel WiFi based location solution, which is a new technology of one of the 
leading companies in the field of device location. Since it is WiFi based, a fix inside buildings in the area provided is available and accurate, with an error of less than 3 meters for 90% of the measurements.

### _IndoorMapConstruction_ algorithm steps:
1. **Data-Base Filtering** [incomplete]  
1.1. We use [Open Street Map API](http://wiki.openstreetmap.org/wiki/Overpass_API) to query for building shapes in the area of the trajectories in the trajectory data-base. Then, we divide the trajectory data-base to different sets, each belonging to the a different building, and clean trajectories of outdoor fixes.  
1.2. Remove trajectories with fixes at a low periodicity. In trajectories in which fix measurements are made with too low periodicity, the line segments will go through many walls resulting with low SNR.  

1. **Trajectory Segmentation and Clustering** [incomplete]    
The basic assumtion is that inside a building: corridors, ways, and rooms share many behavioral general movement patterns from a pedestrian to another. We connect the coordinates of the trajectory fixes into line segments, each of which represents a segment of a travel some pedestrian has made inside the building.
In this stage of _IndoorMapConstruction_, we segment the trajectories, each trajectory segment might contain multiple line segments. Then, we cluster the trajectory segments together to detect their corridors, ways, and rooms.
Our algorithm is based upon a modified and improved [TRACLUS](http://hanj.cs.illinois.edu/pdf/sigmod07_jglee.pdf) trajectory segmentation and clustering algorithm. In our modified TRACLUS we use our own distance function, and not the one that was suggested in the paper. Its advantage is in allowing the storage of trajectory segments in a smart data-base, which allows querying for "near-by" trajectory segments much faster than the naive O(n^2) method. Exact complexity analysis is yet to be proven, but it is somewhere between O(n^1.5) to O(n) in the usual case, and works much faster than before, according to some testing.  
A wiki page for _IndoorMapConstruction_ **Trajectory Segmentation and Clustering** needs to be written.

1. **Cluster Connectivity** [future work]  
Upon clustering, we will detect overlapping clusters to build a skeleton of the floor. Along with cluster shape evaluation, an indoor map of the building will be produced.

### Latest Results:  
Clustering Example of a "W" shaped building:
![alt text](https://github.com/eyalw711/IndoorMapConstruction/blob/master/Docs/clustering_21Trajs_18eps_8MinLns.png "Clustering Results")  
The bold lines are the convex hull surrounding all the line segments of a cluster. The segments themselves are the dashed lines inside.
In this image the clustering was done on 21 randomly simulated trajectories of 60 fixes each inside the "W" shaped building.