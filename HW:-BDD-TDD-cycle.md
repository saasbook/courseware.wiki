Goal: Introduce students code coverage and Rspec to teach TDD.

* [Student-facing materials](https://github.com/saasbook/bdd-tdd-cycle)
* [CI and solutions](https://github.com/saasbook/bdd-tdd-cycle-ci)

*NOTE:* The above repo link names should be changed to `hw-bdd-tdd-cycle(-ci)` to match current naming conventions.

## Description

In this homework, students learn about code coverage and use BDD and TDD to add a “find movies with same director” feature to Rotten Potatoes. This consists of a few parts:
0. Write a migration to add the `director` field to the `movies` table.
0. Make the supplied Cucumber scenarios pass, writing RSpec tests along the way.
0. Make sure that the RottenPotatoes models and controllers have 90% or greater code coverage.

## Submission process

Students submit a `tar.gz` file containing all of the folders in their app, created by running `tar -czf rottenpotatoes.tar.gz *` from within their app directory.

How to grade: The grading strategy is all stored in the [rag repository](https://github.com/saasbook/rag), so all you need to do is run `./grade4` with the student's submission and `hw4.yml` as the arguments, e.g. `./grade4 <student-submission> hw4.yml`

How the autograder works: Ensures that student specs/scenarios pass, checks `simplecov` coverage for models and controllers > 0.90, and runs reference Cucumber scenarios against student code to ensure correctness.
