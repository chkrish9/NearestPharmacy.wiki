# Nearest Pharmacy Project Documentation.

### Business Requirements.

* The API will receive a latitude/longitude, using the provided list in pharmacies.csv the API will calculate the closest pharmacy to the input latitude/longitude.
* The API will return the closest pharmacy (with name and address) in a consumable response packet.
* The API will include the distance (in miles) between the input latitude/longitude and the selected closest pharmacy in the response packet.

### System Architecture.

![System Arch](https://github.com/chkrish9/NearestPharmacy/blob/master/docs_images/system_arch.png)

Users request the API with Browser or Postman or Advanced rest-client. The node server process the request and send the response back to the user.

### Softwares Required.

* Nodejs.
* git.

### How to run the application? 

- [Steps to run the application. ](https://github.com/chkrish9/NearestPharmacy)

### How to use the API?

- [Demo](https://github.com/chkrish9/NearestPharmacy/wiki/Demo)

### Refernces.

* https://firstclassjs.com/how-to-convert-csv-to-json-in-node-js/
* https://www.geodatasource.com/developers/javascript
* https://stackoverflow.com/questions/7780981/how-to-validate-latitude-and-longitude
