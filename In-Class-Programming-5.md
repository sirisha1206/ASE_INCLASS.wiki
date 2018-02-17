#In Class Programming 5

Name:Naga Sirisha Sunkara

Class ID:40

Lab ID:7-2

Mail Id:nsbz5@mail.umkc.edu

Professor:Yug Yung Lee

The main purpose of this assignment is to show the current location of the user in android application using google maps API.

First step is to create the google maps API key to use in the application.The following screenshot shows the google maps android API key.

![](https://github.com/sirisha1206/ASE_INCLASS/blob/master/ICP5/Documentation/googleMapsAPIKey.PNG)

Create the project and select the Google maps activity.Change the API key in the AndroidManifest.xml, gradle.properties, google_maps_api.xml and also add the necessary permissions in the android manifest file.

![](https://github.com/sirisha1206/ASE_INCLASS/blob/master/ICP5/Documentation/manifestxml.PNG)
![](https://github.com/sirisha1206/ASE_INCLASS/blob/master/ICP5/Documentation/gradleprop.PNG)
![](https://github.com/sirisha1206/ASE_INCLASS/blob/master/ICP5/Documentation/mapsapixml.PNG)


To get the latitude and longitude of the current location use geocoder module.Check the necessary permissions whether the permissions has been granted or not and request for latitude and longitude of the current location.The following screenshot explains the same.

![](https://github.com/sirisha1206/ASE_INCLASS/blob/master/ICP5/Documentation/getLatLong.PNG)

After getting the values of the latitude and longitude,pass those coordinates to the function which adds marker to that particular location with the title.The following screenshot explains the same.

![](https://github.com/sirisha1206/ASE_INCLASS/blob/master/ICP5/Documentation/markerPosition.PNG)

Connect the android mobile and run the app which points to the current location with marker title.The following screenshots shows the output of the application.

![](https://github.com/sirisha1206/ASE_INCLASS/blob/master/ICP5/Documentation/output1.png)
![](https://github.com/sirisha1206/ASE_INCLASS/blob/master/ICP5/Documentation/output2.png)








