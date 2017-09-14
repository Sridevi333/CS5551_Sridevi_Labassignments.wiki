<h1 align="center">LAB ASSIGNMENT 3</h1>

<h4><u>Objective</u></h4>
The main aim of this tutorial is to allow user to access application with Social logins (Facebook,  Google, Twitter etc.) by using OAuth 2.0 Service. Also to develop a Mashup application using two Web Services.

<h4><u>APIs Used:<u></h4>
<b>Social Login:</b> OAuth 2.0, Google API, Facebook API
<br>
<b>Mash Up:</b> YouTube Data API , Yandex Translate API

<h4><u>Languages/Software Used:</u></h4>
WebStorm, HTML, CSS, JavaScript, Angular JS, AJAX, JLint, Bootstrap.

<h4>1.Create Wireframes for welcome, Login/Register and Home Pages using Creately</h4>
<h4>• Welcome Page:</h4>
This is the wireframe for welcome page from where user can either Login/Register(if new user). 
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%203/Documentation/Images/WF%20welcome.jpg">
<h4>• Login/Register Page:</h4>
This is the wireframe for Login and Registration page. In this page user can login by giving Username and Password or by using social Logins such as google and facebook. Also new users can register by providing respective details.
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%203/Documentation/Images/WF%20Login.jpg">
<h4>• Home Page:</h4>
This is the wireframe for home page in which user can enter a search keyword and click search button which will display top trending video for the keyword using YouTube Data API and also there is a button to translate the keyword to any of the languages (Chinese/Hindi/Arabic/Telugu) using Yandex Translate API.
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%203/Documentation/Images/WF%20home.jpg">
<h4>2. Create Login using OAuth 2.0 Social Login</h4>
• Initially this application contains a home page where the user can either login/register.
<br>
<br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%203/Documentation/Images/welcome.jpg">
<br>
<br>
• In Login Page the user can either Login or Register(if he is a new User).
<br>
<br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%203/Documentation/Images/Login.jpg">
<br>
<br>
• User can Login by giving UserName and Password from where user will be redirected to Home Page.
<br>
• If user has not entered any of the mandatory details then validation will be thrown, blocking him to proceed further to Home page.
<br>
<br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%203/Documentation/Images/LoginValidation.jpg">
<br>
<br>
• If user is a new user then all the mandatory details under registration form has to be entered to proceed further to Home page.
<br>
<br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%203/Documentation/Images/RegistrationValidation.jpg">
<br>
<br>
<h4>OAuth2.0 Social Logins</h4>
Apart from the above ways to validate user, user can also redirect to application using Social Logins such as Google and Facebook.
<br>
<br>
• To do so initially developer account is created for both facebook and google plus where a client_id, app_id and secret_key will be generated.
<br>
<br>
• These ids are appended in Google API and Facebook API URL which are used in implementing social login.
<br>
<br>
• Also the redirect URL is specified, which is the destination page that is redirected once the user is logged in successfully.
<br>
<br>
• In Login Page on clicking Google Plus button, the google login page will pop-up to the user where user has to enter email id and password for successful login.
<br>
<br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%203/Documentation/Images/googleplus.jpg">
<br>
<br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%203/Documentation/Images/googleplus2.jpg">
<br>
<br>
• In Login Page on clicking Facebook button, facebook login page will pop-up to the user where user has to enter email id and password for successful login.
<br>
<br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%203/Documentation/Images/facebook.jpg">
<br>
<h4>3. Create a MashUp Application:</h4>
Once the user is logged in successfully user will be redirected to home page.
<br>
<br>
• The two API's that are used here to perform Mashup are <b>YouTube Data API</b> and <b>Yandex translate API.</b>
<br>
<br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%203/Documentation/Images/home.jpg">
<br>
<br>
• This application helps in searching top tending videos based on the search keyword using <b>YouTube Data API.</b>
<br>
<br>
• In home page there is a label to enter search keyword of video, user is interested in and then click search button.
<br>
<br>
• This information is sent to the YouTube Data API which checks the videos that are related to search keyword using search.list() method and returns the top trending video.
<br>
<br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%203/Documentation/Images/search.jpg">
<br>
<br>
• And this application converts the keyword text to any of the languages(Chinese/Hindi/Arabic/Telugu) using <b>Yandex Translate API.</b>
<br>
<br>
• In home page there is a dropdown list to select a language to which user wants to convert the text and then click translate button.
<br>
<br>
• This information is sent to Yandex Translate API and the text obtained from Json file is fetched and displayed on screen.
<br>
<br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%203/Documentation/Images/langchoose.jpg">
<br>
<br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%203/Documentation/Images/ChineseLang.jpg">
<br>
<br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%203/Documentation/Images/langchoose2.jpg">
<br>
<br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%203/Documentation/Images/TeluguLang.jpg">
<br>
<br>
• The code quality of the scripts is performed in JSLint.
<br>
<br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%203/Documentation/Images/Jslint.jpg">

