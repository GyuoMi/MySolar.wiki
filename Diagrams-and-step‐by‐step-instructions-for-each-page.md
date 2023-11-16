

## Login Screen
![login_page drawio](https://github.com/GyuoMi/MySolar/assets/46680594/d1214927-e6f6-42a1-a29e-08a4b706e84a)
1. `Email Field`: when clicked brings up  keyboard to enter email address.

2. `Password Field`: when clicked brings up  keyboard to enter secure password.

3. `Sign In Button`: When pressed will submit data from the Email and Password field for validation checks on the server. Once signed in, user will be redirected to the Homepage. Signing in saves the user logged in on the device and provides automatic logins on future usages. This can be disabled by login out.

4. `Register Now`: redirects users to the register pages.
## Register Pages
![register_user_page drawio](https://github.com/GyuoMi/MySolar/assets/46680594/54b919de-1c8c-447e-a372-86f7c7202de6)

1. `Email Field`: when clicked brings up  keyboard to enter email address.

2. `Password Field`: when clicked brings up  keyboard to enter secure password. This can be changed in the future.

3. `System Drop Down Menu`: allows users to select which solar system that they use. This can be changed in the future.

4. `Next`: will navigate users to where they can register their systems.

5. `Login Now`: allows users to return to the Login page.

![register_page drawio](https://github.com/GyuoMi/MySolar/assets/46680594/5a19eeec-c175-4d05-9e4c-12e39bfbc137)

All fields below can be changed in the future.

1. `System Name Field`: allows users to name the system,
2. `Amount Of Solar Panels`: select the number of solar panels that you have installed. Only numbers can be inserted.
3. `Wattage Per Solar Panel`: the wattage per solar panel. Only numbers can be inserted. 
4. `Capacity Of Battery`: the total capacity of your system if your system.Only numbers can be inserted.
5. `Next Button`: will redirect users back to the login page, where they will be automatically logged into the app.
If no input is entered, the default values will be provided. 

## Home Pages

### Dashboard and Loadshedding Tab
<img src="https://github.com/GyuoMi/MySolar/assets/127943540/444fe26e-104a-47f5-964d-4a0032fcc179" width=30% height=30%>

1.	`Burger Icon Button`: when clicked shows dropdown menu.

2.	`Logout Button`: when clicked user can logout of their profile.

3.	`Weather Icon`: icon changes based on weather and represents the energy from the solar panels.

4.	`Live Bars`: move to show energy flow.

5.	`Battery Icon`: changes based on battery charge state.

6.	`Menu Bar`: click loadshedding, usage or statistics tab to choose what information is displayed.

7.	`Loadshedding Tab`: when clicked provides information on users loadshedding.

8.	`Loadshedding Timetable`: provides users loadshedding schedule for the day and current stage.


###  Usage Tab
<img src="https://github.com/GyuoMi/MySolar/assets/127943540/4f2ab64a-d067-46fd-9f9d-5b35b24914b4" width=30% height=30%>

1.	`Usage tab`: when clicked provides information on users' solar, grid and battery usage.

2.	Tells us what timeframe’s usage is being displayed.

3.	Scrollable horizontally to see different timeframes (daily, weekly, monthly and total timeframes are available). 

4.	`Key`: tells us what colour represents which usage (solar, grid or battery).

5.	`Energy amount`: the amount of energy in kWh is displayed.


### Stats Tab
<img src="https://github.com/GyuoMi/MySolar/assets/127943540/bf9e3594-3d8b-4336-99cf-b9592530acce" width=30% height=30%>

1.	`Statistics tab`: when clicked displays the users' solar, grid and battery usage in a line graph.

2.	Displays detailed hourly statistics in the form of a line graph.

3.	`Clickable Key`: tells us what colour represents which usage (production, consumption or battery) and it makes the graph customisable allowing the user to choose which lines are being displayed.

### Burger Menu
<img src="https://github.com/GyuoMi/MySolar/assets/127943540/5dd43869-69e9-470b-a94d-c31e4bdef964" width=30% height=30%>

Burger menu overlay to allow navigation between pages. 

1.	`Home Button`: when clicked takes user to home page. 

2.	`Settings Button`: when clicked takes user to settings page. 

3.	`Devices Button`: when clicked takes user to devices page. 

## Devices Page
### Main devices page
![image](https://images-ext-1.discordapp.net/external/XcFEsDpNbHOM_zofU7KV-17OtAc944z7qCUK63wXpqA/https/github.com/GyuoMi/MySolar/assets/88923579/e8b3307d-dee6-490a-ab02-35b6df1e358f?width=377&height=661)
1. `Burger button` this will just show the drawer and allow the user to select from options mentioned above.
2. `Device name and wattage label` should show each device from the created Device List per user and display the respective values.
3. `Swiping left` will prompt the user to delete a device
4. `Plus button` will allow the user to add a new device

### Editing/Adding Device
![image](https://images-ext-2.discordapp.net/external/8wQCSzY2abvzLPJ-Is0alYzLA-wm3RSUDMRnbP7Jvy4/https/github.com/GyuoMi/MySolar/assets/88923579/e4226097-8c0a-4c48-bc17-fdc5545f88a6?width=377&height=662)

This popup functions the similar way to the one for editing devices. Both allow the following:
1. `Device name textfield` for giving/changing a device's name
2. `Device Usage switch` allows the user to indicate whether the device is a producer or consumer, a label additionally updates to reflect this
3. `Device voltage textfield` takes input/allows changes to device's voltage
4. `Device wattage textfield` takes input/allows changes to device's wattage
5. `Device loadshedding switch` lets the user indicate whether they want to use the device during loadshedding or not
6. `Device normal switch` lets the user indicate whether they want to use the device off of normally grid power of solar power


## Tracking Page
![image](https://github.com/GyuoMi/MySolar/assets/127884572/384c857b-8f13-4cc7-b5f1-9285f785b8a3)
1. `Device Name` for displaying the names of the user's devices
2. `Minutes Textfield` where a user enters the amount of minutes that they used each device for
3. `Save Button` for saving the minutes entered

### User has no devices on system
![image](https://github.com/GyuoMi/MySolar/assets/127884572/ee610c34-4d55-4fbb-8719-8a5e55534ca9)
1. `Add Devices Button` to redirect a user to the `Devices Page`

## Recommendations Page
![image](https://github.com/GyuoMi/MySolar/assets/88923579/a0966587-b009-41f1-b201-2e54ffb111ff)


## Settings Page
![settings_page drawio](https://github.com/GyuoMi/MySolar/assets/46680594/8f3988ef-69ed-48ba-a502-81b790155b4b)
1. `Password Field`: when clicked brings up  keyboard to enter secure password. This can be changed in the future.
2. `System Name Field`: allows users to name the system,
3. `Amount Of Solar Panels`: select the number of solar panels that you have installed. Only numbers can be inserted
4. `Wattage Per Solar Panel`: the wattage per solar panel. Only numbers can be inserted.
5. `Capacity Of Battery`: the total capacity of your system if your system.
6. `System Drop Down Menu`: allows users to select which solar system that they use. This can be changed in the future.
7. `Save Button`: will save and validate the updates on the server. On Success, you will be redirected to the homepage.