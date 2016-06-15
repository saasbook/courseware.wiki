# The Game Plan

[First, we set up Cloud9 account and integrate with Github.](#step-1-30-mins)

0. set up a [GitHub](https://github.com/) account
0. set up a [Cloud9](https://c9.io/) account
0. [fork](https://help.github.com/articles/fork-a-repo/) a repository on GitHub
0. [clone](https://help.github.com/articles/cloning-a-repository/) your GitHub repository to your Cloud9 workspace
0. make changes, commit those changes, and push those changes to your GitHub repository

[Next, we set up the environment for the Ruby on Rails assignment for the class.](#step-2-30-mins)

0. set up [rails](https://rubyonrails.org/) on Cloud9 (this is done only once)
0. fork a repository on GitHub
0. clone your GitHub repository to your Cloud9 workspace
0. check if your Rails application works
0. make some changes and test if your Rails application is working as intended
0. when you're satisfied, commit those changes and push those changes to your GitHub repository

[Finally, we deploy our Rails app to Heroku.](#step-3-30-mins)

0. set up a [Heroku](https://www.heroku.com/) account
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

# Step 1 (~30 mins)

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

0. Fork the [tongkiat/hello-git](https://github.com/tongkiat/hello-git) repository.
    * Navigate to the [tongkiat/hello-git](https://github.com/tongkiat/hello-git) repository.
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

# Step 2 (~30 mins)

## Cloud9 + Ruby on Rails

0. Install the `rails` gem

    ```
    $ gem install rails
    ```

## Test Cloud9 + Ruby on Rails

0. Fork the [tongkiat/hello-rails](https://github.com/tongkiat/hello-rails) repository.
   * Navigate to the [tongkiat/hello-rails](https://github.com/tongkiat/hello-rails) repository.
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
Please note that you need to listen to `0.0.0.0 ($IP)` and `8080 ($PORT)`. Listening to this port will enable your app to be viewable at `http://<workspacename>-<username>.c9users.io`. 8080, 8081, and 8082 are the only available ports on a hosted Cloud9 workspace. Check [here](https://docs.c9.io/docs/run-an-application) for details.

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

# Step 3 (~30 mins)

## Heroku

0. [Create](https://signup.heroku.com/) your [Heroku](https://www.heroku.com/) account if you don't already have one.

0. Install the `heroku cli` in your Cloud9 workspace.

    ```
    $ wget -O- https://toolbelt.heroku.com/install-ubuntu.sh | sh
    $ heroku
    ```

## Test Cloud9 + Heroku

0. Create your Heroku app in your `hello-rails` app's root directory (`~/workspace/hello-rails`).

    ```
    $ cd ~/workspace/hello-rails
    $ heroku apps:create       # or simply, heroku create
    ```

0. Once it's created, you can navigate to your Heroku app site (e.g., `https://floating-dragon-42.herokuapp.com/`).  You should see the default `Heroku | Welcome to your new app!` page as you have not pushed your app to Heroku yet.

0. Push your hello-rails app to Heroku

    ```
    $ git push heroku master
    ```

0. Navigate to the same Heroku app site (e.g., `https://floating-dragon-42.herokuapp.com/`).  You should see your familiar `Hello, Rails!` welcome page.

### Make a Change, Then Deploy

0. Let's make one small change to your welcome page (i.e., `app/views/welcome/index.html.erb`) so that now it is as follows

    ```
    <h1>Hello, Rails!<h1>

    <p>It's now <%= Time.now %></p>
    ```

0. You can check the change by, once again, firing up your rails server in your Cloud9 workspace.

    ```
    $ rails server -b $IP -p $PORT
    ```
    and visiting `https://<workspacename>-<username>.c9users.io/`.  You should now see the current time.

0. If you're satisfied with your change and want to deploy your `hello-rails` app to Heroku, first commit all the changes you've made

    ```
    $ git add app/views/welcome/index.html.erb
    $ git commit -m 'Display time on welcome page'
    ```
    then push your changes to Heroku

    ```
    $ git push heroku master
    ```
    Visit your heroku app site (e.g., `https://floating-dragon-42.herokuapp.com/`) to see the new welcome page.

0. You may also wish to push those changes to your GitHub repository.

    ```
    $ git push
    ```

0. By the time you reach this step, you're all set.  :-)

# What's Next?

0. We've glossed over a lot of details here.  We hope that as you work through the course, some of the steps will gradually make more sense to you.

0. Is this the **only** way?  No, no, no.  There are many other ways, each with its own idiosyncrasies and pitfalls.  It's hard for us to support and troubleshoot all possibilities.  This guide is meant to help get your system up and running so that you can focus on the main learning tasks in the course.

0. So, what are you waiting for?  Let's get cracking!