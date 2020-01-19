## Welcome to the CWeather wiki!

I created this project to interact with the DarkSky.net API.

DarkSky is a popular weather application on Android and iOS devices where users can log in and report local weather information from their phone. 
This 'hyper local' weather has drawn a large following.

The DarkSky team makes their data available through a free API.

https://darksky.net/dev

The response is a JSON object described in the code section of this wiki. 

## Goals

My goal with this project is to learn how to use .NET Core to send API calls, map the response to a model and persist the data in a SQL Server database. 

Additionally, I used this application to implement an insertion sort algorithm on a 2-dimensional list. 

## Use Case

While the world does not need another console application, I decided this was the best choice.

Here in Cleveland, the weather changes constantly and I always wonder "wasn't warm last week?" or "it hasn't snowed a lot", "when was it 70 degrees last?"

This application will save DarkSky's comprehenive weather data in a SQL Server database each time the app runs and allows me to search it based on a growing list of criteria. 

## Home Screen:
`Welcome to the Weather App. Here is the current weather:`
`The current temprature is 16.76 with a dew point of 14.6 and humidity of 0.91`
`Daily Summary: Mixed precipitation today through Saturday.`
`Current Precip Probability: 0`
`The current wind speed is: 17.22 mph with gusts up to 25.94 mph out of the North East`
`The nearest storm is 5 miles away and moving to the North East`
`Almanac information: `
 `Sunrise: 1/19/20 7:50:00 AM `
 `Sunset: 1/19/20 5:27:00 PM`

 `Moon Phase: 0.84`


 `Please Select an option:`
`1: 7 Day Forecast 	 2: Historical Weather (in development) 	 e: exit the program`

 