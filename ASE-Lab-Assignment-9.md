<h1 align="center">LAB ASSIGNMENT 9</h1>
<h4><u>Objective</u></h4>
The main aim of this tutorial is to 
<br><br>
1. Create REST services for CRUD operation in MongoDB for a use case.<br>
2. Use this REST services and create Web Application which should have following features:<br>
&nbsp;&nbsp;&nbsp;&nbsp;•	Page display the details according to selected use case<br>
&nbsp;&nbsp;&nbsp;&nbsp;•	Provide options for update or delete data<br>

<h4><u>MongoDB CRUD Operation</u></h4>
CRUD stands for create, read, update, and delete. These terms are the foundation for all interactions with the database.  MongoDB is a free and open-source cross-platform document-oriented database program. MongoDB uses JSON-like documents with schemas.

<h4><u>Application Implementation</u></h4>
Implemented Four Square API for getting the venues of particular location.  In this application users can search for the venues related to a particular search keyword. 
<br>
<br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%209/Documentation/Main.png">
<br>
<br>
When the user provides a location, search keyword and clicks on Get Venues button then the top five trending venue details will be displayed.  
<br><br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%209/Documentation/search.png">
<br><br>
In Main Page there is an option to update and delete venue names. 
<br><br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%209/Documentation/update.png">
<br><br>
Once the user clicks on Update Venue button after providing the details then the json object “name” that matches with venue name will be updated with new name and success message is displayed to the user.
<br><br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%209/Documentation/updateSuccess.png">
<br><br>
Before Update
<br><br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%209/Documentation/DB.png">
<br><br>
After Update
<br><br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%209/Documentation/DBUpdate.png">
<br><br>
To delete particular venue details user can provide the venue name and can click on delete button. 
<br><br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%209/Documentation/delete.png">
<br><br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%209/Documentation/deleteSucess.png">
<br><br>
Then the entire json object related to that particular venue name will be deleted from the collection.
<br><br>
<img src="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/blob/master/Lab%20Assignment%209/Documentation/DBDelete.png">
<br><br>
Click here for <a href="https://github.com/Sridevi333/CS5551_Sridevi_Labassignments/tree/master/Lab%20Assignment%209/Source">Source Code</a>


