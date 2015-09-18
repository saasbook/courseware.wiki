# Looking for instructions on setting up the course environment?

Our **recommended setup** is to [use Cloud9](/saasbook/courseware/wiki/Setting-up-Cloud9), or if that's not practical, to start from a clean Ubuntu image such as you might get from Amazon EC2.  **Cloud9 and "clean Ubuntu" setups have been field-tested with these materials.** The other setup approaches contributed by other users may or may not work for you.  Each setup approach has its own wiki page with instructions.

# Looking for information on the homeworks?

We have a set of homework assignments that use our [cloud-based autograder](/saasbook/rag).  If you are using a [SPOC](http://www.saasbook.info/spoc), these are the assignments already included in your SPOC and to which the autograders are connected.

As of August 2015, these have been updated to work with Ruby ~>2.2, Rails ~>4.2, and RSpec ~>3.3.

Each homework has its own Wiki page with more detailed instructions and tips from other instructors.  Here's a quick summary of the assignments, presented in the order in which we usually use them at Berkeley:

0. [Ruby Intro](/saasbook/hw-ruby-intro): gentle intro to Ruby idioms, including running instructor-provided unit tests to check your answers. [More](/saasbook/courseware/wiki/HW:-Ruby-Intro)
0. [Oracle of Bacon](/saasbook/hw-oracle-of-bacon): students build a simple command-line app that uses external services in a SOA, including parsing XML responses.  In this case the external service is the Oracle of Bacon, which computes the number of degrees of separation between actor Kevin Bacon and virtually any other actor.  Also provides more practice with RSpec. [More](/saasbook/courseware/wiki/HW:-Oracle-of-Bacon)
0. [Sinatra Hangperson](/saasbook/hw-sinatra-saas-hangperson): de-mystifies the creation of a SaaS app, how SaaS components map onto pieces of code, how to make use of external services in a service-oriented architecture (in this case, we use an external service that chooses a random word to start the game), and most importantly, how to think about "wrapping" an existing application in a SaaS framework using RESTful (Representational State Transfer) design. [More](/saasbook/courseware/wiki/HW:-Sinatra-SaaS:-Hangperson)
0. [Rails Intro](/saasbook/hw-rails-intro): add a feature to the [RottenPotatoes teaching app](/saasbook/rottenpotatoes-rails-intro) to filter lists of movies by rating, sort by date, etc.  The amount of functionality to add is not large, but it requires students to grapple with the more complex Rails framework and understand how the moving parts go together. [More](/saasbook/courseware/wiki/HW:-Rails-Intro)
0. [BDD with Cucumber](/saasbook/hw-bdd-cucumber): students write features to test happy and sad paths of an existing app, as a way to start thinking about how to write Cucumber scenarios. The autograder inserts various bugs into a reference app to check the students' scenarios. [More](/saasbook/courseware/wiki/HW:-BDD-with-Cucumber)
0. [BDD/TDD Cycle](/saasbook/hw-bdd-tdd-cycle): a complete pass through the BDD and TDD cycle of specifying a feature in terms of stories and then using TDD with RSpec to drive the development and deployment of the feature. [More](/saasbook/courseware/wiki/HW:-BDD-TDD-Cycle)
0. [Legacy Code](/saasbook/hw-legacy-code): students enhance a 30,000 line Rails legacy app (the blog engine Typo) with a new feature.  This assignment probably most resembles what most students will be asked to do on their first industry software engineering job. [More](/saasbook/courseware/wiki/HW:-Legacy-Code)
0. [SaaS Performance](/saasbook/hw-performance): improve the performance of RottenPotatoes by adding caching and database indices. [More](/saasbook/courseware/wiki/HW:-SaaS-Performance)