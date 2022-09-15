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
The reason behind this is that we are removing all the road candidates with toll when building the route. More specifically, in /routing/index_graph.cpp, we are enabling the avoid mechanisms by conditionally return early in IndexGraph::GetNeighboringEdges() and IndexGraph::GetSegmentCandidateForRoadPoint():

```
if (!road.SuitableForOptions(m_avoidRoutingOptions))
    return;
```

Consequently, roads of the type to avoid will never be taken into consideration for route building, thus making it impossible to generate routes when some specific roads are unavoidable.
### Solution
In order to cope with this problem, we came up with the idea of quantifying the avoid routing options. In other words, we take the roads of target type into consideration, but we add extra weight to them. We removed the "candidate dropping" process mentioned above in IndexGraph::GetNeighboringEdges() and IndexGraph::GetSegmentCandidateForRoadPoint() and we added some conditional statements to CalcSegmentWeight() overrides in edge_estimator.cpp. Below is the example for pedestrian estimator:

```
  double CalcSegmentWeight(Segment const & segment, RoadGeometry const & road, Purpose purpose) const override
  {
    double result = CalcClimbSegment(purpose, segment, road, GetPedestrianClimbPenalty, this->GetStrategy());

    if (purpose == EdgeEstimator::Purpose::Weight)
    {
      if (!road.SuitableForOptions(EdgeEstimator::GetAvoidRoutingOptions()))
      {
        result += (24 * 60 * 60);
      }
    }

    return result;
  }
```

EdgeEstimator::GetAvoidRoutingOptions() is a new method added to the EdgeEstimator class. In the new implementation, we make the EdgeEstimator  to hold the current "state" of avoid routing options. This is done by adding a new member variable "Routing Options m_avoidRoutingOptions" and its corresponding methods. As a result, when estimating the road weight in the route building process, the modified edge estimator can check the current avoid routing options and add extra weight to the results of calculations.

In addition, how is this member variable initialized? In fact, the preparations for this start before the entire route calculations begin. More specifically, the state of EdgeEstimator is set before calling router->CalculateRoute() in async_router.cpp:

```
RoutingOptions const routingOptions = RoutingOptions::LoadCarOptionsFromSettings();
router->SetEstimatorOptions(routingOptions.GetOptions());
```

Note that "SetEstimatorOptions" is a new method added to IndexRouter for setting the state of its member variable m_estimator.<br/><br/>
<img width="655" alt="new_avoid_toll" src="https://user-images.githubusercontent.com/53326572/190319944-b7b3580e-5f0c-40b7-aefc-d0604bbcc56c.png"><br/>
With the new implementation, the router can still generate routes when we cannot completely avoid a specific type of road. Nevertheless, the route generated minimizes the number of target road type encounters. In this case, as you can see in the figure above, the route takes a detour such that only one charge is needed halfway (which is two if we do not select "avoid toll roads").<br/><br/>
### Rationale
Why we are making the EdgeEstimator to hold the state of current avoid routing option? This is because the weight calculations for candidate roads happen here. We do not need to implement any additional message passing mechanism before calling CalcSegmentWeight(). Furthermore, there is a one-to-one mapping between IndexRouter and EdgeEstimator (m_estimator is the unique member variable of IndexRouter). So, we do not need to worry about the avoid routing option state in our weight calculations is out of sync with the router.

Why we are only considering the during the number of toll charges in case the cost of one toll road can be higher than multiple toll roads combined? Well, this issue has been [discussed before](https://github.com/organicmaps/organicmaps/issues/1236). Different countries have different regulations and we have not come up with a universal idea especially when OSM may not even have the corresponding data.
### Future Improvements
As you can see in the earlier section, the "extra weight" value we added to the road to avoid is quite arbitrary: "24 * 60 * 60" -- the time of a day. The logic behind this is straightforward: we are trying to make the weight of roads to avoid "large." But how large? This is probably a question worth further discussions. Maybe we can some dynamic road condition analyses mechanisms here so different roads to avoid have different weights.

## Feature 2: The Routing Strategy Feature and Shortest Path
### Problem
As stated in the project idea: "The primary limitation of Organic Maps is that only one route variant can be provided by the planner." So, apart from building the fastest route, we also need to have some other routing strategies. The easiest one is "shortest path."
### Solution