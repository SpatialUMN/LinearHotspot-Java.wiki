Urban computing aims to handle the major issues that cities face by using computational techniques. Seven major urban
computing categories are urban planning, transportation, environment, energy, social, economy, and public safety
and security [1]. Our proposed work focuses on discovering the statistically significant linear hotspots on road networks
to address the issues associated with two of these application domains namely transportation planning and public
safety and security.

To illustrate the applicability of significant linear hotspot discovery, we focus on the problem of discovering significant concentrations of pedestrian fatalities in a transportation network. According to a recent policy report, more
than 47,700 pedestrians were killed in the United States from 2000 to 2009 [2], and more than 688,000 pedestrians
were injured over the same time period, which is equivalent to a pedestrian being struck by a vehicle every 7 minutes.
Pedestrian fatalities have increased in many places, including 15 of the country’s largest metro areas, even as overall
traffic deaths have fallen [2].

Domain experts attribute pedestrian fatalities largely to the design of streets, which have been engineered for speeding traffic with little or no provision for people on foot, in wheelchairs or on bicycles [2]. Daily activities have shifted
away from city streets towards higher speed arterials. This has resulted in more than half of fatal pedestrian crashes
occurring on these wide, high capacity and high-speed thoroughfares. Typically designed with four or more lanes and
high travel speeds, arterials are not built with pedestrians in mind (Fig. 2a). They lack sidewalks, crosswalks (or have
crosswalks spaced too far apart), pedestrian refuges, street lighting, and school and public bus shelters [2].


![Fig.2a](https://github.com/SpatialUMN/LinearHotspot-Java/blob/master/image/2a.png) Fig.2a
      

This lack of basic infrastructure can be lethal. For example, forty percent of fatalities occurred where no crosswalk was
available [2]. Fig. 2c shows a map of pedestrian fatalities that occurred on Orange County roads from 2000 to 2009. 

![Fig.2c](https://github.com/SpatialUMN/LinearHotspot-Java/blob/master/image/2c.png) Fig.2c

Transportation planners and engineers need tools to assist them in identifying which frequently used road segments/stretches pose statistically significant levels of risk for pedestrians and consequently should be redesigned. A promising way to effectively discover such road segments/stretches raises from the availability of the large amount of fatality data and corresponding data analysis approaches [1]. Road segments/stretches that pose significant risks to pedestrians may be conceptualized as linear concentrations because the generation model of pedestrian fatalities is inherently linear, i.e., they occur on roads. This paper presents an approach for identifying statistically significant linear concentrations of activities such as pedestrian fatalities in a spatial network.

If traditional hotspot discovery is used (e.g., circular hotspot detection), the government can just fix the hotspots for
the pedestrian. However, often such hotspots do not occur on a circular area and the fix of those hotspot locations
requires a road to be analyzed for structural mistakes by the transportation planners. The Minnesota Department of
Transportation proposes that building lane separators for pedestrian sidewalks, bicycles and motorcycles along roads
illustrated in Fig. 2b as a way to decrease the risk of traffic accidents [3]. In addition, lack of barriers between opposite traffic on specific parts of highways may lead to severe traffic accidents. For example, since Spring 2015, there were two fatal traffic accidents occurred on Minnesota Highway 280 at similar locations. The cars that lost control went to the flowing traffic on the opposite side since no barriers were in between along the highway segment [5].


![Fig.1](https://github.com/SpatialUMN/LinearHotspot-Java/blob/master/image/1.png) Fig.1

Traditional network-based techniques which consider edges atomic face a fundamental limitation in dealing with
very long edge with a dense cluster of activities at one end of the edge. These techniques may either fail to capture the
precise locations of the hotspots on such edges or even completely miss the hotspots. For example in Fig. 1, <N1, N2> is
an edge whose activities are densely clustered near N2 (i.e., A1, A2, A3, A4). Traditional techniques may capture <N1, N2>
as a hotspot, however, the precise location which is actually <A1, A4> is not captured. In worse case, suppose the concentration of <A1, A4> exceeds the threshold but the overall concentration of the entire path <N1, N2> does not since it is compromised by the empty end <N1, A1>, this hotspot will be completely missed. To address this limitation, domain experts introduces dynamic segmentation which segments edges into sub-edges at each activity. This paper investigates dynamic segmentation in order to evaluate if paths between activities are hotspots. For example, <A1, A4> will be returned as a hotspot with a more precise location than <N1, N2> returned by the traditional techniques. In the other case that <N1, N2> is not qualified as a hotspot,<A1, A4> may also be return as a hotspot.

Linear hotspot discovery can also be applied to other application domains. Certain types of crimes (e.g., assaults, street robbery) may form hotspots on transportation networks that represent roads needing more attention from police departments [4]. In addition, water quality changes on river networks may form hotspots that represent bursts of pollution [6].


> [1] Y. Zheng, L. Capra, O. Wolfson, and H. Yang, “Urban computing: Concepts, methodologies, and applications,” ACM Trans. Intell. Syst. Technol., vol. 5, no. 3, pp. 38:1–38:55, 2014.  
[2] M. Ernst, M. Lang, and S. Davis, “Dangerous by design: Solving the epidemic of preventable pedestrian deaths,” presented at the Transp. America: Surface Transp. Policy Partnership, Washington, DC, USA, 2011.  
[3] M. D. of Transportation, “Bicycle and pedestrian safety initiative,” (2016). [Online]. Available: http://www.minnesotatzd.org/events/breakfasts/documents/bike_ped_initiatives.pdf  
[4] Fatality analysis reporting system (FARS) encyclopedia, National Highway Traffic Safety Administration (NHTSA), (2014). [Online]. Available: ftp://ftp.nhtsa.dot.gov/fars/  
[5] A. News, “Minneapolis man killed in crash on I-94 at highway 280,” (2016). [Online]. Available: http://kstp.com/news/
interstate-94-highway-280-fatal-crash/4094871/  
[6] D. Matthews, S. Effler, C. Driscoll, S. O’Donnell, and C. Matthews, “Electron budgets for the hypolimnion of a recovering urban lake, 1989–2004: Response to changes in organic carbon deposition and availability of electron acceptors,” Limnology Oceanography, vol. 53, pp. 743–759, 2008