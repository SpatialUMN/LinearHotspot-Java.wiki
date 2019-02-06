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


![](https://github.com/SpatialUMN/ LinearHotspot-Java/image/2a.png       )
      

This lack of basic infrastructure can be lethal. For example, forty percent of fatalities occurred where no crosswalk was
available [2]. Fig. 2c shows a map of pedestrian fatalities that occurred on Orange County roads from 2000 to 2009. Transportation planners and engineers need tools to assist them in identifying which frequently used road segments/stretches pose statistically significant levels of risk for pedestrians and consequently should be redesigned. A promising way to effectively discover such road segments/stretches raises from 
***
the availability of the large amount of fatality data and