# Pet projects list
## [[HR buddy]]
Aplikacja do zarządzania procesem rekrutacji dla MSP

## czy zdążę na pociąg S
prawdzanie pozycji i dojazdu z googlemaps. Odświeżanie strony. Rozpoznawanie pociągu numeru pociągu z biletu z maila. Albo z wpisanej stacji. Powiadomienia SMS albo push notifications

## lunch menu
embeddable lunch menu with notifications and emails 

## [codecool coding dashboard](https://github.com/maciejjankowski/cc-dashboard)
### Difficulty & Time involvement
4/5, 2 weeks. 2 APIs to use, RaspberryPI configuration. 
### Description
This a dashboard which we can display on the projector.

It should contain:
* github statistics for every registered team
* list of workshops happening within next 2 weeks
* list of taken and free PA and consultations slots based on calendar
* successes: Passed PA, GO, Jobs

### User stories
* I want be able to see daily/weekly progress and volume of commits in all teams (overview)
* I want to be able to see which workshops are happening in current and following weeks 
* I want to see who booked PA, consultations and trial interviews
* I want to be able to see how many consultation and PA slots are left
* I want to be able to schedule a trial interview or a consultation with any mentor
* I want the dashboard to adaptively change information displayed
  * In the morning until 9:00-10:00 it should display the time remaining until 10:00
* It should display the upcoming workshop
* It should run on raspberry pi with chrome [kiosk mode](https://stackoverflow.com/questions/39068389/opening-chrome-browser-in-full-window-or-kiosk-mode-on-windows-7) and [on-screen keyboard](https://chrome.google.com/webstore/detail/google-input-tools/mclkkofklkfljcocdinagocijmpgbhab)

## Project1: Import tasks from google spreadsheet to Trello
### Overview
We have a spreadsheet which we need to transfer to trello tasks. Please save us from clicking :)
### Difficulty & Time involvement
1/5, 1-2 days. 1 APIs to use. 
### Tech
* python
* http
* API
### You will learn
* how to accesss external API
* google spreadsheets API
* trello API
### User stories
* I want to be able to convert my spreadsheet to trello tasks. This is one-time job, but we might want to import more such lists in the future

## Project2: Retro tool
### Overview
Write an application which will help us do more effective retros. We need ability to go back in time and see if we improved upon the things we discovered on our last retro. 
### Difficulty & Time involvement
2/5, 1 week. Generic web application with login.
### User stories
* As a user I want to see a list of issues from the previous retro and mark them as either "still needs fixing" or "fixed").
* as a user I want to add new issues in columns: start doing, stop doing, continue doing during the collection phase
* as a user I want to be able to vote on issues after the collection phase
* I want to be able to add notes to retro item


## Project3: SMS/voice call reminders for meetings/calendar
### Overview
Some people live by doing services (hairdressers, barbers, etc.) and they want their clients to turn up. It would be nice to help them by sending SMS reminders to their clients
### Difficulty & Time involvement
3/5, 1 week. 1 APIs to use, user login, 2-3 simple views.
### Tech
* python or java
* http
* API
### You will learn
* how to accesss external API
### User stories
* I want the system to send reminders to my clients based on meetings I have in my calendar (their number will be in the notes field)


## Project4: Focus day helper
### Difficulty & Time involvement
3/5, 1 weeks. 3-5 views
### User stories
* as a user I want to be able to propose a topic and it's length (15, 30, 45, 60 minutes) to the topics pool
* as a user I want to to able to view a list of topics in the pool as well as in two or more groups (column view)
* as a user I want to to able to vote on the topics I'm most interested in (as many as I want)
* as a user I want to see the time and session name
* as an admin I want to be able to assign a project to a group (column)
* as an admin I want to to able to sort the list of topics within 2 groups (each group has it's own list)


## Project 5: Youtube DJ
### Difficulty & Time involvement
4/5, 1 weeks. 1 APIs to use, intermediate JS required.
### user stories
* I want to be able to load two music videos and play them simulataneuosly as "deck A" and "deck B" 
* I want to be able to maintain a pool of favorite videos to play next, assigned to either "deck A" and "deck B"
* I want to be able to cross fade the volume between the two
* I want to be able to adjust playing speed of the videos

## Project 6: iMessage stickers
### Difficulty & Time involvement
1/5, 2-3 days. Learning new environment (OSX).
* create iphone "app" with warsaw-themed iMessage stickers (Apple OS X only)

## Game of life on launchpad
### Difficulty & Time involvement
1/5, 2-3 days, depending on previous knowledge.
* implement game of life using launchpad as display device
* design the architecture for view interchangability, i.e. if we decide to switch the display device

## Recurring Checklist
### Difficulty & Time involvement
2/5, 1 week1. Single page app. Easy interface
### Description
There are activities which should happen regularly.
### User stories
* I want to add items to the list and mark how often they should be ticked off and their priority
* I want to view the list of items to be checked based on frequency, urgency and how long that item was not checked

## drip email marketing tool
### Difficulty & Time involvement
5/5, 2 weeks. 1 API to use, extensive architecture required, multiple libraries and components to be used.
### Description
Tell stories over email - prepare episodes and send them at time intervals to your mailing list.

[drip email project description](https://github.com/maciejjankowski/drip-email)


## Face recognition and automatic attendance list
### Difficulty & Time involvement
Unknown. 1 API to use, new concepts to be learned.
### Description
Recognize all people entering codecool and track their entry time using RaspberryPI & camera

## "Capture the flag" grading app
### Difficulty & Time involvement
4/5, 2 weeks. Extensive architecture required, multiple libraries and components to be used, multiple views
### Description
There is an upcoming coding competition, where students are given a set of coding challenges to use as many technologies as possible. For this to be fair there is a need to track the completion of subsequent challenges.

The key components of the system are:
* leaderboard, showing points achieved and participant's level
* registration, where participants provide their name, and a link to their application
* admin part, allowing to start and stop the competition. Stop automatically shows the winner.
* tracking how much time was spent per user and their assignment
* monitoring task completion with API calls

### Monitoring
* Monitoring/time tracking is done by the background task
  * each registered application is being pinged with HTTP requests
  * each assignment/challenge has a set of URLs which are being used to test if the assignment has been implemented
  * each test should send a JSON message and should receive JSON response in the expected format


## Simple online quiz
### Description
A simplified clone of kahoot quiz. It does not need a fancy editor, because it will be for internal use.
### Difficulty & Time involvement
2/5, 1 week. Easy interface, about 3 views, login
### User stories & requirements
* I want to be able to create online quiz containing single choice questions
* I want to be able to start quiz for multiple participants
* I want to be able to see the summary/leaderboard
* I want to be able to set time limit for questions
* Each question has either textual (markdown text or code snippet) or image as a question
* Each answer can be either textual or an image

## Video learning platform
### Description
Simple video learning view.
### Difficulty & Time involvement
3/5, 1 week. Easy interface, 3 views, using quite easy youtube api, syntax formatting, markdown components

It consists of several elements:
* embedded video player (youtube)
* Content Area which shows:
  * pieces of text or code snippets based on video position
  * links to kahoot quiz or simple online quiz
* Summary Area which appears after the video finishes playing, containing links to external resources with their description