# Introduction
## Objectives
1.	Create own firebase account enable authentication using email and password.
2.	Should implement at least one Cordova.
3.	Should save the result obtained into any of the cloud service like firebase Real time Database/storage to the user’s respective account so that when user login again it should display the previously stored data.
4.	Deploy application to Web/Android/Ionic.

## Design/Implementation
We have followed below steps to successfully complete this lab assignment:
### Step -1: We make sure all the pre-requisites are ready before start of the project and below are the technologies/languages used:	
1.	Java (recommended version JDK8)
2.	Gradle
3.	Android Studio
4.	Android SDK
5.	Create Android Virtual Device and Setup
(We referred this link for installing and configuring above software’s:  https://ionicframework.com/docs/installation/android#java)
6.	WebStorm IDE
7.	Node
8.	Npm
9.	Ionic : npm install -g ionic
10.	Cordova: npm install  -g cordova
11.	Angular 
12.	TypeScript
13.	Bootstrap

 ### Step-2: 
1.	Create Ionic application using command : ionic start ionic-app tabmenu
2.	Create 3 pages under the project using command : ionic g page login i.e; Register, Login , Homepage

### Step-3: Created account and project under Firebase

![](https://raw.githubusercontent.com/DharaniMuli/ASE_Lab5/master/IonicMashup/Screenshots/1.png)

### Step-4: Click on "Add Firebase to your web app" to see our new Firebase application’s credentials. We’ll specify these credentials to tell our Ionic application to communicate with our Firebase application.

![](https://raw.githubusercontent.com/DharaniMuli/ASE_Lab5/master/IonicMashup/Screenshots/2.png)

![](https://raw.githubusercontent.com/DharaniMuli/ASE_Lab5/master/IonicMashup/Screenshots/3.png)

### Step-5: Added our Firebase credentials to our Ionic application

![](https://raw.githubusercontent.com/DharaniMuli/ASE_Lab5/master/IonicMashup/Screenshots/5.png)

![](https://raw.githubusercontent.com/DharaniMuli/ASE_Lab5/master/IonicMashup/Screenshots/6.png)

### Step-6: Perform Log In and Register functionalities to get a user authenticated with firebase email and password. We need to import the Firebase library (which was installed with angularfire2) and call the createuserWithEmailAndPassword and signInWithEmailAndPassword methods.

![](https://raw.githubusercontent.com/DharaniMuli/ASE_Lab5/master/IonicMashup/Screenshots/7.png)

![](https://raw.githubusercontent.com/DharaniMuli/ASE_Lab5/master/IonicMashup/Screenshots/8.png)


### Step-7: We have used ionic cordova “TexttoSpeech” plugin to read out the result coming from gender api (which is done in lab4). For that we need to install below:
•	ionic cordova plugin add cordova-plugin-tts
•	npm install @ionic-native/text-to-speech

![](https://raw.githubusercontent.com/DharaniMuli/ASE_Lab5/master/IonicMashup/Screenshots/9.png)

![](https://raw.githubusercontent.com/DharaniMuli/ASE_Lab5/master/IonicMashup/Screenshots/10.png)

### Step-8: We are also storing data getting from gender api into realtime firebase database

![](https://raw.githubusercontent.com/DharaniMuli/ASE_Lab5/master/IonicMashup/Screenshots/11.png)

![](https://raw.githubusercontent.com/DharaniMuli/ASE_Lab5/master/IonicMashup/Screenshots/12.png)

![](https://raw.githubusercontent.com/DharaniMuli/ASE_Lab5/master/IonicMashup/Screenshots/13.png)

### Step-9: We made our app run in Emulator.

![](https://raw.githubusercontent.com/DharaniMuli/ASE_Lab5/master/IonicMashup/Screenshots/14.png)

# UI Screens (Inputs/Outputs):

![](https://raw.githubusercontent.com/DharaniMuli/ASE_Lab5/master/IonicMashup/Screenshots/15.png)

![](https://raw.githubusercontent.com/DharaniMuli/ASE_Lab5/master/IonicMashup/Screenshots/16.png)

![](https://raw.githubusercontent.com/DharaniMuli/ASE_Lab5/master/IonicMashup/Screenshots/17.png)

![](https://raw.githubusercontent.com/DharaniMuli/ASE_Lab5/master/IonicMashup/Screenshots/18.png)

# Issues/Limitations:
1.	We faced issues while running our app in emulator for eg: Device not found, 
2.	Also faced many problems with Ionic 4 as many things are deprecated in ionic 4, which took us lot of time to solve error and made our app up and running.

# Team Contribution:
## Dharani:
* Established connection with firebase and implemented user based login.
* Implemented cordova plugin
* Connected with my emulator. It worked till Friday but due to further code implementation it stopped working on 
  Saturday but tried hard to solve errors, However its a great learning. As we dont have time both of us again worked on 
  Pavan's laptop.
* Contributed for Reporting on Canvas, GitHub and submission of lab work.
   
## Pavan Kumar:
* Implemented Firebase storage
* Established emulator connection ( with lot of hurdles, but its a good learning)
* Contributed for Reporting on Canvas, GitHub and submission of lab work.
   


# Conclusion:
We got hands-on experience with Ionic framework, its features and firebase. Also made us to build and publish our app which we feel like an achievement. This lab assignment encouraged us to build a new Realtime hybrid applications.
