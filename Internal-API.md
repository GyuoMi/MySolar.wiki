# Database API

## Creating function
- User
  `createUser(String name, int systemType, String password, String address);`

- Devices
   `createDevice(String name, bool deviceUsage, String priority, double wattage, double deviceVoltage, bool normalSetting, bool loadSheddingSetting);`
  
- Manual System
  `createManualSystem(String name, double capacity, double maxProduction, int count, double dailyUsage);`

- Records
   `//might need to change time from being a string.`
  `createRecord(Device id, String time, double minutesUsed);`

## Reading functions
- User
  `getUserDetails();`

- System
  `getSystems();`

- Manual User system
  `getManualSystemDetails();`

- Devices
  `getUserDevices();`
  `getDevice(int deviceId);`

## Updating functions
- User
  `updateUserName(String name);`
  `updateUserPassword(String password);`
  `updateUserAddress(String address);`

- Devices
  `updateDeviceName(int id, String name);`
  `updateDeviceUsage(int id, bool deviceUsage);`
  `updateDeviceWattage(int id, double wattage);`
  `updateDeviceVoltage(int id, double deviceVoltage);`
  `updateDeviceNormalSetting(int id, bool normalSetting);`
  `updateDeviceLoadSheddingSetting(int id, bool loadSheddingSetting);`

- Manual User System 
  `updateManualName(String name);`
  `updateManualCapacity(double capacity);`
  `updateManualMaxProduction(double maxProduction);`
  `updateManualCount(int count);`
  `updateManualDailyUsage(double dailyUsage);`

- System 
  `updateSystemName(String name);`

## Deleting Fuctions
- User
  `deleteUser();`

- Devices
  `deleteDevice(int deviceId);`

- Manual User System
  `deleteManualUserSystem(int userId);`
