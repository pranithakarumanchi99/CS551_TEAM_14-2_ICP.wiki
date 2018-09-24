# **FINDING USER LOCATION APP**

## **NAME:PRANITHA SAROJ KARUMANCHI**
## **CLASS ID:24**

## **code:**[source code](https://github.com/pranithakarumanchi99/CS551_TEAM_14-2_ICP/tree/master/icp5/CameraMapsApplication)

## **OBJECTIVE**

The main objective of this application is to display the user location and show the latitude and longitude of that location.

## **STEP1**

* We will create an API key from the Google developers app and then we will add that key in the gradle properties.

## **STEP2**

* To get the permission for the location we have to add the android.permission.ACCESS_FINE_LOCATION" and "android.permission.ACCESS_COARSE_LOCATION" in the manifest file to access the location.

## **STEP3**

* To get the location we need to enable GPS. It shows a pop up that asks the user to enable that to turn on.

 ## **STEP4**

* Finally on click we get the user location and latitude and longitude.

## **CODE SNIPPETS**

This is the main.xml, where we link and create a button to show the user location.
![](https://github.com/pranithakarumanchi99/CS551_TEAM_14-2_ICP/blob/master/icp5/documentation/icpsc1.JPG)

Camera.java, wherein this we capture the photo of that location 
![](https://github.com/pranithakarumanchi99/CS551_TEAM_14-2_ICP/blob/master/icp5/documentation/icp5c2.JPG)

This is the main activity.java, where we link both maps and camera page here. On click, we go to user location and redirect to home page.
![](https://github.com/pranithakarumanchi99/CS551_TEAM_14-2_ICP/blob/master/icp5/documentation/icp5c3.JPG)

This code explains how we enable GPS location, to get user location, and we also enable network provider to get the data.
![](https://github.com/pranithakarumanchi99/CS551_TEAM_14-2_ICP/blob/master/icp5/documentation/icp5c4.JPG)


This is the gradle properties where we insert the google map API key, which get that from google app developers.
![](https://github.com/pranithakarumanchi99/CS551_TEAM_14-2_ICP/blob/master/icp5/documentation/icp5c5.JPG)



## **OUTPUT**
This page shows the button that displays user location on click we redirect to another page.
![](https://github.com/pranithakarumanchi99/CS551_TEAM_14-2_ICP/blob/master/icp5/documentation/1491CA71-3A0F-4F54-B5C6-FCECD8F0A299.jpeg)


This is the second page where we get the user location and latitude longitude of that place.
![](https://github.com/pranithakarumanchi99/CS551_TEAM_14-2_ICP/blob/master/icp5/documentation/EA55F5D0-36AE-4C9C-AB9A-88D739CFC4DD.jpeg)
