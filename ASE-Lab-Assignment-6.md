<h1 align="center">LAB ASSIGNMENT 6</h1>

<h4><u>Objective:</u></h4>
The main aim of this tutorial is to develop a mashup application in Ionic Framework using two APIs and also to write unit test cases for the developed application using Karma/Jasmine. The application should contain Home page. Also, create a mobile application related to the project.
<br>
<h4><u>About Ionic:</u></h4>
Ionic is open source framework used for developing mobile applications. It provides tools and services for building mobile UI with native look and feel. Ionic framework needs native wrapper to be able to run on mobile devices. Ionic is front end HTML framework built on top of AngularJS and Cordova.
Ionic application can be deployed on web using ionic serve command. On android device using ionic emulate android command.
<br>
<h4><u>Softwares/Languages Used:</u></h4>
Ionic, WebStorm, Karma, Jasmine, Brackets, Angular JS, HTML, CSS
<br>
<h4><u>APIs Used:</u></h4>
Foursquare API, uClassify API
<br>
<h4><u>Application Description:</u></h4>
This application is used for searching restaurants at a user-provided location. The application returns the top 5 restaurants according to selected interest(eg: Indian, Italian). Users can also view the reviews for restaurants. This application contains mainly Login, Registration and Home Pages where user can search for restaurants. The in-detail view of application is explained below. 
<br>
<h4><u>Wireframes:</u></h4>
These are the wireframes for the login page, register page and home page used in the  application.
<br>
<br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/0f7cbbd2fb014e057fc7b45815f9e3f485aff07b/Lab%20Assignment%206/Documentation/Images/Mobilewireframe.jpg">
<br>
<br>
<h4>WebView:</h4>
Application consists of login page, user can either login and new users are suppose to register by clicking register button.
<br>
<br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%206/Documentation/Images/webLogin.png">
<br>
<br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%206/Documentation/Images/webRegister.png">
<br>
<h4>Android View:</h4>
<br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%206/Documentation/Images/mobileLogin.png">
<br>
<br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%206/Documentation/Images/mobileRegister.png">
<br>
<br>
• Once the user is logged in successfully user will be redirected to home page.
<br>
<br>
• The two API's that are used here to perform Mashup are Foursquare API and uClassify API.  
<br>
<br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%206/Documentation/Images/webHome.png">
<br>
<br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%206/Documentation/Images/mobileHome.png">
<br>
<br>
• In home page there is a label to enter location and select the interested food.
<br>
<br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%206/Documentation/Images/webInterest.png">
<br>
<br>
• On clicking ‘Go’ button, information is sent to the Foursquare API which returns the top five restaurants based on search criteria.
<br>
<br>
• Then user can select the restaurants and can view the reviews.
<br>
<br>
• Reviews information is retrieved using sentimental uclassify API.
<br>
<br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%206/Documentation/Images/webOutput.png">
<br>
<br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%206/Documentation/Images/mobileOutput.png">
<br>
<br>
• The below are few test cases that are executed on the application using Karma.
<br>
<br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%206/Documentation/Images/TestCases.jpg">






