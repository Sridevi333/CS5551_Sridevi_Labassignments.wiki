<h1 align="center">LAB ASSIGNMENT 10</h1>
<h4><u>Objective</u></h4>
The main aim of this assignment is to 
<br><br>
1. Create arestapplication and deploy it on smart watch emulator.<br>
2)Create a NodeJS mash up application and deploy on any of the available public cloud platforms like Heroku, AWS, Google Cloud Platform or Microsoft Azure also share the link in the wiki page.
<h4><u>Software/Tools Used</u></h4>
Android Studio, Webstorm, Angular JS, Node JS, HTML, CSS, Bootstrap
<h4><u>API's Used</u></h4>
Speech to text API 
Alchemy Sentiment API
Yandex Translate API
<h4><u>Android Wear Application</u></h4>
The Android wear for translation is done through Yandex Translate API. Users can translate the words to Chinese on the smart watch by giving the input key word to translate. The Rest service response is captured in the MainActivity and then the json results are parsed and then displayed as the result of user on click function. The code is deployed on emulator and the results are captured. Below are the screenshots
<h4><u>Android Emulator</u></h4>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%2010/Documentation/android%20home.png">
<br><br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%2010/Documentation/android%20translate.png">
<br><br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%2010/Documentation/android%20output.png">
<br><br>
<h4><u>Heroku Deployment</u></h4>
Heroku is a cloud platform as a service (PaaS) supporting several programming languages that is used as a web application deployment model.Heroku is said to be a polyglot platform as it lets the developer build, run and scale applications in a similar manner across all the languages. 
The application is deployed to the cloud by using the command terminal
<br><br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%2010/Documentation/cmd%201.png">
<br><br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%2010/Documentation/cmd%202.png">
<br><br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%2010/Documentation/cmd%203.png">
<br><br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%2010/Documentation/heroku%20dashboard.png">
<h4><u>Node JS MashUp Application</u></h4>
MashUp application with two rest services Speech to text API and Alchemy Sentiment API is implemented. In this application user’s speech is recorded and converted to text using Speech to text API, when we click on the microphone button. After recording the speech, by clicking on the button "Click for Sentiment Analysis" details of sentiment analysis is retrieved using Alchemy API. 
<br>
Below are the screenshots for the application
<br><br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%2010/Documentation/main.png">
<br><br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%2010/Documentation/sentiment%20analysis.png">
<br><br>
Source code link:<a href="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/tree/master/Lab%20Assignment%2010/Source">Source code</a>
<br><br>
Below is the link for the deployed application in heroku
<a href="https://protected-badlands-23245.herokuapp.com/">

 

