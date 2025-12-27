# Weather

I have configured a call to weatherAPI that for provided location returns all the data regarding weather conditions for that location. Then, based on that data I have went through some parameters I deemed fitting for whether user should run (extremes in temperature, rain, wind, visibility) and gave weighted scores for each of these parameters.

For example: in extreme temperature conditions, like >35 degrees Celsius(to reduce risk of heat stroke) or less than zero degrees Celsius(because of risk of ice on the trails) I have given those weight of 0, for subideal temperatures the weight is 0.5 and ideal conditions are 1.

In the end all the weather data is summed up and then based on score I have decided that score less than 1.5 indicates conditions that are really not suited for running outside, and system recommends running inside, score between 1.5 and 2.5 indicates user should run outside but warns that conditions are not ideal, and all other cases say user should run outside.

# User data

Right now this page is subject to change as it asks users questions on their condition and past runs to recommend whether the user should run, but I will probably implement a method for checking from health data of other apps to decide users run score.

# Finding a route

The current idea is next: 
Im creating a circle in a certain radius in which I will call OSM API to fetch all runnable/walkable routes in that radius. In that circle I'm adding all paths to a graph that has current node and its options of traversal, that is actually two closest nodes to it and their distances. That graph is used to find all routes using BFS, and adding all possibilities that are equal to wanted distance.

Right now I have come across an issue of too many possible routes. When fetching from OSM in a place that has many roads: e.g. capital city Belgrade, the search takes too long and takes up too much memory so it causes StackOverflow.

<img width="706" height="680" alt="image" src="https://github.com/user-attachments/assets/eec20eb1-f3d3-470e-b0c5-cdb2619e86ae" />


