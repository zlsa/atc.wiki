##Foreword
If you've made it to this page, you're probably interested in lending help to our effort to build a realistic, web-based air traffic control simulator that's both *real* enough to (almost) be used for training, yet also a *fun* game for all aviation enthusiasts. Your interest is appreciated, as is your intent to contribute to this noble effort. Welcome aboard!

##How to Contribute
Typically, most of the activity that happens around here is related to improvements to the source code (mostly JavaScript, on a CSS-styled HTML5 webpage). ***But***, if this is not your area of expertise, there are still *plenty* of ways to help out. Generally, you could assist by:
 - Creating Pull Requests for code changes
 - Creating Issues for bugs you've found
 - Creating Issues for improvements you think are important (choose wisely :wink:)
 - Share the game with friends who may contribute
 - *JUST PLAY THE GAME!*

Conveniently for all of us, the latter is just as important as any of the others. :smiley: The more people play, the more we are able to find and fix issues, recognize and eliminate weaknesses, and overall refine the simulator. Whatever you have to offer is greatly appreciated; we are glad to have so many generous contributors.

---

##Set up to make code changes
Depending on your familiarity with GitHub, code, and/or contributing to other GitHub projects, this may all be unnecessary information. There's nothing particularly unusual about this project, it has just proven helpful to have a general contributors guide available so people with aviation experience and/or software expertise can quickly and easily integrate with our workflow. The below are the steps to go from "cold and dark" to "V<sub>2</sub>". (airplane joke)

####1. Download GitHub Desktop
You *are able to make code changes DIRECTLY from the website*, but to be honest, usually this is harder on both the contributor and the reviewer. From the contributor's perspective, it is hard to be able to undo changes if you can't "save your progress" with a series of commits. Changes made directly from the github website create a commit for every single change, and you can't remove the extra commits to make it more clear. By the time you've perfected your change, there are 75 commits for a tiny code change, which makes it difficult for the reviewer to figure out what you did and how. By using the easy-to-follow user interface of Github Desktop (or the included more powerful git shell), you finally have control over your commits, and your work becomes cleaner and easier for everybody to understand. It's not a necessity, but if you want to contribute regularly, it's worth the effort to set it up.

[Github Desktop](https://desktop.github.com/)

####2. Fork this repository
This part is easy. While logged in to your GitHub account, go to [the repository's home page](https://github.com/zlsa/atc), and click 'Fork' at the top right. Boom.

####3. Clone this repository
After forking, you'll want to open up GitHub Desktop. In the pane on the left, click the '+', click your username, and choose to clone the 'atc' repository to wherever you want to save it on your computer. A standard place often used is `C:\src\atc`, but it really doesn't matter.

####4. Set up a local web server
The simulator isn't a static webpage, and thus needs to work with a "web server". There's many ways to do that, and the two example ways listed below are there just in case you aren't familiar, and want a walkthrough guide.

#####Python Web Server
Python 2.6 and higher come with a built-in web server. So if you've got python installed, just start the server by running `python -m SimpleHTTPServer` at the root of the atc project. The sim will then be available at "localhost". If you want, you can also specify the port; see the [python documentation](https://docs.python.org/2.6/library/simplehttpserver.html) for further information.

#####XAMPP
For beginners, XAMPP may be the best choice because it's easy-- very much just install it and point it to the directory where you downloaded the "ATC" repository from github. Only trick to get the apache web server working with this repository is to go and change the paths in apache's settings so it knows where to find the simulator files: set that to the path of wherever you cloned your repository to (mine is at `D:\src\atc` for example). I promise this is not nearly as complicated as it sounds... check out the second video to see it in action:

YouTube Tutorials:  
[XAMPP Web Hosting Tutorial](https://youtu.be/DFmPg_qWxA8)  
[Point Apache Web Server to Repository](https://youtu.be/z_n0XzNErTc?t=163)

####5. Get to work
Using the IDE or text editor of your choice, make whatever changes you want. Just please, for the love of all that is holy, please remember to add comments so your code can be understood by everybody. :+1: In your browser, go to "localhost" to load the game. We recommend Google Chrome in incognito mode, or otherwise hard-refreshing to forcibly reload your changed code, and avoid caching. Test your changes thoroughly, and after you've fixed everything, and you're ready to see your changes go live in this repository, create a pull request. It will be reviewed, discussed, and debated among the community, and if we like it... it'll get merged!