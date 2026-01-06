# Weather

I have configured a call to weatherAPI that for provided location returns all the data regarding weather conditions for that location. Then, based on that data I have went through some parameters I deemed fitting for whether user should run (extremes in temperature, rain, wind, visibility) and gave weighted scores for each of these parameters.

For example: in extreme temperature conditions, like >35 degrees Celsius(to reduce risk of heat stroke) or less than zero degrees Celsius(because of risk of ice on the trails) I have given those weight of 0, for sub-ideal temperatures the weight is 0.5 and ideal conditions are 1.

In the end all the weather data is summed up and then based on score I have decided that score less than 1.5 indicates conditions that are really not suited for running outside, and system recommends running inside, score between 1.5 and 2.5 indicates user should run outside but warns that conditions are not ideal, and all other cases say user should run outside.

# User data

The first and naive approach I had was asking users how they felt, how much they ran during their last run, and if they had any pain. Then, my professor nudged me in a right direction with a sentence: "User would really like if they never had to type anything at all and the application could read their mind", and that is where it clicked for me. 

I had an idea of fetching data of smart devices like watches and other tech, and use that data for my app, but that required two seperate native applications for both IOS and Android, which I could not afford neither money or time wise, so I came up with a better idea. 

The most popular running application in the world for runners already collects the data I need, and that is Strava. Strava is equivalent of Instagram but for runners, they can share their runs, where and when they ran, how long, and it even collects their HR data from smart devices  if they choose so. So the best thing I can do is attach to their API and get data from there.

But there was a slight "hurdle". Users have to log in into their Strava account in order for the app to get a token which will fetch their data from the API. As the route searching was my primary goal, and decision on whether user should run was secondary, I decided it was best to split up those two functionalities and notify users that they have to sign in for recommendation but they don't have to if they just want to find a route for running.

In the end the logic is next. User logs in on Strava and just waits for calculation of score that decides whether he should run and what kind of run he should go on, based off of weather conditions and his running metrics.

I have taken into account intensity of last run, amount of times user ran in the last 7 days, and how recently he last ran. In the end all of these scores were given weighs where recency is the most important, as user who already ran in the last 24 hours probably shouldn't force himself on a run again.

_Note: All of these calculations are for the average runner and should not be taken in global. There are runners who can run in much worse conditions than what my decision algorithm forbids, but this is some average value that is generally considered acceptable for run_

# Finding a route

The first idea was as follows: 
I'm creating a circle in a certain radius in which I will call OSM API to fetch all runnable/walkable routes in that radius. In that circle I'm adding all paths to a graph that has current node and its options of traversal, that is actually two closest nodes to it and their distances. That graph is used to find all routes using BFS, and adding all possibilities that are equal to wanted distance.

Right now I have come across an issue of too many possible routes. When fetching from OSM in a place that has many roads: e.g. capital city Belgrade, the search takes too long and takes up too much memory so it causes StackOverflow.

<img width="706" height="680" alt="image" src="https://github.com/user-attachments/assets/eec20eb1-f3d3-470e-b0c5-cdb2619e86ae" />

<img width="859" height="798" alt="image" src="https://github.com/user-attachments/assets/e29c2281-8e74-48b9-aad4-299b87ab3127" />

As you can see, this code goes through all the possible routes in this circle and tries to find routes that have wanted distance. This causes a big mess with thousands upon thousands of nodes it is possible to search through.

Next logical solutions says I need to go to A* algorithm, but that algorithm needs start AND end point and it cannot just search aimlessly. With little thinking I came up with the following ideas...

## Finding points for A* algorithm, and the algorithm itself

### Finding points

What I thought of is this: Considering I am sending the distance of the run as a parameter that creates a circle around a location, why don't I select 4 points along the line of circle where user will run.

That was a naive solution as I came to recognize, and I thought the issue was with my A* algorithm I made, but the actual issue was with the fact that those points may be unreachable. All the nodes are inside the circle but along the line of circle may not be a reachable node at all.

The next logical step is to find nearest node that exists but is close to those 4 points I wanted to search for. Using that logic I easily found 4 points user can run to. Now I just needed to implement A*.

### The A* algorithm

To find the path from one point to another, I needed to decide heuristic I'm going to use, that is, how was I going to decide the distance between current nodes that are to be chosen and the end node. Well the answer was right in front of me and that was the Haversine formula. That is the most famous and accurate formula for calculation of distance between two points on earth, and the formula along with the JavaScript code and the explanation for it can be found on https://www.movable-type.co.uk/scripts/latlong.html. I used this formula and turned it into a Clojure version of my own.

With that I started with open set that contained only start node in the beginning, and closed set that i called came-from to indicate nodes algorithm went through. G score is set to 0 as that is the current traversed path and f score is haversine formula from start to end node as that is the predicted distance between the two.

We first check if the open set is empty and if it is nil is returned. Then, the next part is important, for current node we choose the node with minimal f-score(haversine formula from that node to the end), for all the nodes that weren't visited we assume the score is infinity(as we don't know their distance).

For each neighboring node, we calculate a tentative cost by adding the distance of the connecting edge to the current g-score. If this tentative cost is lower than any previously recorded cost for that neighbor, the algorithm updates the neighbor’s g-score, f-score, and predecessor reference. This process continues until either the target node is reached or the accumulated distance exceeds the user’s requested running distance.

Once the search terminates, the path is reconstructed by following the recorded predecessor links from the final node back to the start node.

This process is repeated for multiple target nodes to generate a set of candidate routes. To introduce variability, a subset of target nodes is selected randomly. All successfully generated routes can then be collected and converted into GPX format, allowing them to be displayed on maps or exported to fitness tracking applications.

The final output includes the user’s starting location, the requested distance, and a list of generated routes, each with its corresponding path and total distance.
