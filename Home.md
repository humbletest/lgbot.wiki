# Introduction

Lichess GUI bot is an application that can power a lichess bot as a web server. This means that you can configure the bot using a browser and the bot can print its output to a browser.

For creating a lichess bot account, see:

https://lichess.org/api#operation/botAccountUpgrade

It also contains the cbuild utility for building variant books using the lichess online game database.

The application is opitimized to run on the Heroku cloud.

# Prerequisites

## Heroku account

https://www.heroku.com/

## Heroku CLI

https://devcenter.heroku.com/articles/heroku-cli

## Miniconda

https://conda.io/miniconda.html

## Firebase ( recommended )

https://firebase.google.com/

# Installation

## Cloning the project

Install Heroku CLI and Miniconda. Open the Miniconda console and type:

`git clone https://github.com/humbletest/lgbot`

Cd into the newly created folder containing the bot code:

`cd lgbot`

Now create the master branch and switch to it:

`git checkout -b master`

Always work on the master branch from now on.

Switch to master branch:

`git checkout master`

Check whether you are on master branch:

`git branch`

## Creating virtual env

To create a virtual env, first install pipenv:

`pip install pipenv`

Determine the absolute path of the python executable in your Miniconda installation, then create a virtual env for this project:

`pipenv --python /absolute/path/to/Miniconda/python-executable`

On Windows this may look like this ( note the quotation marks for path containing space ):

`pipenv --python "C:\Users\Joe Doe\Miniconda\python.exe"`

## Install project dependencies

To install project dependencies from `Pipfile.lock`, type:

`pipenv install`

## Create Heroku app

Log in to your Heroku account:

`heroku login`

Note that on Windows it may be necessary to first open a Git Bash console ( that comes with Heroku CLI ), and then open a cmd window from Git Bash by typing:

`start cmd`

In the latter case, cd this cmd window to the project folder and continue operations in this window. However no matter what window you use for Heroku and git commands, **always use the Miniconda console for `pipenv` commands** !

Create a Heroku application. The example uses `myherokubot` for the application name, but you have to choose a unique name that is actually free on Heroku:

`heroku create myherokubot`

Upgrade the stack ( necessary for default Stockfish Linux executable ):

`heroku stack:set heroku-18 -a myherokubot`

To modify the code to point to your app, type:

`pipenv run python doctor.py myherokubot`

## Installing Firebase

A Firebase account is not strictly necessary to run the bot. However in this case it will work from locally stored config and you have to push config changes to Heroku to be permanent ( otherwise they will be lost when the app is rebooted ).

Create a Firebase account and create a project for your bot storage. Under the "Realtime database" tab create a realtime database. Under the "Storage" tab, create a storage bucket. Accept defaults and ignore warnings. On your project overview page, open the "Add Firebase to your web app" link. A Javascript code snippet will be shown with your credentials. Convert this to a valid `json` blob. If the credentials are:

```
<script src="https://www.gstatic.com/firebasejs/5.2.0/firebase.js"></script>
<script>
  // Initialize Firebase
  var config = {
    apiKey: "...",
    authDomain: "...",
    databaseURL: "...",
    projectId: "...",
    storageBucket: "...",
    messagingSenderId: "..."
  };
  firebase.initializeApp(config);
</script>
```

then the `json` blob should look like:

```
{
    "apiKey": "...",
    "authDomain": "...",
    "databaseURL": "...",
    "projectId": "...",
    "storageBucket": "...",
    "messagingSenderId": "...",
    "serviceAccount": "firebase/fbsacckey.json"
}
```

Note that we added a line that will point to your service account key ( `"serviceAccount": "firebase/fbsacckey.json"` ).

Save the above blob in the `firebase` folder as `fbcreds.json`. The `firebase` folder is already created when you clone the repository and originally only contains `fbtest.py` ( when all your credentials are in place, you can use `pipenv run python firebase/fbtest.py` to test whether your credentials are correct ).

Create a service account on Firebase, download its key and save it in the `firebase` folder as `fbsacckey.json`.

To initialize your Firebase db, connect to the internet, and type:

`pipenv run python setremote.py myherokubotconfig`

Note that we concatenated "config" to "myherokubot".

## Fix app.js

Save this file as `static/js/app.js`:

https://pastebin.com/raw/P74AtjQV

Meh. This is ugly, I know.

## Push to Heroku

To push your project to Heroku, type:

```
git add .
git commit -m "My install commit"
git push heroku master
```

## Open app

When your app has been built, you can open it by typing:

`heroku open`

## Configure app

Edit your configuration in the `Config` tab. Change the profile name and api token to those of your valid lichess bot account. **Don't forget to set multipv, move selection strategy and other options as well !** After editing the config, press the `Serialize` button to store it ( locally and if Firebase is installed, in the cloud ).

To allow bot startup on server startup, change Config / global / autostartbot to an integer > 0 ( the bot startup will be delayed that many seconds after server startup ). To manually stop the bot, use the Bot console's "S" (stop) button. To manually start the bot, use the Bot console's "R" (run) button ( autostartbot config variable has to be > 0 for this to work as well ).

If you want to analyze your own games, set Config / global / username to your lichess username, then go to Board / Games and click on the id of the game you want to analyze. Note that there is only one engine instance, so during analysis the bot must be stopped.