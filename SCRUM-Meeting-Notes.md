SCRUM Meeting Session Logs For Project 2, Team “Babbage”
------------------------------------------------------------------------------------------------------------------

SCRUM Master and Team Leader Keaton Boardman
Former SCRUM Master John Mulloy from 12/11/2019 to 12/23/2019

SCRUM Meeting 1: 12/11/2019 -->

Meeting Started: 3:25pm
Team Leader: Keaton
SCRUM Master: John Mulloy

Members of Team: Jonathan Lui, Ben Learn, Simon, John Mulloy, Rabia

Temporary Git Repository: GroupTestRepo

Branches of Temporary Repository are:
master, dev, feature
jonathan
Johnm
ben
simon
rabia
keaton

Kamban Board Lists:

Extra (Optional)
Backlog (Behind Schedule)
To Do (Future Due Date)
In Progress* (Has to Render Visual Output)
In Testing (Output is not nessesarily correct, in process of testing with Test Classes)
Completed (Output must be correct and pass all Test Classes made)

*If it’s considered to be in progress, some code
should be pushed to the github

Meeting Ended: 3:47pm

---------------------------------------------------------------------------------------------------------------------
SCRUM Meeting 2: 12/12/2019 -->

Meeting Started: ~4:00pm

We set up admin forums

Robia still needs to join our Team's Discord, Trello Board, and Github Team.

We must define if we’re going to pursue the bonus criteria.

The Team Lead, Keaton, needs to schedule an appointment with the client.

-We will go over the ERD

-We need to ask the client what is the criteria for searches that need to be tracked
-Make wire frame UIs before meeting, describe wire frame UIs to client in meeting
-Go over ERD with point of contact (POC)

*CRUCIAL: for every search made by patient, make record of search type

customer surveys will implement a doctor survey and a office survey: 2 separate 5 Star Reviews and text box for comments/reviews, of both Doctor and Office Location;
One 5 Star Review and Text Box, for comments/review of the Doctor; One 5 Star Review and Text Box, for comments/review of Office Location;

client criteria to tackle:
C1 & C2
D1 & D2

(nail down the field names pretty quickly on objects)

will have a master orgs will have security and objects w/ fields
-everyone will have sandbox orgs using Unlocked Packages with Visual Studio Code, SFDX CLI: Command Line Interface

will asign tasks on Trello next meeting

Meeting Ended: 4:33pm

--------------------------------------------------------------------------------------------------------------------
SCRUM Meeting 3: 12/16/2019

start time: 2:38pm

Today:
-Robia is not here today
-Ben looked up more about communities and the master org
-Ben and Jonathan finished putting the necessary fields together

-Keaton went over customer objectives and doctor objectives both 1&2 for each
-Keaton updated the Trello board and is open to modifications
-Keaton after creating the community user org, after the master detail relationships are set up, after the community users are set up, Keaton is going to go into the Git up, into the Wiki to create the master detail relationships documentation purposes

-Simon worked on the ERD with Ben and Jonathan

-John put SCRUM notes into the wiki, as always
-John looked at Trello board to see his assignment

Meeting Ended: 2:48pm

--------------------------------------------------------------------------------------------------------------------
SCRUM Meeting 4:
Date: 12/17/2019

Start: 3:22 PM

Last night John and Keaton did the wire page

Wire frames almost all done

Yesterday, Ben went through the org and finished all the objects and fields
-He says he may get rid of the account look up
-He says he is trying a validation rule in it’s place
-Simon helped with custom objects and custom fields

-Ben was called off by Harvey in the middle of the meeting-

—
Meeting End: 3:36 PM

------------------------------------------------------------------------------------------------------------------
SCRUM Meeting 5:
Date: 12/18/2019

Start: 3:55 PM

-Ben made a new playground and pushed the new metadata to the master playground
-CRUCIAL: Ben created the OFFICIAL Repository for Project 2: babbageprod
-CRUCIAL: Keaton created the following branches for the babbageprod repository:
master, dev, feature, ben, jonathan, keaton, simon, johnm
-On line 27 or 28 there is a tag that says site admin. Change the name to your user name so you can push to your repo.
-Must enable communities before pushing as well.
-Ben finished button testing for a function on the community user domain.
-Simon didn’t do anything related to the project.
-Jonathan didn’t do anything related to the project.
-John Mulloy didn’t do anying related to the project because he’s finished the wire frames he was assigned.
-Keaton did the customer wire frames.

-Keaton has been doing the Trello Board and decided to bump up deadlines.

-Ben recommended that we do something earlier

-Get Started on the project for monday

Meeting Ended: 4:15 PM

---------------------------------------------------------------------------------------------------------------------
SCRUM Meeting 6:
12/19/2019

Start: 8:38 PM

