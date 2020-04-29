Welcome to the ScannerApp2 wiki!

This includes all of the code and the schema for the database 

**Where to find certain files. **

ScannerProcessor File 

    DataLibrary\BusinessLogic\ScannerProcessor.cs 

    This file contains the methods to run the stored procedures that pull the information from the database tables and 
    also inserts into the database tables. The pass() method that checks the IDs’ information is also in this file.  

  

SqlDataAccess  

    DataLibrary\DataAccess\ SqlDataAccess.cs 

    This file contains the code that will execute the stored procedures to get information to and from the database.  

  

HomeController 

ScannerApp2\Controllers\HomeController.cs 

    This file contains code for the windows authentication and the methods for ScannerLog . It also contains the code to 
    insert data into the accessLog.  

Scanner1, Scanner2, and Scanner3 

    ScannerApp2\Views\Home\Scanner1.cshtml 

    These are pages that run in their own iframe and display in the index. Scanner1, Scanner2, and Scanner3 display images 
    that are named accordingly by IDCardNumber. This is the portion that changes the border color, inserts the image and 
    displays the Data from underneath the image. 

 

Index 

    ScannerApp2\Views\Home\Index.cshtml 

    The Index is the main web page. It has three iframes, label, editor, dropdown list, and submit button. 

 

ScannerLog 

    ScannerApp2\Views\Home\ScannerLog.cshtml 

    The ScannerLog displays a table of all the scans.  It contains data of AccessLogID, AccessLocationID, StationID, 
    AccessDate, IDCardNumber, and DeclineReason. 

 

Web.config 

    ScannerApp2\Views\Web.config 

    The Web.config contains a connectionString to connect to database. 

 

**Stored Procedures **

There are 6 stored procedures. 

They are all available in the schema provided in the github link.  

The Select_Information will select and return the information that needs to be tested.  

The Insert_Accesslog will take the information that we want inserted into the AccessLog table. 

The LastThree_AccessLog will return the three most recent records in the AccessLog table, so they can be displayed in the screen. 

The Load_ScannerLog will return all the values in the AccessLog table. 

The Load_Location  

The Load_Employees  