#UIC CS Faculty Scheduler

## Team Members:
**Bryan Spahr**: Project Lead, backend code, SQL, user management logic, classes information logic  
**Shanon Mathai**: Head Developer, frontend code, web/form layout  
**Amber Moore**: Project Manager, frontend code, calendar implementation   

[Live Demo](http://lug.cs.uic.edu:8091/schedapp/) 
This will not work after Saturday May 9, 2015.

## Client 
  Professor Troy, who in charge of choosing which CS professors teach each class every semester for the following semester. We chose this project as a potentially viable solution to this manual task by choosing professors using a web application. Bryan did some undergraduate research the previous semester by writing a Java GUI application to attempt to schedule CS professors for their respective classes. This semester’s web application will be a fulfillment of that project by making a fully functional web application that will accomplish all of Professor Troy’s needs.   

## Requirements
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

## Use Cases
![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/wiki/Use Cases/uc1.jpg)

![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/wiki/Use Cases/uc2-1.jpg)
![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/wiki/Use Cases/uc2-2.jpg)

![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/wiki/Use Cases/uc3.jpg)

![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/wiki/Use Cases/uc4-1.jpg)
![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/wiki/Use Cases/uc4-2.jpg)

![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/wiki/Use Cases/uc5.png)

![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/wiki/Use Cases/uc6.png)

![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/wiki/Use Cases/uc7.png)

![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/wiki/Use Cases/uc8.png)

## Specifications  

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

**Scenarios**

![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/wiki/Specs/spec1.png)

![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/wiki/Specs/spec2.png)

![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/wiki/Specs/spec3.png)

## Individual and Group Prototypes
**Bryan's**
![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/wiki/Prototypes/Individual/IMG_3612.JPG)

![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/wiki/Prototypes/Individual/IMG_3613.JPG)

![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/wiki/Prototypes/Individual/IMG_3614.JPG)

**Shanon's**
![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/wiki/Prototypes/Individual/Image (2).jpg)

![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/wiki/Prototypes/Individual/Image (3).jpg)

**Amber's**
![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/wiki/Prototypes/Individual/pt1.png)

![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/wiki/Prototypes/Individual/pt2.png)

![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/wiki/Prototypes/Individual/pt3.png)

**Final Prototypes**
![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/wiki/Prototypes/Picture1.jpg)
![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/wiki/Prototypes/Picture2.jpg)
![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/wiki/Prototypes/Picture3.jpg)
![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/wiki/Prototypes/Picture4.jpg)

**Client Feedback/Suggestions on Prototypes:**

All current aspects of the project drawn in the prototype (weekly grid, drag and drop feature) were correct as required. Suggestions were to add more information to the Courses page. Each course should show the number of sections, the instructor, and etc via table.
There should be a listing of all the schedule courses on website. This list is given to the administration for approval and faculty and staff will be able view for the semester. 

## Alpha Release 

**State of Project: Layers Completed**
* Weekly grid display for scheduling course (Monday - Friday)
* Drag/Drop courses to schedule feature
* Remove a course option
* Duplicate course

**Current Screenshots**
* (see screen shots below)

**State of Project: Goals Not Completed:**  
* Saving the schedule – We wanted the user to have an option of saving the current schedule. FullCalendar’s API is difficult to use and it wouldn’t allow us to add to the database from the schedule, so we weren’t able to implement it in time. Also, FullCalendar's save examples are in PHP, which makes things harder to translate.
* Search/Filter – We wanted the user to be able to search and filter out course on the Schedule page. We're still figuring out how to write small JQuery scripts in the page to do this.
* Displaying course information – When a course is added to the schedule, we wanted to display its information via popup or tooltip. 

## Alpha Testing Results

**Tasks to Complete**  
![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/wiki/Alpha%20Release%20Stuff/firsthalf.png)
![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/wiki/Alpha%20Release%20Stuff/secondhalf.png)

*Interview Questions*  
![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/wiki/Alpha%20Release%20Stuff/QuestionairefirstHalf.png)
![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/wiki/Alpha%20Release%20Stuff/Questionaire2ndHalf.png)

**Results/Analysis**  

*Task 1:*    
To complete the first task, the user had to log in (we provided username and password), find the Tools page, find the Schedule Page, then locate the list of courses and drag a course to the calendar.  
![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/wiki/Alpha%20Release%20Stuff/LoginPage.png)
![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/wiki/Alpha%20Release%20Stuff/ToolsNav.png)
![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/wiki/Alpha%20Release%20Stuff/SchedulePage.png)

Analysis:  
Majority of the testers found it difficult to locate the Schedule page because it is hidden under the Tools tab. Naming the page Tools was not obvious. 
Majority of users also did not find using the scheduler intuitive. There was not enough signifiers to imply how to drag/drop courses.

Feedback/Suggestions:  
The Schedule Page should be the first thing the user sees when logging in. There should a tab for the Scheduler should be to the far left in the list of tabs.
Adding signifiers and enough information on teaching the users how to use the scheduler.
Change the color of the UIC logo (the home button) to a less saturated color so that it doesn’t distract the user when using the other page.

*Task 2:*  
To complete the second task, the user needed to single a course and drag it to its proper slot.  
![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/wiki/Alpha%20Release%20Stuff/SingleClickAddCourse.png)

Analysis:
No users found it easy to this task because there were no instructions on how to complete it. After knowing how to use it, users didn’t find it useful and prefer the single click to do something else, like pop out course information.

Feedback/Suggestions:  
Single click should show course info via a pop out or tooltip(window).  
course info  

*Task 3:*  
To complete this task, the user must right on a course in the calendar and they would be prompt with a confirm message for removing a course.  
![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/wiki/Alpha%20Release%20Stuff/RemoveCourse.png)

Analysis:  
The user found this easy (after being told how to use it), but there were conflicts with the browser. A right click also displays a menu not relating to the Schedule, so it would confuse the user.  
![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/wiki/Alpha%20Release%20Stuff/RemoveCourseConflict.png) 

Feedback/Suggestions:  
Build a trashcan to dump course not needed into.   

Other Feedback/Suggestions:  
* Implement a Add Course and Instruction tool
* Provide more signifiers 
* Course page static side menu
* Block out certain for special course and special events (Grad courses, Special lectures)
* Add search icon on filter (magnifying glass)

**Client Feedback/Suggestions:**

All current aspects of the project completed are done correctly (weekly grid, drag and drop feature). Suggestions were to add more information to the Courses page(see below). Each course should show the number of sections, the instructor, and etc.
![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/wiki/Beta%20Release%20Stuff/courses.png) 
Another suggestion was to display course information on courses dragged into the schedule via popout or tooltip (i.e. displaying the course name, credit hours, instructor, etc.).
Lastly, there should be a listing of all the schedule courses on website. This list is given to the administration for approval and faculty and staff will be able view for the semester. 


## Beta Release

**State of Project: Layers Completed**
* Weekly grid display for scheduling course (Monday - Friday)
* Drag/Drop courses to schedule feature
* Color coded courses
* Saving the state of schedule and switching semesters 
* Remove a course option
* Clearing the schedule option

**Current Screenshots**
* The home page. When users access the site, this what they will see. Each X00 level is a different color.
![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/wiki/Beta%20Release%20Stuff/without.png) 

* Switch Semester button with confirmation. When the user switches the semester, they have the option of Fall or Spring.
![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/wiki/Beta%20Release%20Stuff/switchconfirm.png) 

* Fall Semester.
![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/wiki/Beta%20Release%20Stuff/fall.png) 

* Spring Semester.
![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/wiki/Beta%20Release%20Stuff/spring.png) 

* User also have and option of clearing the current schedule.
![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/wiki/Beta%20Release%20Stuff/clearconfirm.png)

* Mouse Over. This is for users to see the name of courses in the list.
![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/wiki/Beta%20Release%20Stuff/mouseover.png)

* Right Click for course information. For users to edit or remove courses, they would right click.

![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/wiki/Beta%20Release%20Stuff/rightclick.png)

**State of Project: Goals Not Completed:**  
* Search/Filter – We wanted the user to be able to search and filter out course on the Schedule page. We're still figuring out how to write small JQuery scripts in the page to do this.
* Sections - Coming soon to a theater near you
* Course listing - there should be a listing of all the schedule courses on website. This list is given to the administration for approval and faculty and staff will be able view for the semester. 

## Beta Testing Results

Error criteria: Dropping of a course and unexpected result as well as mistakes  
**Tasks to Complete** 

*Schedule a CS 211 section at 11* 
  
- Tester 1  
  Error count: 3  
  Time on task: 20  
NOTES: Unexpecting ghosting effect  

- Tester 2  
  Error count: 0  
  Time on task: 15  
NOTES:   

- Tester 3  
  Error count: 0   
  Time on task: 15  
NOTES:   

*Schedule a 500 level class on Tuesday/Thursday*

- Tester 1  
  Error count: 0  
  Time on task: 10  
NOTES:   

- Tester 2  
  Error count: 2  
  Time on task: 10  
NOTES: Unexpecting ghosting effect  

- Tester 3
  Error count: 2  
  Time on task: 20  
NOTES: Unexpecting ghosting effect, expected the  15 min intervals for properly setting end times on T/Th  

*Clear All*   

- Tester 1  
  Error count: 0  
  Time on task: 2  
NOTES: 

- Tester 2  
  Error count: 0  
  Time on task: 2  
NOTES: 

- Tester 3  
  Error count: 3  
  Time on task: 5  
NOTES: Didn't notice the button quickly

**Results/Analysis**

Here's a chart comparing the Alpha Release to the Beta release. We see that there's a huge difference between the two testing sessions. All tasks being done were the same, but since the Alpha release, the ways to complete the tasks were change. That is why tasks that took the shortest amount of time during Alpha release took longer during the Beta Release.

![](https://raw.githubusercontent.com/pizzaboy314/uic_cs_faculty_scheduler_web/master/wiki/Specs/CompareResults.png)

## Public Release

**Current State of Interface**

*What's Completed:*

*User can view Scheduler from "Schedule" page*

- They can drag Courses from course list located to the left. Each X00 level course is a different color.
- They can also filter/search for specific courses vie the Search bar.
- Once a course is drop on calendar, it is automatically save.
- They can switch from Fall and Spring Semester with automatically saved work with "Switch Semester" button.
- They can clear the current schedule being worked on.
- They right click a course in the schedule to remove it from schedule.

*User can view list of CS courses from "Courses" page*

- This is just a reference page.

*User can view list of CS Faculty from "Faculty" page*

- This is just a reference page.

*User can view "About" page*

- This is for information on the Scheduler tool.

*User can view "Contact" page*

- This page has our client information for now.

For details, see live demo.

**Client's Feedback**   

*What do you think of the overall design of the website?*

The overall design was similar to a Google Calendar layout, which makes lots of sense for this project.   Following that layout design was smart because anyone who was familiar with Google Calendar (or similar calendar programs) should be able to use the application with a very small learning curve.

*Do you like the color scheme? (I.e. no highly saturated colors)*

Color schemes seems to work well.  The color scheme was used to highlight the data at various level.  Being able to identify the various levels of data was a requirement for the application and the use of colors was a good solution to that issue.

*Is there too much of a learning curve? (Easy, Medium, Hard to use)*

Not much learning as the program follows design from other well-know applications.

*Is there enough error recovery option? Does it minimize error possibility? (Undo-options, Save-option)*

Perhaps not.  I don’t recall an undo-option.  The information is automatically saved to the back-end database.  Note, the application should not have many error recovery requirements.  So we didn’t discuss this with the team.  

*Is there anything missing?*

A better way of identifying multiple sections of the same course versus multiple meeting times for a single section of a course is my biggest “want-list” item.   There is a basic way of doing this, but a more intuitive/clever manner would be nice.   Not sure that I know what this better way would be.

*Is there anything missing? (Cont.)*

A better way to connect the faculty with the courses would be nice.
A way to show only specific subsets of the courses would be nice.  Of course this is also asking for a way to define any number of subsets, which makes the request a bit more complicated.  

*Is there anything that should be remove and/or changed?*

There was an issue with the move that needed to be resolved.  I know they were working on this and was hoping to resolve it between the time I last demoed the application and now. 

*Additional Feedback:*

Overall I thought the project was good.  The drag and drop feature was a nice idea.  I would never have thought of that myself.

**Live Demo**   

Link [here](https://youtu.be/HEwfGPOY19Y)

