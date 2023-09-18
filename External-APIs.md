# Solarman API

# Weather API (TBD)
The WeatherService class is a Dart class designed to facilitate the retrieval of weather information using the WeatherAPI.com API. This class encapsulates the logic required to make HTTP requests to the API, parse the JSON response, and extract specific weather-related data, such as temperature, condition, and cloud cover percentage.

Here, we provide a wiki-style explanation of the key components and functionalities of the WeatherService class:

Class Overview:

Name: WeatherService
Purpose: To fetch weather data for a specified location using the WeatherAPI.com service.
Constructor: Accepts the WeatherAPI.com API key as a parameter.
Class Components:

apiKey (String): This class property stores the WeatherAPI.com API key, allowing you to configure the API key when initializing an instance of the WeatherService class.

getWeather(String location) async: This method is responsible for fetching weather data for a specified location. It performs the following actions:

Constructs the API URL by combining the base URL and the API key with the provided location.
Makes an HTTP GET request to the constructed URL using the http package.
Handles the HTTP response, checking for a status code of 200 (OK) to ensure a successful request.
If the response is successful, it parses the JSON data from the response body.
Extracts specific weather information, including temperature in Celsius, condition text, and cloud cover percentage from the parsed JSON data.
Organizes the extracted information into a Map<String, dynamic>.
Returns the Map containing weather information if the request is successful.
Throws an exception if the request fails.

Notes:

Replace 'your_api_key_here' with your actual WeatherAPI.com API key when initializing the WeatherService instance.
The method getWeather can be integrated into a Flutter app to display weather information to users.
This WeatherService class simplifies the process of accessing weather data from the WeatherAPI.com service and can be a valuable tool for developers working on weather-related applications and services.

# Loadshedding API (TBD)