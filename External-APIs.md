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
The LoadSheddingService class is a Dart class designed to interact with the Load Shedding API provided by Eskom. This class encapsulates the logic required to make HTTP requests to the API, retrieve information about load shedding, municipalities, and load shedding schedules, and parse the responses for consumption by a Flutter application.

Here is a detailed wiki-style explanation of the key components and functionalities of the LoadSheddingService class:

Class Overview:

Name: LoadSheddingService
Purpose: To facilitate the retrieval of load shedding information, including status, municipalities, and schedules, from the Eskom Load Shedding API.
Constructor: This class does not require any parameters in its constructor.
Class Components:

baseUrl (String): This class property stores the base URL for the Eskom Load Shedding API, allowing for easy construction of API endpoints.

getStatus() async: This method fetches the current load shedding status. It performs the following actions:

Constructs the API endpoint for getting load shedding status.
Makes an HTTP GET request to the constructed URL using the http package.
Checks the HTTP response status code. If the response status code is 200 (OK), it parses the response body as an integer representing the load shedding status.
If the response is successful, it returns the load shedding status as an integer (0 for no load shedding, 1 for stage 1, etc.).
Throws an exception if the request fails.
getMunicipalities(int provinceId) async: This method retrieves a list of municipalities based on the provided province ID. It performs the following actions:

Constructs the API endpoint for getting municipalities by province ID.
Makes an HTTP GET request to the constructed URL using the http package.
Checks the HTTP response status code. If the response status code is 200 (OK), it parses the response body as a JSON array containing municipality data.
Maps the JSON data to a list of Municipality objects, each representing a municipality with properties such as selected, text (name), and value.
Returns the list of municipalities.
Throws an exception if the request fails.
getLoadSheddingSchedule(int suburbId, int stage, int provinceId, int municipalityTotal) async: This method retrieves the load shedding schedule for a specific suburb, stage, province, and municipality total. It performs the following actions:

Constructs the API endpoint for getting load shedding schedules based on the provided parameters.
Makes an HTTP GET request to the constructed URL using the http package.
Checks the HTTP response status code. If the response status code is 200 (OK), it parses the response body as plain text, where each line represents a schedule entry.
Parses the plain text response into a list of Schedule objects, each representing a day and a list of time intervals.
Returns the list of Schedule objects.
Throws an exception if the request fails.
Class Relationships:

Municipality and Schedule are two related classes used to parse and structure data returned by the API.
Municipality represents a municipality with selected status, name (text), and value properties.
Schedule represents a day and a list of time intervals.
Replace the example parameters with real values as needed.
The LoadSheddingService class can be integrated into a Flutter app to provide load shedding information to users.
This LoadSheddingService class simplifies the process of accessing load shedding data from the Eskom Load Shedding API and can be a valuable tool for developers creating applications related to load shedding information in South Africa.

# ChatGPT
The ChatgptAPI class is a Dart class designed to interact with the OpenAI GPT-3.5 Turbo model's chat completions API. This class encapsulates the logic required to make HTTP requests to the API, send user messages, and receive responses from the GPT-3.5 Turbo model. It is specifically designed to facilitate chat-like interactions with the model, allowing users to send messages and receive model-generated responses.

Here is a detailed wiki-style explanation of the key components and functionalities of the ChatgptAPI class:

Class Overview:

Name: ChatgptAPI
Purpose: To provide an interface for interacting with the OpenAI GPT-3.5 Turbo model's chat completions API.
Constructor: Accepts the OpenAI API key as a parameter.
Class Components:

apiKey (String): This class property stores the OpenAI API key, allowing you to configure the API key when initializing an instance of the ChatgptAPI class.

sendChatGPTRequest(String message) async: This method is responsible for sending a user message to the GPT-3.5 Turbo model and receiving a model-generated response. It performs the following actions:

Constructs the API URL for chat completions.
Makes an HTTP POST request to the constructed URL using the http package.
Sets the necessary headers, including the API key and content type.
Creates a JSON request body containing the model name, a system message indicating the assistant's role, and the user's message.
Specifies the maximum number of tokens for the response.
Parses the JSON response from the model, decoding it into a Map<String, dynamic>.
Returns the response as a Map.
translateQuizQuestions(String message) async: This method translates quiz questions provided in a message into suggestions. It performs the following actions:

Invokes the sendChatGPTRequest method to interact with the GPT-3.5 Turbo model.

Extracts the model's response, including choices, from the returned data.

Parses the model's message content, which contains translated suggestions enclosed in square brackets.

Splits the translated suggestions into a list of strings.

Creates a Map<String, dynamic> containing the translated suggestions under the 'Suggestions' key.

Returns the Map with the translated suggestions.

If the translation process fails for any reason, it returns an empty Map.

Class Relationships:

The ChatgptAPI class relies on the http package for making HTTP requests to the OpenAI API and handling responses.
It leverages the GPT-3.5 Turbo model to generate responses based on user input.
Replace 'your_api_key_here' with your actual OpenAI API key when initializing the ChatgptAPI instance.
The ChatgptAPI class can be integrated into a Flutter app or any application that requires natural language processing or conversation with the GPT-3.5 Turbo model.
This ChatgptAPI class simplifies the process of interacting with the OpenAI GPT-3.5 Turbo model's chat completions API and can be a valuable tool for developers looking to integrate natural language understanding and generation into their applications.