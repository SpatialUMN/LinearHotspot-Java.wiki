## Problem Statement  
**Given:**
1) A spatial network G = (N, E) with a set of geo-referenced activities A, each if which is associated with an edge.
2) A density ratio threshold,  θ<sub>λ
3) A p-value threshold, θ<sub>p</sub> and the corresponding number of Monte Carlo simulations needed, m,

**Find:**    
All shortest paths r ∈ R with λ<sub>r</sub>≥ θ<sub>λ</sub>, p-value ≤  θ<sub>p

**Objective:**  
Computational efficiency

**Constraints:**
1) r<sub>i</sub> ∈ R is not a sub-path of r<sub>j</sub> ∈ R for ∀r<sub>i</sub>, r<sub>j</sub> ∈ R
where r<sub>i</sub> ≠ r<sub>j</sub>,
2) ∀r<sub>i</sub>  ∈ R is not shorter than a minimum distance (φ)
threshold θ<sub>φ</sub>
3) Correctness and completeness  

## Basic Concepts 

#### Definition 1.    
_A spatial network G =(N,E) consists of a node set N and an edge set E, where each element n in N is associated with a pair of real numbers (x,y) representing the spatial location of the node in euclidean space [20]. Edge set E is a subset of the cross product N x N. Each element e = (n<sub>i</sub>, n<sub>j</sub>) in E is an edge that joins node n<sub>i</sub> to node n<sub>j</sub>._

