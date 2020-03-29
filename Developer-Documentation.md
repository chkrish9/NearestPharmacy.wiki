# Nearest Pharmacy Developer Documentation.

### Project Architechture.

![Project Arch](https://github.com/chkrish9/NearestPharmacy/blob/master/docs_images/dev_proj_arc.png)

When a user request API, it will go to the router first. Then, it will to modules which act as a controller. From there it will go-to models that act as a model in MVC.  

### Project Folder structure.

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

### Project Flow.

![Project flow](https://github.com/chkrish9/NearestPharmacy/blob/master/docs_images/Flow.png)

### Code explanation.

#### Modules getNearestPharmacy router.

![getNearestPharmacy](https://github.com/chkrish9/NearestPharmacy/blob/master/docs_images/modules_getPharmacy_method.PNG) 

#### Modules validation method.

![Validation method](https://github.com/chkrish9/NearestPharmacy/blob/master/docs_images/modules_validation_method.PNG)

#### Models getNearestPharmacy method.

![getNearestPharmacy](https://github.com/chkrish9/NearestPharmacy/blob/master/docs_images/models_getpharmacy_method.PNG)

#### Models distance method.

![Distance](https://github.com/chkrish9/NearestPharmacy/blob/master/docs_images/models_distance_method.PNG)

#### Unit test case 1.

![Test case 1](https://github.com/chkrish9/NearestPharmacy/blob/master/docs_images/test_success_case.PNG)

#### Unit test case 2.

![Test case 2](https://github.com/chkrish9/NearestPharmacy/blob/master/docs_images/test_failure_case_400_1.PNG)

#### Unit test case 3.

![Test case 3](https://github.com/chkrish9/NearestPharmacy/blob/master/docs_images/test_failure_case_400_2.PNG)

#### Unit test case 4.

![Test case 4](https://github.com/chkrish9/NearestPharmacy/blob/master/docs_images/test_failure_case_400_3.PNG)

#### Unit test case 5.

![Test case 5](https://github.com/chkrish9/NearestPharmacy/blob/master/docs_images/test_failure_case_404.PNG)