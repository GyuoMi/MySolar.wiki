# Database API

## Overview

The `Database` class is a Dart class used for interacting with a Supabase database. It provides methods for performing various database operations, including creating, updating, reading, and deleting records in different database tables.

## Database API usage
```dart
//create database class instance assigning it to a interface
IUserPersistence db = DatabaseApi();

/*
assigning the class to an Interface allows the user to only be shown functions
exclusive to said interface.
eg: IUserPersistence will only contain functions to CRUD the user table.
*/

//call function and store return value 
var data = await db.getUserDetails(...);
```
## Data Return Example
```dart
//data is returned as an array of maps.
[
  {
    'user_id' : 1,
    'user_name' : SolarMan,
    ....
    'user_address' : some_address
  },
  {
 ...
  }
]
```
### To extract information out
```dart
var name = data[0]['user_name'];

// or

var name = data[0][db.userName];

/* 
as a DatabaseApi instance assigned to an interface has the list 
of all corresponding fields and functions exclusive to that interface
*/
```  

## Back-end Database Architecture
![MySolarDatabaseSoftwareArchitecture drawio](https://github.com/GyuoMi/MySolar/assets/46680594/de91f658-8631-4d3b-ab2f-df4c96e8c621)



## Class Breakdown
This documentation provides an overview of the `Database` class and its methods. Use these methods to interact with the Supabase database and perform CRUD (Create, Read, Update, Delete) operations on various tables.

The class defines several tables and their associated column names:

### User Table

- `userTable`: Name of the user table.
- `userId`: Name of the user ID column.
- `userName`: Name of the user name column.
- `userPassword`: Name of the user password column.
- `userAddress`: Name of the user address column.
- `systemId`: Name of the system ID column.

### Device Table

- `deviceTable`: Name of the device table.
- `deviceId`: Name of the device ID column.
- `deviceName`: Name of the device name column.
- `deviceUsage`: Name of the device usage column.
- `deviceWattage`: Name of the device wattage column.
- `deviceVoltage`: Name of the device voltage column.
- `deviceNormalSetting`: Name of the device normal setting column.
- `deviceLoadSheddingSetting`: Name of the device load shedding setting column.

### Manual Table

- `manualTable`: Name of the manual table.
- `manualId`: Name of the manual ID column.
- `manualName`: Name of the manual name column.
- `manualCapacity`: Name of the manual capacity column.
- `manualMaxProduction`: Name of the manual max production column.
- `manualCount`: Name of the manual count column.
- `manualDailyUsage`: Name of the manual daily usage column.

### Records Table

- `recordsTable`: Name of the records table.
- `recordsTime`: Name of the records time column.
- `recordsMinutesUsed`: Name of the records minutes used column.

### Systems Table

- `systemsTable`: Name of the systems table.

### Setup Table

- `setupTable`: Name of the setup table.

## Class Methods
### Database Postgres Functions
Database functions are used to provide complex calculations on the server side.
 
-  `calculateAllTimeTotals(int id)`
calculates the all time totals for solar panel production as well as total device usage from grid and solar power

- `calculateDailyTotals(int id)`
calculates the totals since the beginning of the day for solar panel production as well as total device usage from grid and solar power

- `calculateWeeklyTotals(int id)`
calculates the totals for the past 7 days for solar panel production as well as total device usage from grid and solar power

- `calculateMonthlyTotals(int id)`
calculates the totals for the past 30 days for solar panel production as well as total device usage from grid and solar power

- `getHourlyTotals(int id)`
returns totals calculated by the Supabase function calculate_hourly_totals according to which 4hr interval it is on. The return is the same as the above functions

- `getTime()`
function for the TrackingPage that will return the current time, rounded to the nearest 4hr interval

### Creating Records

- `createUser(String name, int systemType, String password, String address)`
Creates a new user record in the user table with the provided information.

- `createDevice(int id, String name, bool usage, double wattage, double voltage, bool normalSetting, bool loadSheddingSetting)`
Creates a new device record in the device table with the provided information and associates it with a user.

- `createManualSystem(String name, double capacity, double maxProduction, int count, double dailyUsage)`
Creates a new manual system record in the manual table with the provided information.

- `createRecord(int id, String time, double minutes)`
Creates a new record in the records table with the provided information and associates it with a device.

### Updating Records

- `updateUserName(int id, String name)`
Updates the user's name in the user table with the provided user ID.

- `updateUserPassword(int id, String password)`
Updates the user's password in the user table with the provided user ID.

- `updateUserAddress(int id, String address)`
Updates the user's address in the user table with the provided user ID.

- `updateDeviceName(int id, String name)`
Updates the device's name in the device table with the provided device ID.

- `updateDeviceUsage(int id, bool usage)`
Updates the device's usage status in the device table with the provided device ID.

- `updateDeviceWattage(int id, double wattage)`
Updates the device's wattage in the device table with the provided device ID.

- `updateDeviceVoltage(int id, double voltage)`
Updates the device's voltage in the device table with the provided device ID.

- `updateDeviceNormalSetting(int id, bool normalSetting)`
Updates the device's normal setting status in the device table with the provided device ID.

- `updateDeviceLoadSheddingSetting(int id, bool loadSheddingSetting)`
Updates the device's load shedding setting status in the device table with the provided device ID.

- `updateManualName(int id, String name)`
Updates the manual system's name in the manual table with the provided manual system ID.

- `updateManualCapacity(int id, double capacity)`
Updates the manual system's capacity in the manual table with the provided manual system ID.

- `updateManualMaxProduction(int id, String maxProduction)`
Updates the manual system's max production in the manual table with the provided manual system ID.

- `updateManualCount(int id, int count)`
Updates the manual system's count in the manual table with the provided manual system ID.

- `updateManualDailyUsage(int id, double dailyUsage)`
Updates the manual system's daily usage in the manual table with the provided manual system ID.

### Reading Records

- `getUserDetails(int id)`
Retrieves user details from the user table based on the provided user ID.

- `getSystems()`
Retrieves all systems from the systems table.

- `getManualSystemDetails(int id)`
Retrieves manual system details from the manual table based on the provided user ID.

- `getUserDevices(int id)`
Retrieves user devices from the setup table based on the provided user ID.

- `getDevice(int id, int singleDeviceId)`
Retrieves a specific device from the setup table based on the provided user ID and device ID.

### Deleting Records

- `deleteDevice(int id, int singleDeviceId)`
Deletes a specific device from the setup table based on the provided user ID and device ID, and also deletes the corresponding device record from the device table.

- `deleteManualUserSystem(int id)`
Deletes all manual user systems from the manual table based on the provided user ID.

---
# Authentication API
## Overview
The `AuthRepository` class is a Dart implementation that serves as an interface to handle authentication operations using the Supabase client. It encapsulates the authentication functionalities provided by Supabase.
## Usage Guide
```dart
IAuthRepository auth = AuthRepository();

try {
  await auth.signInEmailAndPassword("email@gmail.com", "password");
}on AuthException catch(error) {
  ScaffoldMessenger.of(context).showSnackBar(SnackBar(content: Text(error.message),backgroundColor: Theme.of(context).colorScheme.error,));

} catch (error){
  print(error.toString());
}
```
## Class Breakdown
- `signInEmailAndPassword(String email, String password)` communicates with Supabase to sign in user and set session information

- `signUpEmailAndPassword(String email, String password)` creates a new user and inserts them into the Supabase Auth table
- `signOut()` removes current session information and logs out user.
---
# User Session API
## Overview
The LoggedInUser class represents a logged-in user. It encapsulates information of the current user and their associated solar energy system.
## Usage Guide
```dart
// Setting user information
LoggedInUser.setUser(1, 101, "user@example.com", "password123", "123 Main St");
// Setting system information
LoggedInUser.setSystem("SolarSystem1", 10, 0.75, 5000);

// Retrieving user information
int userId = LoggedInUser.getUserId();
String userEmail = LoggedInUser.getEmail();
String userAddress = LoggedInUser.getAddress();

// Retrieving system information
String systemName = LoggedInUser.getSystemName();
int solarPanelAmount = LoggedInUser.getSolarPanelAmount();
double panelProduction = LoggedInUser.getProductionOfSolarPanel();
int batteryCapacity = LoggedInUser.getBatteryCapacityInWatts();
```
## Class Breakdown
### Properties
User Information

- `userId`: int - The unique identifier for the user.
- `systemId`: int - The unique identifier for the user's associated solar energy system.
- `userEmail`: String - The email address of the user.
- `userPassword`: String - The password of the user.
- `userAddress`: String - The address of the user.

Solar Energy System Information

- `systemName`: String - The name of the solar energy system.
- `amountOfSolarPanels`: int - The number of solar panels in the system.
- `solarPanelProduction`: double - The production efficiency of a single solar panel.
- `batteryCapacityInWatts`: int - The total capacity of the system's battery in watts.

Methods
User Information

- `setUser(int id, int sysId, String email, String password, String address)`: Sets the user information with the provided parameters.
- `getUserId()`: int: Returns the user's unique identifier.
- `getSystemId()`: int: Returns the unique identifier of the user's associated solar energy system.
- `getEmail()`: String: Returns the user's email address.
- `getPassword()`: String: Returns the user's password.
- `getAddress()`: String: Returns the user's address.
- `setSystemId(int id)`: Sets the system identifier for the user.
- `setEmail(String email)`: Sets the user's email address.
- `setPassword(String password)`: Sets the user's password.
- `setAddress(String address)`: Sets the user's address.

Solar Energy System Information

- `setSystem(String name, int panels, double panelProduction, int batteryCapacity)`: Sets the solar energy system information with the provided parameters.
- `getSystemName()`: String: Returns the name of the solar energy system.
- `getSolarPanelAmount()`: int: Returns the number of solar panels in the system.
- `getProductionOfSolarPanel()`: double: Returns the production efficiency of a single solar panel.
- `getBatteryCapacityInWatts()`: int: Returns the total capacity of the system's battery in watts.
