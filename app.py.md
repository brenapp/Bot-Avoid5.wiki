This script is imported by:
* [`submissions.py`](https://github.com/MayorMonty/Bot-Avoid5/wiki/submissions.py)
* [`comments.py`](https://github.com/MayorMonty/Bot-Avoid5/wiki/comments.py)


```python
"""
app.py - Provide the framework to build python apps
"""
# Python 3 print function
from __future__ import print_function
# Reddit API Wrapper
import praw
# Check for file existence
import os
# Loading the saved access information
import pickle
# So I can exit
import sys
# Helpers
import helpers



# LOAD pickles/access.p
print("0. Loading app information...", end="")
access_information = helpers.load("../pickles/access.p")
app = helpers.load("../pickles/app.p")
```
In this project, I store all data (except for marked posts and comments) in a folder called `pickles`, here I'm retriving information about the Reddit APP ID (from `app.p`), and Refresh Token (from `access.p`), using a custom pickle loading function called [`load`](https://github.com/MayorMonty/Bot-Avoid5/blob/master/act/helpers.py#L46)
```python
print(helpers.color("Done", helpers.colors.OKGREEN))
```
I have a coloring system in helpers, a function called [`color`](https://github.com/MayorMonty/Bot-Avoid5/blob/master/act/helpers.py#L46) which applies standard ASCII color codes from a class called [`colors`](https://github.com/MayorMonty/Bot-Avoid5/blob/master/act/helpers.py#L12)

```python
# Initalize PRAW
print("1. Initalizing PRAW...", end="")
reddit = praw.Reddit('Avoid5/v1.0 (made by /u/MayorMonty)')
```
That string is the User Agent, which follows Reddit's API Guidelines

```python
reddit.set_oauth_app_info(app["CLIENT_ID"], app["CLIENT_SECRET"], app["REDIRECT_URI"])
```
Set the oauth information stored in `app.p`
```python
reddit.set_access_credentials(**access_information)
```
Set the access credentials, usually gleaned from the authorization request, stored in `access.p`

```python
print(helpers.color("Done", helpers.colors.OKGREEN))

print("Acting as %s..." % helpers.color(reddit.get_me(), helpers.colors.HEADER))
```
Print a simple debug message, in order to verify that you hae authenticated the right account
