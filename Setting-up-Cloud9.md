[Cloud9](http://c9.io) is the recommended and fastest way to get started: entirely browser-based, so works on any computer, even inexpensive Chromebooks. We have tested this on connections as slow as 256 Kbps (2G cellular data). 

The free account is sufficient for doing course homeworks and developing small projects, but you will still need to deploy to [Heroku](https://www.heroku.com/).

# Cloud9 Initial Setup

0. Create and login to a free account on Cloud9 and select "Create a New Workspace". (Pro tip: if you don't already have a free account on [GitHub](http://github.com), create that first, since you'll need one anyway, and you can then use your existing GitHub account credentials to login to Cloud9.)

0. Click "Create a new workspace" and use the following options for your new workspace:
    * Workspace name and Description - anything you like
    * Hosted Workspace (not Remote SSH workspace)
    * Private or Public: your choice
    * Clone from Git or Mercurial: leave blank
    * Choose a template: select Blank Workspace (do not select "Rails" or "Ruby on Rails tutorial" or anything like that)
    * Then click Create.

0. From now on, **use this same image for all assignments** (don't create a new workspace per assignment). See below for a typical workflow.

0. Finally, [setup a public ssh keypair](https://help.github.com/articles/generating-ssh-keys/) in your Cloud9 instance and add those keys to GitHub.  **Note:** if the "clip" command to copy the SSH key to your clipboard in Step 4 of the GitHub instructions fails for you, then do this:
```
cat ~/.ssh/id_rsa.pub
```
This displays the contents of the file on the terminal.  You can then select and copy the entire content starting from "ssh-rsa" including the key up to "your_email@example.com".

# Typical Workflow

* To start working on an assignment, for example the Ruby Intro assignment, begin by forking the repo on GitHub.  Each assignment's instructions include a link to the repo.  For example, Ruby Intro is `http://github.com/saasbook/hw-ruby-intro`.  The fork will therefore be `http://github.com/`yourusername`/hw-ruby-intro`

* Once forked, clone **your** copy of the repo from the C9 command line, in your home directory:
```
git clone git@github.com:yourusername/hw-ruby-intro.git
```
You'll then find the files in the directory `hw-ruby-intro`.

* To run a Rails app, from within the app's root directory on C9 give this command:
```
rails server -b $IP -p $PORT
```
Please note that you need to listen to `0.0.0.0 ($IP)` and `8080 ($PORT)`. Listening to this port will enable your app to be viewable at `http://<workspacename>-<username>.c9users.io`. 8080, 8081, and 8082 are the only available ports on a hosted Cloud9 workspace. Check [here](https://docs.c9.io/docs/run-an-application) for details.

You can find more detailed documentation about this [here](https://docs.c9.io/v1.0/docs/running-a-rails-app). A small window will pop up indicating "Your code is running at https://appname-yourusername.c9.io". If you point your Web browser at that URL, you can interact with your app.
We encourage students to [use Cloud9 for remote pair programming](http://www.agileventures.org/remote-pair-programming/c9-howto)!