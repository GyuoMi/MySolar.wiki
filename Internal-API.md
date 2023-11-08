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
### To extract information out of json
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

### Creating Records

#### `Future createUser(String name, int systemType, String password, String address)`

Creates a new user record in the user table with the provided information.

#### `Future createDevice(int id, String name, bool usage, double wattage, double voltage, bool normalSetting, bool loadSheddingSetting)`

Creates a new device record in the device table with the provided information and associates it with a user.

#### `Future createManualSystem(String name, double capacity, double maxProduction, int count, double dailyUsage)`

Creates a new manual system record in the manual table with the provided information.

#### `Future createRecord(int id, String time, double minutes)`

Creates a new record in the records table with the provided information and associates it with a device.

### Updating Records

#### `Future updateUserName(int id, String name)`

Updates the user's name in the user table with the provided user ID.

#### `Future updateUserPassword(int id, String password)`

Updates the user's password in the user table with the provided user ID.

#### `Future updateUserAddress(int id, String address)`

Updates the user's address in the user table with the provided user ID.

#### `Future updateDeviceName(int id, String name)`

Updates the device's name in the device table with the provided device ID.

#### `Future updateDeviceUsage(int id, bool usage)`

Updates the device's usage status in the device table with the provided device ID.

#### `Future updateDeviceWattage(int id, double wattage)`

Updates the device's wattage in the device table with the provided device ID.

#### `Future updateDeviceVoltage(int id, double voltage)`

Updates the device's voltage in the device table with the provided device ID.

#### `Future updateDeviceNormalSetting(int id, bool normalSetting)`

Updates the device's normal setting status in the device table with the provided device ID.

#### `Future updateDeviceLoadSheddingSetting(int id, bool loadSheddingSetting)`

Updates the device's load shedding setting status in the device table with the provided device ID.

#### `Future updateManualName(int id, String name)`

Updates the manual system's name in the manual table with the provided manual system ID.

#### `Future updateManualCapacity(int id, double capacity)`

Updates the manual system's capacity in the manual table with the provided manual system ID.

#### `Future updateManualMaxProduction(int id, String maxProduction)`

Updates the manual system's max production in the manual table with the provided manual system ID.

#### `Future updateManualCount(int id, int count)`

Updates the manual system's count in the manual table with the provided manual system ID.

#### `Future updateManualDailyUsage(int id, double dailyUsage)`

Updates the manual system's daily usage in the manual table with the provided manual system ID.

### Reading Records

#### `Future getUserDetails(int id)`

Retrieves user details from the user table based on the provided user ID.

#### `Future getSystems()`

Retrieves all systems from the systems table.

#### `Future getManualSystemDetails(int id)`

Retrieves manual system details from the manual table based on the provided user ID.

#### `Future getUserDevices(int id)`

Retrieves user devices from the setup table based on the provided user ID.

#### `Future getDevice(int id, int singleDeviceId)`

Retrieves a specific device from the setup table based on the provided user ID and device ID.

### Deleting Records

#### `Future deleteDevice(int id, int singleDeviceId)`

Deletes a specific device from the setup table based on the provided user ID and device ID, and also deletes the corresponding device record from the device table.

#### `Future deleteManualUserSystem(int id)`

Deletes all manual user systems from the manual table based on the provided user ID.

---

This documentation provides an overview of the `Database` class and its methods. Use these methods to interact with the Supabase database and perform CRUD (Create, Read, Update, Delete) operations on various tables.
