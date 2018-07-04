# Introduction

Lichess GUI bot is an application that can power a lichess bot as a web server. This means that you can configure the bot using a browser and the bot can print its output to a browser.

For creating a lichess bot account, see:

https://lichess.org/api#operation/botAccountUpgrade

It also contains the cbuild utility for building variant books using the lichess online game database.

The application is opitimized to run on the Heroku cloud.

# Prerequisites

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

## Creating virtual env

To create a virtual env, first install pipenv:

`pip install pipenv`

Determine the absoulte path of the python executable in your Miniconda installation, then create a virtual env for this project:

`pipenv --python /absoulete/path/to/Miniconda/python-executable`

On Windows this may look like this ( note the quotation marks for path containing space ):

`pipenv --python "C:\Users\Joe Doe\Miniconda\python.exe"`

## Install project dependencies

To install project dependencies from `Pipfile.lock`, type:

`pipenv install`
