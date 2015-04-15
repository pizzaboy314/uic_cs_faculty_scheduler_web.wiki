**Team Members:**  
Bryan Spahr: backend code, SQL, user management logic, classes information logic  
Shanon Mathai: frontend code, web/form layout  
Amber Moore: frontend code, calendar implementation  

**Client:**  
  Professor Troy, who in charge of choosing which CS professors teach each class every semester for the following semester. We chose this project as a potentially viable solution to this manual task by choosing professors using a web application. Bryan did some undergraduate research the previous semester by writing a Java GUI application to attempt to schedule CS professors for their respective classes. This semester’s web application will be a fulfillment of that project by making a fully functional web application that will accomplish all of Professor Troy’s needs.   

**Requirements:**  
*User Page*  
* Every instructor will have a user page containing their data  
* Every instructor will be able to edit their own data, with Troy as super admin  
* Data should include all fields from main UIC CS faculty page, with the addition of three class pick fields for their desired teaching classes for the following semester. Also included should be their preferred course load by # of classes and any department groups they are a part of (like EVL)  

*Edit Semester Schedule*  
* There should be a form to search/filter classes on this page  
* There should be an drag and drop calendar editor for placing class in slots for the following semester  
* There should also be a view calendar page with various filters such as instructor,  special department grouping, etc  

*Edit CS Classes / Offered Classes*  
This page has two parts:  
* Edit and/or add CS course data (sort of an improved course listing)  
* Choose from said listing which classes will be offered for the following semester The instructor picker will use this to schedule instructors.  

*Generate Instructor Roster*  
* Based on the data stored in each user page (including teaching picks), this page will show the classes currently set to be offered, and can semi-randomly generate a teaching roster for said classes  
* The back-end for this generation will use instructor load data, their course picks, and random numbers to try and satisfy all requirements with no conflicts  


**Specifications**  
*Functional*  
* Web application  
* Easy to use menu on every page  
* Interface to drag and drop classes into a calendar  
* Interface for professors to state course preferences  
* Ability to add classes/section to choose from  
* User management interface (add/remove users)  
* Ability to add special constraints on classes  
* Possibly e-mail notifications  

*Technical*  
* Hosted on a Tomcat web server (people.uic.edu)  
* MySQL for the database   
* Bootstrap 3  
* HTML  
* JQuery 2.x  
* Java with Spring for backend  
* May be hosted on another server  

**Group Prototypes**  
![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/Prototypes/Picture1.jpg)
![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/Prototypes/Picture2.jpg)
![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/Prototypes/Picture3.jpg)
![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/Prototypes/Picture4.jpg)

**Alpha Release Results**  
*Requirements*  
The report should include:  
* The layers completed
* Current screenshots
* A brief section explaining what you wanted to do but weren't able to accomplish, and why
You must also report:  
* The tasks you used for testing
* The questionnaire or interview questions
* A report and analysis of the results of the alpha release testing, along the three criteria listed in the section above

*Tasks to Complete*  
* Add a course to the schedule
* Duplicate the course, relocate
* Remove the course

*Interview Questions*  
Task 1:  
* Was finding the Schedule Page easy?
* Was adding a course to the Schedule intuitive?
* Would it help to have signifiers for dragging/dropping a course?  
Task 2:  
* Do you think a single click is a good method for duplicating course?
* Should the single do something else?
* Did you find it easy to modify the course after it has been placed?  
Task 3  
* Do you think a right click is good method for removing a course from the schedule?  
Other questions  
* Do you think we structure the tabs properly?
* Can you tell that it is a tool for scheduling?
* Is it obvious what each page is for?




