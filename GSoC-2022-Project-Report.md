# Alternative Routes: What, How, and Why
This is the page that documenting the key features developed in the Alternative Routes Project for Organic Maps during GSoC 2022. In this report, the author is going to go through the key features one by one while discussing the problems behind the scene, how we coped with the problems, and why we did it in these ways.

## Feature 1: Quantified Weight Calculations for Avoid Routing Options
### Problem
As some of our users [pointed out](https://github.com/organicmaps/organicmaps/issues/593): Sometimes when a specific toll road is unavoidable, the current "avoid toll roads" option turns useless because no possible routes can be generated based on the current algorithm.<br/><br/>
<img width="1080" alt="original_normal" src="https://user-images.githubusercontent.com/53326572/190036713-0fc6b6bf-48c5-41f1-b441-d7663edc3e8b.png"><br/>
The figure above shows a good example from the user: When trying to reach the southern island in Hong Kong, all the available routes have toll roads.<br/><br/>
<img width="795" alt="original_avoid_fail" src="https://user-images.githubusercontent.com/53326572/190027004-4766106f-d2f0-48d0-8ac4-44c4c994c238.png"><br/>
When "avoid toll roads" option is enabled, no routes can be generated.
<br/><br/>
The reason behind this is that we are removing all the road candidates with toll when building the route. More specifically, in /routing/index_graph.cpp, we are enabling the avoid mechanisms by conditionally return early in IndexGraph::GetNeighboringEdges() and IndexGraph::GetSegmentCandidateForRoadPoint ():

`if (!road.SuitableForOptions(m_avoidRoutingOptions))
    return;`

Consequently, roads of the type to avoid will never be taken into consideration for route building, thus making it impossible to generate routes when some specific roads are unavoidable.
### Solution
In order to cope with this problem, we came up with the idea of quantifying the avoid routing options. In other words, we take the roads of target type into consideration, but we add extra weight to them.