![Fig.1](https://github.com/SpatialUMN/LinearHotspot-Java/blob/master/image/1.png)  Fig.1

Fig. 1 shows an example of a spatial network where circles represent nodes and lines represent edges. A road network is an example of a spatial network where nodes represent street intersections and edges represent streets.


#### Definition 2.
 _An activity set A is a collection of activities. An activity a ∈ A is an object of interest associated with only one edge e ∈ E and has a location in euclidean space._  

In transportation planning, an activity may be the location of a pedestrian fatality; in crime analysis, an activity may be the location of a theft. Some of the edges in Fig. 1 are associated with a number of activities (e.g., edge <N<sub>1</sub>,N<sub>2</sub>> has four activities).


#### Definition 3.  
_The activity coverage inside a path, a<sub>p</sub>, is the number of activities on p. The activity coverage outside p is |A| - a<sub>p</sub>, where |A| is the total number of activities in the spatial network, G._   

For example, in Fig. 1, the activity coverage inside path <A<sub>9</sub>,N<sub>5</sub>,A<sub>8</sub>,N<sub>2</sub>,A<sub>5</sub>,A<sub>6</sub>> is 4 whereas the activity coverage outside this path is 10 - 4 = 6.


#### Definition 4.  
_The weight inside a path, wp, is the sum of weights of all edges in p. The weight outside p is |W| - w<sub>p</sub>, where |W| is sum of weights of all edges in G. In transportation planning, weight may represent distance or travel time of the path._   

In Fig. 1, the weight inside <A<sub>9</sub>;N<sub>5</sub>,A<sub>8</sub>,N<sub>2</sub>,A<sub>5</sub>,A<sub>6</sub>> is 1.75 whereas the weight outside this path is 7 - 1.75 = 5.25.


![Fig.4](https://github.com/SpatialUMN/LinearHotspot-Java/blob/master/image/4.PNG)  

#### Definition 5.  
_The density ratio of path p,_
![density_ratio](https://github.com/SpatialUMN/LinearHotspot-Java/blob/master/image/density_ratio.PNG)  [9], [12].  
The density ratio of path p, λ<sub>p</sub> is the ratio of the activity density inside path p, a<sub>p</sub> / w<sub>p</sub> to the activity density outside p, |A|-a<sub>p</sub> / |W|-w<sub>p</sub>. Fig. 4 lists 3 shortest paths from Fig. 1, namely <A<sub>9</sub>,A<sub>6</sub>>, <A<sub>4</sub>,A<sub>10</sub>>, and <A<sub>1</sub>,A<sub>7</sub>>. Path <A<sub>9</sub>,A<sub>6</sub>> contains activities A9, A8, A5 and A6 and has a weight of 1.75, hence its density is 4/1.75 while the density outside is (10-4) / (7-1.75). Therefore, the density ratio of path <A<sub>9</sub>,A<sub>6</sub>>  is 4÷1.75/(10-4)÷(7-1.75) = 2. By similar calculation, path <A<sub>4</sub>,A<sub>10</sub>> has a density ratio of
1.42 and path <A<sub>1</sub>,A<sub>7</sub>> has a density ratio of 14.    

The reason why we use density ratio as the test statistic in this paper is two-fold. First, density ratio is in a family of metrics inspired from the hypothesis test in which the null hypothesis is “the density inside and outside a path are
equal” while the alternative hypothesis is “the density inside a path is larger than outside”. These metrics are
largely used in hotspot detection literature [7], [9], [21] and follow three properties [7]: (1) Given a fixed weight, the
metric increases monotonically with activity coverage. (2) Given a fixed activity coverage, the metric decreases monotonically with weight. (3) Given a fixed ratio of activity coverage to the weight, the metric increases monotonically with the weight. Any metrics that follow these properties (e.g., log likelihood ratio [9]) can be directly applied in the proposed approaches without any algorithmic changes. Second, among these metrics, density ratio is widely used in
the literature that deals with activities associated with spatial networks [12]. We use density ratio to make it easier to
compare the proposed algorithms with the literature. 


#### Definition 6.   
_An active edge is an edge e ∈ E that has 1 or more activities. An active node is a node u joined by an active edge. An inactive node is a node that is not joined by any active edges._

#### Definition 7.   
_An Active node is a node n ∈ N that at least one of its incident edges has 1 or more activities._

Edges <N<sub>1</sub>,N<sub>2</sub>> and <N<sub>2</sub>,N<sub>3</sub>> in Fig. 1 are active edges because they each have at least one activity, and nodes N1, N2, N3, N5, N6, and N7 are all active nodes because they are all joined by active edges. By contrast, Node N4 is an inactive node because it is not joined by any active edges.


#### Definition 8.   
_A super-path of path p is any path sp that contains p, where sp is a subset of G. A sub-path is a path making up part of the super-path._  

For example, in Fig. 1, <N<sub>1</sub>,N<sub>2</sub>,N<sub>5</sub>,N<sub>6</sub>> and <N<sub>1</sub>,N<sub>2</sub>,N<sub>5</sub>,N<sub>7</sub>> are super-paths of <N<sub>1</sub>,N<sub>2</sub>,N<sub>5</sub>>. Conversely, <N<sub>1</sub>,N<sub>2</sub>,N<sub>5</sub>> is a sub-path of <N<sub>1</sub>,N<sub>2</sub>,N<sub>5</sub>,N<sub>6</sub>>.

> [7] D. B. Neill and A. W. Moore, “Rapid detection of significant spatial clusters,” in Proc. 10th ACM SIGKDD Int. Conf. Knowl. Discovery Data Mining, 2004, pp. 256–265.  
[9] M. Kulldorff, “A spatial scan statistic,” Commun. Statist.-Theory Methods, vol. 26, no. 6, pp. 1481–1496, 1997.  
[12] V. P. Janeja and V. Atluri, “Ls 3: A linear semantic scan statistic technique for detecting anomalous windows,” in Proc. ACM Symp. Appl. Comput., 2005, pp. 493–497.  
[20] S. Shekhar and D. Liu, “CCAM: A connectivity-clustered access method for networks and network computations,” IEEE Trans. Knowl. Data Eng., vol. 9, no. 1, pp. 102–119, Jan./Feb. 1997.  
[21] Y. Zheng, H. Zhang, and Y. Yu, “Detecting collective anomalies from multiple spatio-temporal datasets across different domains,” presented at the 23rd Int. Conf. Advances Geographic Inf. Syst., Seattle, USA, 2015.