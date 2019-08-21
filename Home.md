Welcome to the technovationslp-backend wiki!

# Users

The application is intended to be used by:
* **teckers** Main consumers of the programs provided by the organization, for many of the programs they are supposed to be kids
* **parents** Parents/tutors of the teckers.
* **staff** People helping to achieve success in any of the programs 
* **mentors** People helping specifically with mentoring to teckers
* **administrators** People guiding the programs. An administrator belongs to staff as well.  

## Mentors

Teckers can be assigned to one or more mentors by administrators people in order to allow mentors to monitor the
progress of their mentees   

# Session

A session entity corresponds to the common classes day Technovation people have every Sunday. 

Administrators should be able to create sessions with information for mentors, teckers, parents and staff. 

Some features are linked to sessions:
 * Users can confirm attendance to any session
 * Staff can create surveys to be answered by any of the group of users per session
 * Staff can send information to any group of users per session like announcements that need (or not) to be confirmed of received/aware.  

* Surveys are not part of MVP

# Stars

A star means a recognition given or received. Any user can give stars to any other user along with a message to explain the nature of the recognition.

* Stars are not part of MVP

# Deliverables   

A deliverable corresponds to something that the tecker must complete on a specific date. 
It can be linked to a session in three ways:

- Work on deliverable starts on a specific session
- The deliverable must be completed before a specific session
- The deliverable will be developed as part of the work on a specific session

Teckers and parents can review the list of deliverables filtering by session or see them all together as well 
as check the deliverable to indicate it has been completed from the tecker perspective.

Mentors must accept/reject deliverables of the teckers along with a comment to indicate what are they missing.

A deliverable can be in one of 6 status:
- ToDo
- In Progress
- Ready for review
- Accepted
- Rejected
- Blocked - Set by the tecker or mentor along with a comment
- Overdue - when the deliverable hasn't been delivered after the deliver date

* If the deliverable falls into blocked status a warning must be sent to mentors and administrators. 
* Warnings are push notifications along with an email

# Events

The applications can be connected to one or more google calendars so we have the ability to show any events.

Administrators can choose events to send notifications to users.  

* events are not part of MVP 

# Programs

Administrators can create programs. A program consist of a catalog with name and description for every program only.  

# Program Batch

In order to use a program, it has batches. A batch corresponds to a program carried out on specific dates, it has a start date and an end date.

A batch is defined by a name for the batch, start date, end date and description

Most of other entities are related to a batch program:

- User can be associated to one or more batch programs except administrators 
- A session belongs to one batch program
- Every batch program can be connected to a different google calendar, so events belong to a batch program   


## Batch history

Any staff user can add events to the history of the batch so general public can follow the success of the programs through this history

## API

The API is explained [here](API)
