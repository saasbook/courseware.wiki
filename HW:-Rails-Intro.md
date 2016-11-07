Goal: Introduce students to using the Ruby on Rails framework and with Heroku deployment.

* [Student-facing repo](https://github.com/saasbook/hw-rails-intro)
* [CI and solutions repo](https://github.com/saasbook/hw-rails-intro-ci)

## Description

This homework consists of 3 parts to familiarize students with Ruby on Rails, RottenPotatoes, and deploying applications to the Heroku platform.
1. Deploy RottenPotatoes to Heroku.
  * Clone the RottenPotatoes Github repository, set up RottenPotatoes, deploy to Heroku, and migrate the database data on Heroku to populate RottenPotatoes.
  *Add functionality to RottenPotatoes to sort the displayed list of movies.
1. Add functionality to RottenPotatoes to filter the list of movies by rating.
1. Add functionality to RottenPotatoes to remember the movies filter and sort when the user returns from viewing the details of a movie.

## Submission process and autograder

Students should deploy their completed RottenPotatoes application (on Heroku or elsewhere) and submit the URL to it.

*TBD the following info is probably obsolete and should reflect how the current hw-rails-intro-ci repo actually works*

How to grade: The autograder assume that the students have deployed their app and have a valid URL to it. You will use `./grade_heroku` which differs from `./grade` in that the first argument is a URL to the student's deployed app. The second argument should still point to `cs169-s12-hw-solutions/hw2/spec/*`, which runs Mechanize-based tests for grading. Note that Heroku apps deployed with a free account usually take 10-30 seconds to warm up, so it may take a while before you get a result.

How the autograder works: Rspec using Mechanize to run tests against the students’ live Heroku apps.

Solution location: `https://github.com/saasbook/rottenpotatoes/tree/hw2_solution`  


Outstanding bugs/fixes in HW2: 

* Remind people not to use Javascript because Mechanize won’t work
* Decide what should happen if no checkboxes are selected, and how the app should be able to differentiate submitting no checkboxes being selected vs. visiting the page with no parameters set. In addition, what should the default behavior of the app be the first time you visit? It’s not very logical to display nothing because by default nothing is selected, which is the current behavior.  Idea: change sense of test so that a checkbox means "DON'T show this category"?
* Clean up Mechanize-based RSpec tests, resolve issues due to later parts changing page structure/behavior of earlier parts
