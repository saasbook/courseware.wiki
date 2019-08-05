# Looking for instructions on setting up the course environment?

Our **recommended setup** is to [use Cloud9](/saasbook/courseware/wiki/Setting-up-Cloud9), or if that's not practical, to start from a clean Ubuntu image such as you might get from Amazon EC2.  **Cloud9 and "clean Ubuntu" setups have been field-tested with these materials.** The other setup approaches contributed by other users may or may not work for you.  Each setup approach has its own wiki page with instructions.

# Looking for information on the homeworks?

We have a set of homework assignments that use our [cloud-based autograder](/saasbook/rag).  If you are using a [SPOC](http://www.saasbook.info/spoc), these are the assignments already included in your SPOC and to which the autograders are connected.

As of August 2015, these have been updated to work with Ruby ~>2.2, Rails ~>4.2, and RSpec ~>3.3.

Here's a quick summary of the assignments, presented in the order in which we usually use them at Berkeley and with the corresponding chapters of the [ESaaS textbook](http://www.saasbook.info).

Note that each homework has *two* associated repos.  Repo `hw-`_foo_ is public, and contains student-facing materials such as instructions, scaffolding, and starter code. Repo `hw-`_foo_`-ci` is private to instructors, and contains the reference solution and other instructor materials.  The `-ci` repo is also used with Travis CI to ensure that whenever changes are made to the homework or reference solution, it still passes the autograder correctly. (Not all of the homeworks are autograded; some must be manually graded, either by the instructor or by the students using peer- or self-assessment. In those cases, the `-ci` repo contains reference solutions with explanations, answers to the questions in the homework, etc.)

1. [HTTP Intro](/saasbook/hw-http-intro): introduction to HTTP requests, URIs, and cookies, using `curl` and `netcat` to see raw data.
0. [Ruby Intro](/saasbook/hw-ruby-intro): gentle intro to Ruby idioms, including running instructor-provided unit tests to check your answers.
0. [Oracle of Bacon](/saasbook/hw-oracle-of-bacon): students build a simple command-line app that uses external services in a SOA, including parsing XML responses.  In this case the external service is the Oracle of Bacon, which computes the number of degrees of separation between actor Kevin Bacon and virtually any other actor.  Also provides more practice with RSpec.
0. [Sinatra Hangperson](/saasbook/hw-sinatra-saas-hangperson): de-mystifies the creation of a SaaS app, how SaaS components map onto pieces of code, how to make use of external services in a service-oriented architecture (in this case, we use an external service that chooses a random word to start the game), and most importantly, how to think about "wrapping" an existing application in a SaaS framework using RESTful (Representational State Transfer) design.
0. [ActiveRecord practice](/saasbook/hw-activerecord-practice): learn ActiveRecord by writing various queries against a provided seeded database.
0. [Rails Routing Practice](https://rails-routing-practice.herokuapp.com) - not actually a homework assignment, but a simple app that lets students enter syntactically valid Rails routes and understand the RESTful routes that Rails would generate for them.
0. [Rails Hangperson](/saasbook/hangperson-rails): Uses the exact same game logic and Cucumber scenarios as Sinatra Hangperson, but scaffolds a walkthrough of how to deploy the app with Rails instead of Sinatra.  This lets students gently migrate their SaaS and Sinatra knowledge to the much more complex Rails framework. 
0. [Hello Rails](/saasbook/hw-hello-rails): create a brand-new Rails app from scratch, including setting up routes, provisioning the databases, using the debugger to single-step the app in development, and deploying to the cloud.
0. [Rails Intro](/saasbook/hw-rails-intro): add a feature to the [RottenPotatoes teaching app](/saasbook/rottenpotatoes-rails-intro) to filter lists of movies by rating, sort by date, etc.  The amount of functionality to add is not large, but it requires students to grapple with the more complex Rails framework and understand how the moving parts go together.
0. [BDD with Cucumber](/saasbook/hw-bdd-cucumber): students write features to test happy and sad paths of an existing app, as a way to start thinking about how to write Cucumber scenarios. The autograder inserts various bugs into a reference app to check the students' scenarios. 
0. [TDD with RSpec](/saasbook/hw-tdd-rspec): Given a Cucumber scenario for a not-yet-implemented feature, students use TDD and RSpec to write tests that drive the creation of the code to make the scenario pass.  Students also learn to use Travis CI to automate testing workflow.
0. [BDD/TDD Cycle](/saasbook/hw-acceptance-unit-test-cycle): a complete pass through the BDD and TDD cycle of specifying a feature in terms of stories and then using TDD with RSpec to drive the development and deployment of the feature.  **NOTE:** There is a more recent ["lite" version of this HW](/saasbook/hw-acceptance-unit-test-cycle-lite) that includes more scaffolding.
0. [Legacy Code - fix bug](/saasbook/hw-refactoring-legacy-code-bug-fix): students fix a bug in a 30,000 line Rails legacy app (the blog engine Typo).  
0. [Legacy Code - new feature](/saasbook/hw-refactoring-legacy-code-new-feature): students enhance a 30,000 line Rails legacy app (the blog engine Typo) with a new feature.  This assignment probably most resembles what most students will be asked to do on their first industry software engineering job. 
0. [Design Review](/saasbook/hw-design-review): This is not a programming assignment but rather a 3-part scaffolded process for doing design reviews and technical presentations.  (Each part can be used more or less independently.)  It is intended to be used in conjunction with student teams doing their own open-ended projects, so no code is provided.  In part 1 (Design Review), teams are paired up and each team evaluates the other's design and gives feedback on possible improvements.  In part 2 (Presentation), teams give technical presentations about the design review; these are peer-evaluated (or instructor-evaluated) according to a provided rubric.  In part 3 (Handoff), teams modify their repos as needed to ensure the project is easy for another team to pick up and continue working on.
0. [SaaS Performance](/saasbook/hw-indices-performance): improve the performance of RottenPotatoes by adding database indices to speed up key queries. 

# Work in progress - Help Wanted

We are in the process of developing the following additional assignments but need help with them:

1. [Responsive HTML front end](/saasbook/hw-responsive-html-frontend): Use Bootstrap to create a simple site that behaves sensibly on large, medium, and mobile-size screens, exercising basic HTML elements such as headers, forms, navigation controls, etc.
0. [RottenPotatoes on React](/saasbook/hw-rottenpotatoes-react): illustrating basic use of React and its integration with Rails by rewriting the RottenPotatoes app (as used in, e.g., the [Rails Intro assignment](/saasbook/hw-rails-intro)) as a React front-end app
0. We'd like to create a better RSpec TDD homework, possibly using something like Parsons problems to scaffold the learning of important TDD concepts (example groups, doubles, test setup and teardown, etc).
