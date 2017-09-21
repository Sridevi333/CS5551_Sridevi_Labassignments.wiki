<h1 align="center">LAB ASSIGNMENT 4</h1>

<h4><u>Objective :<u></h4>
The main objective of this assignment is to develop a native android application using android studio. This application must have a sign up and login pages, which allows users to access application along with Social logins (Facebook, Google, Twitter etc.) by using OAuth 2.0 Service. Successful login must take the user to the application interaction page.

<h4><u>API/Software Used:</u></h4>
Android Studio, Java, Google Text to Voice API 

<h4><u>App Description:</u></h4>
This android application is about converting text to speech using ** Google Text to Voice API **.

<h4>Wireframes for login, Register and home pages:</h4>
<h4>• Login Page:</h4>
This is the wireframe for Login page. In this page user can login by giving Username and Password or by using social Logins such as facebook. Also new users can register by providing respective details. 
<br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%204/Documentation/Images/WFLogin.jpg">
<br>
<h4>• Facebook Login:</h4>
Users can also login to application using Social Logins such as Facebook. On clicking the “continue with facebook” button user will be redirected to facebook login page to enter username and password. After successful login user will be redirected to home page.
<br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%204/Documentation/Images/WFFbLogin.jpg">
<br>
<h4>• Registration Page:</h4>
This is the wireframe for registration page. In this page new users can register to application by providing respective details. 
<br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%204/Documentation/Images/WFRegister.jpg">
<br>
<h4>• Home page:</h4>
This is the wireframe for home page in which user can enter the text and click speak button which will convert the text to speech using Google Text to Speech API.
<br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%204/Documentation/Images/WFHome.jpg">
<br>
<h4>TextToSpeech Application</h4>
Below are the screenshots for android application.
<br>
In the menu, app looks like
<br>
<br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%204/Documentation/Images/mobilehome.jpg">
<br>
<br>
Once TextToSpeech app is opened the user is prompted with Login page where user has to enter username and password for successful login.
<br>
<br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%204/Documentation/Images/Login.jpg">
<br>
<br>
If user has entered invalid username or password then Login will be failed, blocking user to proceed further to Home page. 
<br>
<br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%204/Documentation/Images/loginValidation.jpg">
<br>
<br>
<h4>OAuth2.0 Social Login</h4>
Apart from the above way to validate user, user can also redirect to application using Social Login such as Facebook.
<br> 
<br>
• To do so initially developer account is created for facebook where app_id and secret_key are generated. 
<br>
<br>
• This id is appended in Facebook API URL which is then used in implementing social login. 
<br>
<br>
• Also the redirect URL is specified, which is the destination page that is redirected once the user is logged in successfully. 
<br>
<br>
In Login Page on clicking Continue with Facebook button, facebook login page will pop-up to the user where user has to enter email id and password for successful login. 
<br>
<br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%204/Documentation/Images/Fblogin.jpg">
<br>
<br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%204/Documentation/Images/FBcredentials.jpg">
<br>
<br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%204/Documentation/Images/FBconfirmlogin.jpg">
<br>
<br>
If user is a new user then user can click on “Not yet a member? Register here” button to register by providing respective details.
<br>
<br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%204/Documentation/Images/register.jpg">
<br>
<br>
After registering user will be redirected to home page where user can enter the text to convert the text to speech.
<br>
<br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%204/Documentation/Images/home.jpg">
<br>
<br>
Home page as two buttons speak and stop. On clicking on speak button user can hear the converted speech. To stop the speech user can click on stop button.
<br>
<br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%204/Documentation/Images/TextToSpeech.jpg">
<br>
<br>
Also logout button is available for navigating to login page. 


