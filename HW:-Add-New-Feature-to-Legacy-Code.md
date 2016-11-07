Goal: Introduce students to making changes to legacy code.

* [Student-facing repo](https://github.com/saasbook/hw-refactoring-legacy-code-new-feature)
* [CI and solutions](https:////github.com/saasbook/hw-refactoring-legacy-code-new-feature-ci)

## Description

Students will enhance the Typo blogging system, which is a popular Ruby on Rails blogging platform. Typo contains a non-trivial amount of code and will teach students to learn to work on large code bases that they did not write.  

The new feature allows merging of articles by different authors, which requires changing models, controllers, and views.

0. Deploy Typo to Heroku.
0. Use BDD & TDD to develop the new feature functionality.

## Submission process and autograder

Students should deploy the completed application to Heroku and provide the URL to it as well as the Typo administrator’s username and password.

How to grade: The main script is `./grade5`, located at the root of the [rag repository](https://github.com/saasbook/rag). It has four arguments: the url to a student's deployment, the Typo administrator username, the Typo administrator password, and the path to the grading strategy. 

**The following info may be obsolete:**

Each of the grading strategies is found under `cs169-s12-hw-solutions/hw5/spec/`. The grading command will look like `./grade5 url admin_user admin_password spec_file`

The autograder uses Rspec test cases with Mechanize to exercise the new feature full-stack.
