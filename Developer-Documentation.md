# Nearest Pharmacy Developer Documentation.

## Project Architechture.

![Project Arch](https://github.com/chkrish9/NearestPharmacy/blob/master/docs_images/dev_proj_arc.png)

When a user request API, it will go to the router first. Then, it will to modules which act as a controller. From there it will go-to models that act as a model in MVC.  

## Project Folder structure.

![Project folder structure](https://github.com/chkrish9/NearestPharmacy/blob/master/docs_images/folder_structure.PNG)

**data folder**

To store _pharmacies.csv_ file.

**docs_images folder**

To store screenshot images that are useful for git wiki.

**models folder**

Models folder is used to store all the models in the application. These models act as a model in MVC. 

**modules folder**

Modules folder is used to store all the modules in the application. These modules act as a controller in MVC.

**node_modules folder**

This folder stores all the node packages.

**routes folder**

Routes folder contains routes.js file. This file contains all the routes in the application.

**test folder**

The test folder contains all the unit test case files.

**.gitignore file**

This will contain all the files, folder's names which have to be ignored by git while pushing.

**app.js**

App.js is the starter file of the server. This will contain all the server configuration.

**package.json**

Package.json contains all the dependencies of the application and details of the application.

## Project Flow.

![Project flow](https://github.com/chkrish9/NearestPharmacy/blob/master/docs_images/Flow.png)

## Code explanation.

### Modules getNearestPharmacy router.

![getNearestPharmacy](https://github.com/chkrish9/NearestPharmacy/blob/master/docs_images/modules_getPharmacy_method.PNG) 

`getNearestPharmacy` router act as a controller in MVC. It will take the inputs. It will validate the input by calling `validateInputs` method. if the inputs are valid then it will send them to model else it will send the response with status 400 and validation message. Once we got the result, check for error. If there is an error send the response with status 500 and message "Something went wrong. Please contact the system administrator." if there is no error send the response with message total number of records fetched and records.  

### Modules validation method.

![Validation method](https://github.com/chkrish9/NearestPharmacy/blob/master/docs_images/modules_validation_method.PNG)

`validateInputs` method validate the inputs. it will check for the following.

- The inputs are empty. if empty it will throw an error message: "Latitude and Longitude should not be empty.".
- The inputs are number. if not number it will throw an error message: "Latitude and Longitude should be numbers.".
- The Latitude must be between -90 to 90. if not in the range it will throw an error message: "Please enter a valid latitude.".
- The Longitude must be between -180 to 180. if not in the range it will throw an error message: "Please enter a valid longitude.".  
 

### Models getNearestPharmacy method.

![getNearestPharmacy](https://github.com/chkrish9/NearestPharmacy/blob/master/docs_images/models_getpharmacy_method.PNG)

- `getNearestPharmacy` will read the data from the CSV file and convert it to an array of JSON objects.
- Then, it will iterate to the array and calculate the distance between the user location and pharmacy by call the method `distance`.
- After it calculates the distance, the distance value is added as a new property to that particular object.
- At the same time, the address, city, state, and zip are concatenated and updated to address property.  
- Then, we are sorting the JSON array by distance and fetch the name, address, and distance properties and send them to callback method.

### Models distance method.

![Distance](https://github.com/chkrish9/NearestPharmacy/blob/master/docs_images/models_distance_method.PNG)

- First, it will convert both the latitudes from degrees to the radius.
- Then, it will find the difference between both the longitudes.
- After that, it will convert the difference of degrees to the radius.
- Then, it will find the distance by using the below formula.
 ```
var dist = Math.sin(radiusOfuserLat) * Math.sin(radiusOpharmacyLat) +
            Math.cos(radiusOfuserLat) * Math.cos(radiusOpharmacyLat) * Math.cos(radtheta);
```
- Next, convert the distance from radius to degress. After that, the degress are converted to miles.

### Unit test case 1.

![Test case 1](https://github.com/chkrish9/NearestPharmacy/blob/master/docs_images/test_success_case.PNG)

- Tested for the success case by sending valid inputs.
- Checked the response code.
- Checked the response data property is an array.
- Checked the length of the array.

### Unit test case 2.

![Test case 2](https://github.com/chkrish9/NearestPharmacy/blob/master/docs_images/test_failure_case_400_1.PNG)

- Tested for failure case by sending string as input.
- Checked the response code.
- Checked the message.

### Unit test case 3.

![Test case 3](https://github.com/chkrish9/NearestPharmacy/blob/master/docs_images/test_failure_case_400_2.PNG)

- Tested for failure case by sending invalid longitude.
- Checked the response code.
- Checked the message.

### Unit test case 4.

![Test case 4](https://github.com/chkrish9/NearestPharmacy/blob/master/docs_images/test_failure_case_400_3.PNG)

- Tested for failure case by sending invalid latitude.
- Checked the response code.
- Checked the message.

### Unit test case 5.

![Test case 5](https://github.com/chkrish9/NearestPharmacy/blob/master/docs_images/test_failure_case_404.PNG)

- Tested for failure case by sending the wrong URL.
- Check the response code.

## Response status codes

**500**

Used for any server error.

**400**

Used for any bad inputs.

**404**

Used for bad URLs.

**200**

Used for success.