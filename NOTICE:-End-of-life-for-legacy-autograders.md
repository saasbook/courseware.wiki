On January 1, 2020, we plan to end-of-life the legacy ESaaS autograders (i.e. those based on [rag](https://github.com/saasbook/rag)).  (You can read the rationale below.)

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

1. We will **turn off** (undeploy) the legacy autograders currently running on Azure, so any edX-based SPOCs will no longer be able to autograde. 
2. We will snapshot the current master branch of the `-ci` repos into a `legacy` branch to preserve the legacy autograder files in case anyone wants to run those autograders themselves on Azure or AWS (sorry, but we cannot provide technical support for that--it's one of the main reasons we are moving to Gradescope).
3. We will switch the master branches of all the `-ci` repos to contain the Gradescope-compatible autograder files (we're developing that stuff on branches now).

The other elements of edX-based SPOCs will still be accessible.  We are retooling the edX materials to use Gradescope, and working on revamping all course materials to coincide with the 2nd Edition of the book coming in 2020, but in the meantime, if you really just want the autograding, the easiest thing to do is sign up with Gradescope and use our Gradescope-ready repos.

# Rationale

Since 2012, with the help of Sam Joseph and AgileVentures, we developed and deployed our own autograders and linked them to the edX course.  The autograders were a one-off design, as was the sometimes janky API used to communicate between them and edX.  Quite a bit of maintenance has gone into them, as well as human support time to keep them running, reboot them when needed, run interference with edX when the problem was on their side, etc. etc.  All of this was paid for out of my (Armando Fox's) research funds to the tune of several thousand dollars a year.  Neither that expenditure nor the management of the distributed human effort are sustainable anymore, and now that Gradescope solves this problem more cleanly and reliably (in addition to many other benefits, which is why UC Berkeley has a site license with them), the only rational thing for us to do is migrate to that infrastructure.  We wish we could continue to offer autograding free of charge for everyone, but we can't do so anymore.  That said, their generous 2-semesters-free offer, and their (IMO very reasonable) pricing of $3 per student per course for unlimited use, should not be too high an obstacle for most instructors.