-Ben pushed repo to the Git
-Team client meeting happened and we revised the wireframe

-We need to clone the repo and put them on our scratch orgs

-Next time we’ll use a slideshow for client meetings

Meeting Ended: 8:50 AM

-------------------------------------------------------------------------------------------------------------------------
SCRUM Meeting 7:
12/22/2019

NOTE: John M. Did not post the notes to this SCRUM Meeting before he was removed from the team by Revature...

------------------------------------------------------------------------------------------------------------------------
SCRUM Meeting 8:
12/23/2019

Meeting Started: 4:20 PM

-John M. and Simon were removed from the Team and the Batch by Revature on this date at approximately 3:30 PM. 
-Team Leader Keaton took over as SCRUM Master

-Ben had helped Simon write an Apex Controller to search for the four Doctor criteria on the Customer Search Page
-Also wrote Apex Method in Controller to INSERT new records on Appointment cObject when Customer requests a new Appointment
-Simon pushed his code to his branch
-Need Lightning Aura Component Pages before merging with dev branch.
-John M's Controller INSERTs records of Customer Searches for Doctors
-Ben will merge John and Simon's branch

*NOTE: Since Simon and John M. are gone, the Team Leader (Me) re-assigned Tasks:
-Ben: Customer Search Page component, Apex Controller for INSERTION and Search
-Jonathan: Doctor Appointment component, Apex Controller for Confirmed, Rejected, Completed, Pending, Rescheduled
-Keaton: Customer Appointment component, Apex Controller for querying Appointment__c Object in Org, and display the Status__c picklist values in field for Object revealing status of Appointments.

-Jonathan: Wrote the Data Factory Apex Classes for INSERTING data into Org.

Meeting Ended: 4:30 PM

--------------------------------------------------------------------------------------------------------------------------
SCRUM Meeting 9:
12/24/2019

Meeting Started: 8:42 AM

-Ben: Worked on 5 to 7 minute presentation for Heroku and he worked on his Aura Components, Javascript Controllers, and Apex Controllers.
*NOTE: Jonathan will present Apps such as Salesforce A etc. Keaton will present External Email Services using Gmail and Microsoft Outlook.
-Jonathan: Finishing the programing for Doctor Appointment Apex Controller and Aura Component Page, Surveys, and Searches. Finished the Data Factory today.
-Keaton: Almost finished programming Apex Customer Appointment Controller, Aura Component Page for Customer Appointment Page, and the .js Controller.

Meeting Ended: 8:47 AM

-------------------------------------------------------------------------------------------------------------------------
SCRUM Meeting 10:
12/26/2019

Meeting Started: 8:35 AM

-Ben: Finished first part of the Customer Search Page
-Keaton: Completed first part of the Customer Appointment Page
-Jonathan: Working on Doctor Appointment Page.  Jonathan's Data Factory has been used by Keaton and Ben for testing their pages/Apex Controllers. The Data Factory works well.

--------------------------------------------------------------------------------------------------------------------------
SCRUM Meeting 11:
12/27/2019

Meeting Started: 9:09 AM

-Jonathan's Doctor Appointment Page and Apex Controller is finished.
-Ben's Search Page is finished. He is ready for Keaton to create the Reports on a Dashboard. Ben discussed what parts of the project are left that we need to finish in order to reach 100 points.
-Keaton: The Customer Appointment Page and the Apex CustomerAppointmentController is completely finished. Keaton is assigned to create the following Reports: graphs showing the Customers' search frequencies of Doctors' Specializations, Languages, and their sex. Keaton will also make a report chart showing the number of times each doctor has been booked in the last year. Lastly, there will be a report of possible problem Doctors only booked once by 5 different patients or more within one year.
NOTE: Keaton completed the Dashboard and Reports on 12/29/2019.

Meeting Ended: 9:25 AM

--------------------------------------------------------------------------------------------------------------------------
SCRUM Meeting 12:
12/30/2019

Meeting Started: 8:56 AM

-Ben: All 3 of us meant in a meeting, merged all branches, fixed bugs on Search Page, Enhanced the picture/graphics of the Community Pages UX for users in Search Page and Home Page;
-Jonathan: Updated his documentation in the Wiki; merged all of his branches, fixed bugs, and programed crucial features on Search Page with Ben
-Keaton: The Dashboard containing the Reports for the amount of times a Doctor is booked in the last year and a Report in the form of 2 graphs displaying the number of times specific Specializations were Searched in relation to the Doctor sex and the Languages the Doctors speak in relation to Specialization. Updated the Changelog for 5 hour time offset issue when displaying the Start Time from the Appointment Object, (8:00 AM displayed as 1:00 PM, defaulted to Greenwich Time, removed 5 hour offset inside Controller); Updated SCRUM;

Ben also discussed Validation Rules with Harvey

End Time: 9:00 AM