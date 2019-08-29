# Pet projects list

Those projects should take from 1 to 4 weeks.
If you're looking for something simpler try [[Introductory coding assignments]]

## [[HR buddy]]
Aplikacja do zarządzania procesem rekrutacji dla MSP

## [czy zdążę na pociąg](https://github.com/maciejjankowski/czy-zdaze-na-pociag)
Sprawdzanie pozycji i dojazdu z googlemaps. Odświeżanie strony. Rozpoznawanie pociągu z biletu np. z maila albo z wpisanej stacji. Powiadomienia SMS albo push notifications

## [lunch menu](https://github.com/maciejjankowski/wordpress-lunch-menu)
embeddable lunch menu with notifications and emails 

## [codecool coding dashboard](https://github.com/maciejjankowski/cc-dashboard)

## Project2: [Retro tool](https://github.com/maciejjankowski/retro-tool)


## Project3: [Service planner with sms notifications](https://github.com/maciejjankowski/service-planner)


## Project4: [Focus day companion](https://github.com/maciejjankowski/focus-day-companion)

## Project 5: [Youtube DJ](https://github.com/maciejjankowski/youtube-dj)

## Game of life on launchpad
### Difficulty & Time involvement
1/5, 2-3 days, depending on previous knowledge.
* implement game of life using launchpad as display device
* design the architecture for view interchangability, i.e. if we decide to switch the display device

## [Recurring Checklist](https://github.com/maciejjankowski/recurring-checklist)


## [drip email marketing tool](https://github.com/maciejjankowski/drip-email)
### Difficulty & Time involvement
5/5, 2 weeks. 1 API to use, extensive architecture required, multiple libraries and components to be used.
### Description
Tell stories over email - prepare episodes and send them at time intervals to your mailing list.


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