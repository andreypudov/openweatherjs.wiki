Welcome to the OpenWeatherJS wiki!
OpenWeatherJS is a JavaScript library that lets you retrieve weather data. It uses the API from OpenWeatherMap.org
This library was created by [Andrey Pudov](http://andreypudov.com) & [Oskar Mendel](http://oskarmendel.me)

This wiki will be a place where we explain how to use this library yourself.

# Resources

# Installing
Download the latest version here:
* [https://github.com/andreypudov/OpenWeatherJS/tree/master/build](https://github.com/andreypudov/OpenWeatherJS/tree/master/build)

Then include the library in your project:
`<script src='../pathToFile/OpenWeatherJS.js'></script>`

If you want the full repository including tests you can clone the entire repository:
* [https://github.com/andreypudov/OpenWeatherJS](https://github.com/andreypudov/OpenWeatherJS)

# Using
### Initialising
When initialising the library we are calling the options class that stores data required for our API Calls. For every call to OpenWeatherMap you need an API Key which you can retrieve if you register at their site. 
In this piece of code we are setting the Key the library should use for calls to the API and also which units the temperature should be counted in. Default is Kelvin.
```
    var options = OpenWeatherJS.Options.getInstance();
    options.setKey('2de143494c0b295cca9337e1e96b00e0');
    options.setUnits(OpenWeatherJS.Units.DEFAULT);
```
### Choosing a target location
When getting the weather report the library needs to know which location it should retrieve the reports for. We choose a location by creating a new Location object.
```
var location = new OpenWeatherJS.Location.getByName('London','UK');
```
Location can also be set by calling getById, getByCoordinates and getByZip. A full supported city list can be downloaded at http://openweathermap.org/current

### Getting the current weather
When getting the current weather you are getting the weather through an asynchronous call, that means you do not know when the request will be returned back, thats why we have to use a callback function. The second callback functions is the one called when an error occur calling the API:
```
var report = OpenWeatherJS.CurrentWeather.getWeather(location, 
        function(entry, request) {
            //API Call success

            OpenWeatherJS.WeatherCondition[entry.getWeatherCondition()]
            entry.getWeatherDescription();
            entry.getWeatherIconId();

            entry.getTemperature();
            entry.getPressure();
            entry.getHumidity();

            entry.getMinimum();
            entry.getMaximum();

            entry.getSeaLevelPressure();
            entry.getGroundLevelPressure();

            entry.getWindSpeed();
            entry.getWindDirection();

            entry.getCloudiness();
            entry.getRainVolume();
            entry.getSnowVolume();

            entry.getLocation().getId();
            entry.getLocation().getName();
            entry.getLocation().getLatitude();
            entry.getLocation().getLongitude();
            entry.getLocation().getCountry();

            entry.getTime();
        }.bind(this), 
        function(request, message) {
            //API Call Failed
        }.bind(this));
```
All the values here can be used however you want. Now you have the current weather data for the specified location and inside this callback function you could for example make a jQuery statement that for example adds the temperature to a paragraph.

### Getting weekly forecast
You might not only want to retrieve the current weather but display a weather forecast for the upcoming week. We have got that covered to and its just as simple as working with the current weather. The only difference is that the returned entry is not an WeatherEntry object that we can directly call like entry.getTemperature() entry is now returned as an Array of WeatherEntries. 
```
var report = OpenWeatherJS.CurrentWeather.getWeather(location, 
        function(entry, request) {
            //API Call success

            //getReport()[0] returns the first WeatherEntry in the report.
            entry.getReport()[0].getWeatherDescription();
            entry.getReport()[0].getWeatherIconId();

            entry.getReport()[0].getTemperature();
            entry.getReport()[0].getPressure();
            entry.getReport()[0].getHumidity();

            entry.getReport()[0].getMinimum();
            entry.getReport()[0].getMaximum();

            entry.getReport()[0].getSeaLevelPressure();
            entry.getReport()[0].getGroundLevelPressure();

            entry.getReport()[0].getWindSpeed();
            entry.getReport()[0].getWindDirection();

            entry.getReport()[0].getCloudiness();
            entry.getReport()[0].getRainVolume();
            entry.getReport()[0].getSnowVolume();

            entry.getReport()[0].getLocation().getId();
            entry.getReport()[0].getLocation().getName();
            entry.getReport()[0].getLocation().getLatitude();
            entry.getReport()[0].getLocation().getLongitude();
            entry.getReport()[0].getLocation().getCountry();

            entrygetReport()[0]..getTime();

           //We can also select a specific day of the week (Day 0-6) and get all entries from that day
           dayEntries = entry.getByDay(1);

           //Looking at the time for all entries in the first day of the week.
           for (var x = 0; x <= dayEntries.length-1; x++) {
               dayEntries[x].time
           }

        }.bind(this), 
        function(request, message) {
            //API Call Failed
        }.bind(this));
```
So you can also look at specific days by calling entry.getDay(). Remember the entry i used for this example is not the same object as in the current weather example. This entry is a WeatherReport (An Array of WeatherEntries) and the one in current weather is one WeatherEntry.