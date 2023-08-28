# Schema
---
## USER_TBL - should store all user details

---

| COLUMN NAME | DATA TYPE | DESCRIPTION |
|---|---|---|
| USER_ID | INT AUTO_INCREMENT | Unique identifier for each user |
| USER_NAME | VARCHAR(100)  | Name of the user type   
| SYSTEM_ID| INT | Foreign key to identify Solar System Type in SYSTEMS_TBL |
| USER_PASSWORD | VARCHAR(255) | User's password (temporary) |
|USER_ADDRESS | VARCHAR(100) | Should store coordinates that the user will select via some Google Maps interface (option should only be selectable for manual users)|

---
## DEVICES_TBL - list of selectable devices/appliances for manual users

---

| COLUMN NAME | DATA TYPE | DESCRIPTION |
|---|---|---|
| DEVICE_ID | INT AUTO_INCREMENT | Unique identifier for each device |
| DEVICE_NAME | VARCHAR(100) | Name of device |
|DEVICE_USAGE| BOOLEAN | Either CONSUMER (0) or PRODUCER (1)|
|DEVICE_PRIORITY| VARCHAR(10) | Device priority from 1-10|
| DEVICE_WATTAGE | FLOAT(25) | On setup user will choose device and enter their own devices wattage |
| DEVICE_VOLTAGE | FLOAT(25) | Same as DEVICE_WATTAGE |

---
## SYSTEMS_TBL - list of Solar system monitoring tools the app is compatible with

---

| COLUMN NAME | DATA TYPE | DESCRIPTION |
|---|---|---|
| SYSTEM_ID | INT AUTO_INCREMENT | Unique identifier for each system |
| SYSTEM_NAME | VARCHAR(100) | Name of system |

---
## SETUP_TBL - only applicable to users with Manual system

---

| COLUMN NAME | DATA TYPE | DESCRIPTION |
|---|---|---|
| SETUP_ID | INT | Unique identifier for each custom device setup |
| USER_ID | INT | Part of a composite key to be paired with |
| DEVICE_ID | INT | Other composite key that should show what device the user has |
|SETUP_NORMAL|BOOLEAN|Boolean for running solar normally or off the grid|
|SETUP_LOADSHEDDING|BOOLEAN|Boolean for running during loadshedding or not|



---
## MANUAL_USER_SYSTEM_TBL - will store a manual user's configuration
---

| COLUMN NAME | DATA TYPE | DESCRIPTION |
|---|---|---|
| USER_ID | INT | Foreign key to identify user|
| MANUAL_NAME | VARCHAR(100) | A user input name for their system |
| MANUAL_CAPACITY| INT | Inverter capacity in mAh |
| MANUAL_MAX_PRODUCTION | FLOAT(25) | Daily total produced by Solar panels (FLOAT(25) becomes DOUBLE())|
|MANUAL_COUNT| INT| Number of solar panels|
|MANUAL_DAILY_USAGE| FLOAT(25) | Daily usage of system |

---
## RECORDS_TBL - should store all manual user's readings that they will need to input hourly

---

| COLUMN NAME | DATA TYPE | DESCRIPTION |
|---|---|---|
| RECORDS_ID | INT AUTO_INCREMENT | Unique identifier for each record |
| RECORDS_TIME | VARCHAR(255) | Time of reading |
| USER_ID | INT | Foreign key from USER_TBL |
| DEVICE_ID | INT | Foreign key from DEVICE_TBL|
|RECORDS_MINUTES| FLOAT(25) | Time device was used|
