On January 1, 2020, we plan to end-of-life the legacy ESaaS autograders.  (You can read the rationale below.)

We will continue to use the assignments and they will still be autograded, but we are moving all of our autograding to [Gradescope](https://gradescope.com).

For those of you who have been using edX-based SPOCs, read on for suggestions on migrating, and for those of you who have **not** been using edX-based SPOCs, it will now be **much easier** for you to adopt ESaaS's autograded assignments should you choose to do so.

# Gradescope

Gradescope provides both support for manual grading and a simple Docker-based scheme for creating custom autograders.  UC Berkeley has a enterprise site license with Gradescope, and edX is working on an arrangement that will allow Gradescope to be integrated with edX MOOCs.

Individual instructors can use Gradescope in their courses without an institutional license: The first 5 instructors at each institution get free access to Gradescope Basic for Teams forever, and all others get their first two terms free, as described on their [pricing page](https://www.gradescope.com/pricing).  (Disclosure: Gradescope is a spinoff of technology developed by graduate students in UC Berkeley Computer Science.  I was an early supporter of the company and made a small investment in it.  I no longer have any financial connection to them, however.)

# How we are migrating

To setup Gradescope autograding for a programming assignment, an instructor must create an assignment within their Gradescope account, and upload a zipfile containing the files necessary for autograding that assignment.  We are in the process of doing two things to move all of the ESaaS assignments to Gradescope:

1. For each autogradable assignment, we are modifying the corresponding GitHub `-ci` repo (i.e. `hw-sinatra-saas-hangperson-ci` for the `hw-sinatra-saas-hangperson` assignment) to contain a reference solution and a Gradescope-compatible zipfile that instructors can use for autograding.  Instructors can even clone the `-ci` repos and change point values for different questions, etc.

2. We are creating a [template repo](https://github.com/saasbook/gradescope_rspec_assignment) that instructors can clone to create their own assignments, provide their own RSpec and/or Cucumber tests for grading that assignment, and automatically create the necessary zipfiles for Gradescope to grade the assignment.

# Timeline

By January 1, 2020, the following will happen:

1. We will **turn off** (undeploy) the legacy autograders currently running on Azure, so any edX-based SPOCs will no longer be able to autograde
2. We will switch the master branches of all the `-ci` repos of autogradable homeworks to contain the Gradescope-compatible autograder files (we're developing that stuff on branches)
3. We will create a frozen branch of the `-ci` repos to preserve the legacy autograder files in case anyone wants to run those autograders themselves on Azure or AWS (and sorry, but we cannot provide technical support for that--it's one of the main reasons we are moving to Gradescope).

The other elements of edX-based SPOCs will still be accessible.  We are retooling the edX materials to use Gradescope, and working on revamping all course materials to coincide with the 2nd Edition of the book coming in 2020, but in the meantime, if you really just want the autograding, the easiest thing to do is sign up with Gradescope and use our Gradescope-ready repos.




