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

0. Fork the [saasbook/hello-git](https://github.com/saasbook/hello-git) repository.
    * Navigate to the [saasbook/hello-git](https://github.com/saasbook/hello-git) repository.
    * At the top right corner, click **Fork**.

0. When that is done, clone **your** copy of the repo from the Cloud9 command line.  In your workspace
    ```
    $ git clone git@github.com:yourusername/hello-git.git
    ```
    You'll find the files in the directory `hello-git`.

0. Edit the `hello-git/README.md` so that instead of `Hello, World!`, it now reads `Hello, Git!`

0. Once you're satisfied with the change,
    ```
    $ cd hello-git
    $ git add README.md
    $ git commit -m 'Update REAME.md'
    $ git push
    ```

0. Now, you should see your changes at `https://github.com/yourusername/hello-git`.

0. There are a lot more things you can do using [git](https://git-scm.com/).  If you're not already a git ninja, and would like to become one, you can try some of the following guides

    * [Try Git: Git Tutorial](https://try.github.io/)
    * [Learn Git](https://www.codecademy.com/learn/learn-git)
    * [Learn Version Control with Git for Free](https://www.git-tower.com/learn/)
    * [Getting Git Right](https://www.atlassian.com/git/)
    * [How to Use Version Control in Git & GitHub](https://www.udacity.com/course/how-to-use-git-and-github--ud775)
    * [Git Basics](https://git-scm.com/book/en/v2/Getting-Started-Git-Basics)
    * [Git Immersion](http://gitimmersion.com/)
    * [Good Resources for Learning Git and GitHub](https://help.github.com/articles/good-resources-for-learning-git-and-github/)

# Step 2

## Cloud9 + Ruby on Rails

0. Install the `rails` gem

    ```
    $ gem install rails
    ```

## Test Cloud9 + Ruby on Rails

0. Fork the [saasbook/hello-rails](https://github.com/saasbook/hello-rails) repository.
   * Navigate to the [saasbook/hello-rails](https://github.com/saasbook/hello-rails) repository.
   * At the top right corner, click **Fork**.

0. Once forked, clone **your** copy of the repo from the Cloud9 command line, in your workspace:

    ```
    $ git clone git@github.com:yourusername/hello-rails.git
    ```

    You'll then find the files in the directory `hello-rails`.

0. To run the `hello-rails` app

    ```
    $ cd hello-rails
    $ bundle install
    $ rails server -b $IP -p $PORT
    ```

0. Navigate to `https://<workspacename>-<username>.c9users.io/` to check if it works.

0. To shutdown the rails server, press Ctrl-C at the Cloud9 terminal.

0. Next change the `app/views/welcome/index.html.erb` so that it now reads `Hello, Rails!` instead of `It works!`.

0. Check if the change is made correctly on your local Cloud9 workspace by firing up the rails server

    ```
    $ rails server -b $IP -p $PORT
    ```
    and then visiting the page `https://<workspacename>-<username>.c9users.io/`.

0. If everything works, commit your changes locally.

    ```
    $ git add app/views/welcome/index.html.erb
    $ git commit -m 'Update welcome message'
    ```

0. If you wish to push your changes to your GitHub repository,

    ```
    $ git push
    ```

0. To learn more about Rails
    * [Learn Ruby on Rails](https://www.codecademy.com/learn/learn-rails)
    * [Rails for Zombies](http://railsforzombies.org/)
    * [Getting Started with Rails](http://guides.rubyonrails.org/getting_started.html)
    * [Ruby on Rails Tutorial](https://www.railstutorial.org/book)
