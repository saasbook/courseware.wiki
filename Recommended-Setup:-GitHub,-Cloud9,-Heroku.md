# The Game Plan

This is roughly how we proceed from here.

0. set up a [GitHub](https://github.com/) account
0. set up a [Cloud9](https://c9.io/) account
0. fork a repository on GitHub
0. clone your GitHub repository to your Cloud9 workspace
0. make changes, commit those changes, and push those changes to your GitHub repository

Next, we set up the environment for the [Ruby on Rails](https://rubyonrails.org/) assignment for the class.

0. set up rails on Cloud9 (this is done only once)
0. fork a repository on GitHub
0. clone your GitHub repository to your Cloud9 workspace
0. check if your Rails application works
0. make some changes and test if your Rails application is working as intended
0. when you're satisfied, commit those changes and push those changes to your GitHub repository

Finally, we deploy our Rails app to [Heroku](https://www.heroku.com/).

0. set up a Heroku account
0. install the Heroku CLI
0. log in to your Heroku account from Cloud9
0. create a Heroku app
0. check that your Heroku app is up and running
0. push your Rails app to Heroku
0. notice that your Rails app is now in the "cloud"
0. make more changes to your code and see if it behaves as it should on Cloud9
0. commit those changes
       * push those changes to your GitHub repository
       * deploy your updated app to Heroku

# Step 1
## GitHub
[Create](https://github.com/join) a [GitHub](https://github.com/) account if you don't already have one.  The free account is sufficient for doing the homework for the class.

## Cloud9

0. [Create](https://c9.io/signup) a [Cloud9](https://c9.io/) account, again, if you don't already have one.

0. [Log in](https://c9.io/login) to your Cloud9 account.

0. Click **Create a new workspace** and use the following options for your new workspace:
    * Workspace name (e.g., `cs169x`) and Description (e.g., `Agile Development Using Ruby on Rails`)
    * Hosted Workspace (not Remote SSH workspace)
    * Private or Public (e.g., Private)
    * Clone from Git or Mercurial: leave blank
    * Choose a template: select Blank Workspace (do not select `Rails` or `Ruby on Rails tutorial` or anything like that)
    * Then click **Create**.

0. From now on, **use this same image for all assignments** (don't create a new workspace per assignment).

0. Next, add your Cloud9 ssh public key to your GitHub account.
    * Copy [your Cloud9 ssh public key](https://c9.io/account/ssh)
    * Go to [your SSH keys settings](https://github.com/settings/keys)
    * Click **New SSH key**
        * Title (e.g., `Cloud9`)
        * Key: (paste your Cloud9 ssh public key here!)
        * Click **Add SSH key**

## Test Cloud9 + GitHub