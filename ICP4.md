# **MOBILE APPLICATION DEVELOPMENT**

## **NAME:** Praitha Saroj karumanchi

## **CLASS ID:** 24

## **CODE:** [SOURCE CODE](https://github.com/pranithakarumanchi99/CS551_TEAM_14-2_ICP/tree/master/icp4/source)

## **OBJECTIVE:**

The main objective of this mobile application is to login with the credentials like username and password which is given by the user and the user can select two languages like one is users source language and other is the destination language where the input given by the user is translated from source language to destination.

## **INPUTS**

Here user gives username and password to login which is taken as inputs and even two different languages, where the user wanted to translate the text.

![](https://github.com/pranithakarumanchi99/CS551_TEAM_14-2_ICP/blob/master/icp4/documentation/home.jpg)


## **CODE SNIPPETS**

Here we are creating credentials for the user to log in. One other condition is that we should not enter zero words in those text fields
We created two text fields, one is for username and other for password.

![](https://github.com/pranithakarumanchi99/CS551_TEAM_14-2_ICP/blob/master/icp4/documentation/code1.JPG)


Here in this, we convert the text from one language to another language. We used the api for that and placed the url. on click, we will get the response of the text in the expected language.


![](https://github.com/pranithakarumanchi99/CS551_TEAM_14-2_ICP/blob/master/icp4/documentation/code2.JPG)

## **OUTPUT**
![](https://github.com/pranithakarumanchi99/CS551_TEAM_14-2_ICP/blob/master/icp4/documentation/home1.PNG)

![](https://github.com/pranithakarumanchi99/CS551_TEAM_14-2_ICP/blob/master/icp4/documentation/home2.PNG)

![](https://github.com/pranithakarumanchi99/CS551_TEAM_14-2_ICP/blob/master/icp4/documentation/home3.PNG)

## **VIDEO**:[VIDEO LINK](https://youtu.be/rhvuPgLHOlU)

## **Linear layout**
Linear layout is to specify the layout direction using the attribute android: orientation. It has two types of layouts one is vertical and another horizontal.


## **Frame Layout**
To display a single item in an activity we use frame layout. We also use this to avoid overlapping when displayed on different screens.


## **Relative layout**
To define the position of the element relative to other elements which are basically sibling and child elements in that activity.


## **Constraint Layout**
It is used to perform improved layouts and also used to reduce the nested views. It is basically treated or functioned as relative layout.

## **Intent**
It has two intent one is Explicit intent and Implicit intent

Explicit Intent: It is communication between two activities inside the same application.

Implicit Intent: It is communication between two activities between different application.

## **Android Starting Point**

Android app's does not have the main Function() whereas it starts from the manifest file. Basically the android looks for the Launcher to the start the execution of the application from its oncreate method.
 