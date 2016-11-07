# Intro to BDD & Cucumber

Goal: Introduce students to using Cucumber for BDD.

Student-facing instructions are in [this repo.](https://github.com/saasbook/hw-bdd-cucumber)

## Description

In this 3-part assignment, students write Cucumber scenarios to test the features that they implemented in the Intro Rails homework.

* Implement the Cucumber background step to insert test movies into the database.
* Implement the Cucumber scenario that tests the movie filtering feature.
* Implement the Cucumber scenario that tests the movie sorting feature.

## Submission process and how the autograder works

Students should execute `tar -czf features.tar.gz features/` from their RottenPotatoes directory and submit `features.tar.gz`.

The autograder is based on the idea of mutation testing, in which inserting bugs into the app under test should cause some tests to fail.  The hw3_solution branch of the rottenpotatoes repository contains bugs that are controlled using environment variables which the autograder will automatically set and unset. The autograder runs cucumber with the students’ feature files and checks whether or not the students’ tests correctly pass and fail on various alterations to RottenPotatoes.
Solution location: `https://github.com/saasbook/rottenpotatoes/tree/hw3_solution`

We test the student's Cucumber features by running them against versions of the Rottenpotatoes app with errors inserted (a form
of simplified mutation testing).

The mechanics of the autograder (or if you want to grade manually):

1. Clone this repository and check out the `hw3_solution` branch. 
1. In the branch,  run `bundle install` and `rake db:setup`, and `rake db:test:prepare`. 
1. There is a single grading script in the rag repository: ./grade3. The arguments are the following:
`./grade3 -a ../hw3_solution ../features.tar.gz hw3.yml`
where `-a` gives the path to the Rottenpotatoes app with the errors in them, the tarfile is the student submission, and `hw3.yml` is the 
grading strategy file, which you'll find in the root directory of the `saasbook/rag` repository.


# Outstanding bugs/fixes to apply to HW3:

* make explcit that 'rake cucumber' must succeed before they submit assignment
* add pointers to more info on how Capybara finds elements (to make it easier to identify elements in step defs)


## Special instructions for running the grader for this homework:

This homework first runs `spork` to enable the cucumber tests to run much more quickly. 

```
rvm 1.9.3@rag3 # (Switch to the version of ruby and the gemset needed for this grader to work)
screen -S rag # (Starts a screen session and names it “rag”, the “-S rag” is not required, but will make it more obvious when reattaching to the process.
cd rottenpotatoes; bundle exec spork cucumber  # (move to the directory containing the modified version of rottenpotatoes, and run spork. If you see a warning about not having bootstrapped the database, follow the onscreen directions for doing so, then rerun this command)
C-a c  (creates a new window and switches to it)
# change directory to the rag directory

To sanity check:  `./run_local_autograder ../rottenpotatoes/sol.tar.gz hw3.yml HW3Grader`

If the above step works, you should see results in less than a minute.

To launch the autograder communicating to edX: 
`while true; do ./run_edx_client.rb live; done`