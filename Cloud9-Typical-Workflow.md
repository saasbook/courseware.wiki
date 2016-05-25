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