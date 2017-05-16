Here is how you can get started on your web project. By the end of this tutorial, you will have a working website, which is a big step in finishing the project!

## You will need...
All team members should install the following software on their computer. Make sure you get started early!

* **Git** - You will be using the command line version of git.

    _macOS Users_: Install git from this [link](http://git-scm.com/downloads). 

    _Windows Users_: Follow the instructions on this [link](https://eecs183.org/docs/git_and_python_on_windows/).

* **Python 2.7** - Any version in the 2.7 series should work. Python 2.7 is pre-installed on all macOS machines, and will be installed on Windows using the instructions from the previous bullet.

* **Pip** - Pip is a python package manager. It will allow you to easily get new Python libraries to use in your project. [Installation instructions.](http://pip.readthedocs.org/en/stable/installing/)

    _macOS Users_: Those with OS X can also run `sudo easy_install pip`.

    _Windows Users_: [This video](https://www.youtube.com/watch?v=zPMr0lEMqpo) is a good walkthrough for installing pip. You should add both the Python base directory (likely `C:/Python27`) and the scripts directory (likely `C:/Python27/Scripts`) to your path. Adding them to your path allows you to run Pip and Python from the command line. For instructions, see [here](http://stackoverflow.com/questions/6318156/adding-python-path-on-windows-7). You will know it worked if you can type `pip` on the command prompt and not get an error.

* **A Text Editor** - For past projects, you used an IDE, such as Visual Studio or XCode. For this project, you will probably want to use a text editor. You will need to edit HTML and Python. Popular choices include [Sublime Text](http://www.sublimetext.com/), [Atom](https://atom.io), [Visual Studio Code](https://code.visualstudio.com), [Notepad++](http://notepad-plus-plus.org/), and many more. You are encouraged to do some research and pick whichever one you want.

## Local Setup
1. In your terminal (or command prompt), go to the location where you wish to put the project. You **must** pick a location without any spaces in the path or step 5 will fail. For example, the Windows path `C:\Users\Brady Mathieson\EECS 183` would fail, but `C:\Users\Brady\EECS183` would work. On macOS, it should look something like `/Users/bradymathieson/EECS183/FinalProject` instead of `Users/bradymathieson/EECS 183/Final Project`.
2. Clone your team's repository - 

    ```
    git clone https://github.com/eecs183/Music_or_Movies_<##>_repository.git
    ```
   where `<##>` is the number of your group's repository.
**Be sure to clone your group's repository, NOT the WebScheduler starter code one!**
3. Enter the directory where you cloned the repository: 

    ```
    cd Music_or_Movies_<##>_repository 
    ```
   You should then check to make sure you see the starter code files (`ls` on OS X, `dir` on Windows).
4. Install the required software - 

    ```
    pip install -r requirements.txt 
    ```
   If you are using OSX and you receive a `Permission Denied` error, try 

    ```
    sudo pip install -r requirements.txt
    ```
5. Run the web server - `python run.py`
6. Try accessing your new website - open your browser, and go to `localhost:5000`
7. To stop your web-server, press Control-C in terminal (or command prompt).

**Success!** At this point, you should have a working website you can start to work on. If you run into problems, post on Piazza in the `music-or-movies` folder or visit our office hours.

## Deployment Setup
We will be using [Heroku](http://www.heroku.com) to deploy our websites. Heroku is a cloud hosting service which allows you to deploy your website with "one-click". It also has many add-ons which allow you to add nice features like a database or email sending to your website. It also is free for small websites, which will allow you to continue hosting your website after the semester has ended.

In this page, we're going to talk about how to deploy your website to Heroku. You should get your site deployed to Heroku ASAP to avoid any last minute problems.

All of your team members should go to [Heroku](http://www.heroku.com) and sign up.

### Creating Application
**Only one member of your team should complete this section.**

1. Login to heroku, click "New" in the top right and then "Create New App" to create a new app. Carefully pick your app name, it will be the first part of the URL of your website. Press Create.
2. On your app page, ensure "Deploy" is selected at the top menu. Press the "Github" button. Press "connect to github". You will be requested to login to github and authorize access. Then under search for repository, select "eecs183" from the dropdown menu, and your repository name in the search box, then press search. Press connect.
3. Press enable automatic deploys. This will make your website update every time you push to github.
4. Press "deploy branch" at the bottom of the page. Wait until you see a message like this:

    ```
    -----> Launching... done, v3
           https://my-cool-website.herokuapp.com/ deployed to Heroku
    ```

5. Copy the URL from the previous step, paste it into a new tab. You should see your website.
6. Press the "access" tab at top. Press edit. Add the email addresses of all your teammates. Also add the email **183web-sched@umich.edu**. This is how we will verify that you have not modified your website after deadlines. **If you do not share your website with us by the core deadline, you will receive a 0 for your deployed site. Do not forget this step!** *Make sure you press save*, otherwise all added members will be lost.


### Now What?
Great! Now you have a working website hosted in the cloud, but how do you use it? Now whenever you push to Github, your website on Heroku will be updated with the changes. It may take several minutes for the changes to be built and deployed.

You might notice that sometimes it will take a very long time (30+ seconds) for your website to respond. This is expected. The long delay is caused by your application idling. If it isn't accessed for a while, it will go into an idle state to save resources. When someone accesses the website when it's idle, it takes a while for it to restart. You shouldn't worry about this as it only occurs rarely.

Heroku has a bunch of other really cool features. You might find it helpful to install the [Heroku Toolbelt](https://toolbelt.heroku.com/), which will give you access to many command line tools. One that you might find handy is `heroku logs`, this will give you the log output from your application, allowing you to look for errors. Another handy one is `heroku ps`, this will let you know how long your website has been running. You should explore the dashboard to see what else is there.

For more information about Heroku, see the [documentation](https://devcenter.heroku.com/categories/python), it is very well written. At the very least, you should skim through [this documentation](https://devcenter.heroku.com/articles/getting-started-with-python-o) to understand what this guide has been having you do.

### Add Ons

Heroku also has great add-ons which allow you to easily add features like a database or email. Some cost money but many at least have a free-tier. You can certainly experiment around with these if you'd like.

Adding add-ons may require you to have a credit card on file on your account. If you do put a credit card on your account, be **very careful** that you understand what you're doing to avoid being charged. It is possible to accumulate very large bills using add-ons if you aren't careful. **We can't be responsible for you inadvertently generating expenses.**