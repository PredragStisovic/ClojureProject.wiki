# Weather

I have configured a call to weatherAPI that for provided location returns all the data regarding weather conditions for that location. Then, based on that data I have went through some parameters I deemed fitting for whether user should run (extremes in temperature, rain, wind, visibility) and gave weighted scores for each of these parameters.

For example: in extreme temperature conditions, like >35 degrees Celsius(to reduce risk of heat stroke) or less than zero degrees Celsius(because of risk of ice on the trails) I have given those weight of 0, for subideal temperatures the weight is 0.5 and ideal conditions are 1.

In the end all the weather data is summed up and then based on score I have decided that score less than 1.5 indicates conditions that are really not suited for running outside, and system recommends running inside, score between 1.5 and 2.5 indicates user should run outside but warns that conditions are not ideal, and all other cases say user should run outside.

# User data

Right now this page is subject to change as it asks users questions on their condition and past runs to recommend whether the user should run, but I will probably implement a method for checking from health data of other apps to decide users run score.

# Finding a route