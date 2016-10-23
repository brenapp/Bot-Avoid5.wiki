There are two subfolders in this repo: [`act/`](https://github.com/MayorMonty/Bot-Avoid5/tree/master/act) and [`config/`](https://github.com/MayorMonty/Bot-Avoid5/tree/master/config), each which contain one of the two main components of this codebase: configuration and actually doing the job (guess which one does which)

In the root of this repo, there is a file called [`config.py`](https://github.com/MayorMonty/Bot-Avoid5/blob/master/config.py) which is the configuration wizard for AvoidBot: all you need to do is run that script and follow its instructions and you should be good to go (there are some additional instructions in the README, however)


Now, in [`act/`](https://github.com/MayorMonty/Bot-Avoid5/tree/master/act) there are 5 files: `app.py`, which has initialization and PRAW object creation stuff, `comments.py`, which is responsible for monitoring the subreddit for new comments and checking them, `submissions.py`, which does the same for submissions, `helpers.py` which contains helper functions, and the (currently) nonfunctional one, `update.py`, which checks the marked comments and posts, and reevaluates them, deleting the posts which no longer should exist.

During program execution, a file named `marked.csv` should be created, which contains all the marked comments and submissions, in the format `<id>,<thing: comment or submission>`. This is a working document, and when posts are deleted, they should be removed from this file


If you want to know more about each file, I go line by line for each one, check the sidebar.