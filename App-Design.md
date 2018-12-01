# Sensei Workshop Design Ideas

**App = Data + Views**

Building applications is a matter of defining the right data structures and
the views that allow you work with the data. 

This page provides an overview of how the Sensei Workshop code is constructed.


## Data

The following key datatypes form the backbone of the app

* Student - name, email
* Project - name, slides, date
* Team - project, date
* Member - team
* Workshop - team
* Message - member, sender, text


## Views

These views create the user experience (UX) for the app

* Home - overview of process
* Workshop - windows for team
* Slides - serve as workshop guide
* Whiteboards
    * MyView - share message or URL with others, click to edit
    * YourView - shared with me, click to browse
* Review
    * Request review
    * Scorecard (page, designer, reviewer, score, requirements, notes)
    * Feedback
    * Cooperative & Helpful
* Workshop List - New, Join
* Register


## Milestones

* Workshop Window
    * Show slides
    * Pop-up windows at bottom of view
    * Render YourView
    * Edit MyView
    * Render MyView

* Students
    * Register new student
    * Start Workshop
    * Join Workshop
    * End Workshop

* Review
    * Request review
    * Scorecard
    * Feedback
    * Evaluation


