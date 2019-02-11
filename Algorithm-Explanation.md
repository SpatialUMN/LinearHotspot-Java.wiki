## Dynamic Segmentation
Our approach resolves statistically significant routes to the sub-edge level (i.e., routes between activities). This requires a model called dynamic segmentation. Intuitively, it modifies the traditional network structure such that new nodes are formed at the locations of activities and new edges are added to connect these nodes.

***

> **Algorithm 1**. Dynamic Segmentation  
> **Input**:    
1)A spatial network G = (N,E) with a set of geo-referenced activities with point locations on network nodes or edges and weight function w(u, v) > 0 for each edge e = (u, v) ∈ E (e.g., network distance)    
> **Output:**  
A dynamically segmented spatial network Gs derived from G    
> **Algorithm:**  
> 1: **for each** edges e ∈ G with a > 0 activities **do**  
2: Split e into a nodes, n<sub>a</sub>, and a + 1 edges, e<sub>a</sub>  
3: update weights of e<sub>a</sub> based on coordinates of activities  
4: _dynamicNodes_ <- n<sub>a</sub>, _dynamicEdges_ <- e<sub>a</sub>

***


The pseudocode in Algorithm 1 shows the process of dynamic segmentation. All the edges with a activities (where
a > 0) are split into a nodes and a + 1 edges (line 2). For clarification, in this model, the nodes before segmentation
are referred to as static nodes, while the newly formed nodes, which are essentially activities, are referred to as dynamic nodes. The weights of the newly formed edges in the dynamically segmented network are then updated based on the distance between activities (line 3). In other words, the weight of the dynamic edge formed between activity x and activity y will be updated to the distance between these two activities. Dynamic nodes are stored in _dynamicNodes_, and newly formed edges are stored in _dynamicEdges_ (line 4).

## Naive Significant Route Miner
Algorithm 2 presents the pseudocode for the SRM_Naive approach. The basic idea behind the algorithm is to find all statistically significant shortest paths in the dynamically segmented spatial network whose density ratio exceeds the threshold θ<sub>λ</sub>, under the constraint that the shortest paths returned are not sub-paths of any other path in the output. Algorithm 2 proceeds by calculating all-pairs shortest paths, P, in the spatial network (Line 2). Line 3 evaluates each shortest path in P to determine if it meets the given θ<sub>λ</sub> to form a Candidates set. In line 4, the statistical significance of each shortest path in Candidates is evaluated and the significant routes are stored in _SigRoutes_. In order to assess statistical significance, all shortest paths in each of the m simulated graphs are used to calculate the p-value. In line 5, all paths in _SigRoutes_ that are not sub-paths of any other path in _SigRoutes_ are returned, and the algorithm terminates. The purpose of returning significant routes that are not sub-paths of any other path is to improve solution quality. For example, if <N<sub>1</sub>,N<sub>2</sub>> and <N<sub>1</sub>,N<sub>2</sub>,N<sub>3</sub>> are both found to be significant, only <N<sub>1</sub>,N<sub>2</sub>,N<sub>3</sub>> is returned.

***
> **Algorithm 2.** Naive Significant Route Miner Algorithm  
> **Input:**   
1)A spatial network G = (N,E) with a set of geo-referenced activities with point locations on network nodes or edges and weight function w(u, v) > 0 for each edge e = (u, v) ∈ E (e.g., network distance),  
2)A density ratio (λ) threshold, θ<sub>λ</sub>,  
3)A p-value threshold, θ<sub>p</sub>,  
4)m, indicating the number of Monte Carlo simulations,  
5)A minimum distance (φ) threshold θ<sub>φ</sub>   
> **Output:**   
All routes r ∈ R with λ<sub>r</sub> ≥ θ<sub>λ</sub>,φ<sub>r</sub> ≥ θ<sub>φ</sub> and p-value significance level  
**Algorithm:**  
1: G<sub>DS</sub> <- dynamically segment G  
2: [Step 1:] P <- calculate all-pairs shortest paths in G<sub>DS</sub>  
3: [Step 2:] _Candidates_ <- paths in P having λ ≥ θ<sub>λ</sub> and φ ≥ θ<sub>φ</sub>   
4: [Step 3:] _SigRoutes_ <- significant paths in _Candidates_ using m Monte Carlo simulations  
5: [Step 4:] **return** paths that are not sub-paths of any other path in _SigRoutes_

***
## Neighbor Node Filter

The idea behind the neighbor node filter is to obtain the shortest path between a pair of activities by stitching
together a shortest path between two static nodes in the original network (i.e., the network before dynamic segmentation)
with paths between the activities and the static nodes. Due to the activity shuffle, the dynamically segmented spatial network changes during each Monte Carlo simulation trial, which requires computing all-pairs shortest paths in each trial. In addition, since activities are considered as dynamic nodes in the dynamically segmented spatial networks, the cost for allpairs shortest path computing gets higher than it would in the original network. Neighbor node filter reduces the computational cost in two ways. First, since the network does not change during Monte Carlo simulation trials, allpairs shortest paths only need to be computed once. Second, only shortest paths between static nodes need to be computed. The pseudocode for the neighbor node filter can be found in Algorithm 3. The algorithm first computes all-pairs shortest paths between static nodes of the original spatial network (line 1). Then, the algorithm seeks to avoid directly calculating all-pairs shortest paths between activities. Instead it determines these paths by stitching together shortest paths between static nodes in the original network P<sub>N<sub>A</sub></sub> with paths between activities and the start and end of paths in P<sub>N<sub>A</sub></sub> (lines 2–5). To determine the exact shortest path for each pair of activities, it needs to find the shortest one from up to 4 stitched together paths. An illustrative example of this step is shown in next paragraph. In the Monte Carlo simulations, the original network never changes since only activities are shuffled. Therefore, only distances between each pair of activities need to be computed; there is no need to recompute all-pairs shortest paths (line 7).

***
> **Algorithm 3**. Significant Route Miner using the Neighbor Node Filter and Monte Carlo simulation speedup (SRM_NN)  
**Inputs and Outputs are the same as SRM_Naive**  
**Algorithm:**  
{Step 1: Calculate shortest paths between activities}  
1: P<sub>N<sub>A</sub></sub> <- shortest paths between active nodes in G  
2: **for each** a<sub>i</sub> ∈ A **do**  
3: --**for each** a<sub>j</sub> ∈ A **do**  
4: ----P <- shortestpath(x<sub>i</sub>, x<sub>j</sub>) based on combining shortest paths in P<sub>N<sub>A</sub></sub> with the paths between each activity a<sub>i</sub> and a<sub>j</sub> and the nodes of their original edge  
5: P <- shortest paths between all pairs of activities    
6: Step 2 the same as SRM_Naive  
7: Step 3 use Monte Carlo Speedup with reuse of P<sub>N<sub>A</sub></sub> in each trial  
8: Step 4 the same as SRM_Naive  

***
