Here is how you can get started on your web project. By the end of this tutorial, you will have a working website, which is a big step in finishing the project!

## Software Requirements
All team members should install the following software on their computer. Make sure you get started early!

* **Git** - You will be using the command line version of git.

    _macOS Users_: Install git from this [link](http://git-scm.com/downloads). 

    _Windows Users_: Follow the instructions on this [link](https://eecs183.org/docs/git_and_python_on_windows/).

* **Python 2.7** - Any version in the 2.7 series should work. Python 2.7 is pre-installed on all macOS machines, and will be installed on Windows using the instructions from the previous bullet.

* **Pip** - Pip is a python package manager. It will allow you to easily get new Python libraries to use in your project. [Installation instructions.](http://pip.readthedocs.org/en/stable/installing/)

    _macOS Users_: Those with OS X can also run `sudo easy_install pip`.

    _Windows Users_: [This video](https://www.youtube.com/watch?v=zPMr0lEMqpo) is a good walkthrough for installing pip. You should add both the Python base directory (likely `C:/Python27`) and the scripts directory (likely `C:/Python27/Scripts`) to your path. Adding them to your path allows you to run Pip and Python from the command line. For instructions, see [here](http://stackoverflow.com/questions/6318156/adding-python-path-on-windows-7). You will know it worked if you can type `pip` on the command prompt and not get an error.

* **A Text Editor** - For past projects, you used an IDE, such as Visual Studio or XCode. For this project, you will probably want to use a text editor. You will need to edit HTML and Python. Popular choices include [Sublime Text](http://www.sublimetext.com/), [Atom](https://atom.io), [Visual Studio Code](https://code.visualstudio.com), [Notepad++](http://notepad-plus-plus.org/), and many more. You are encouraged to do some research and pick whichever one you want.

## Project Setup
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

## Explanation Of Starter Files

Here are the files and directories you will be editing:
* **/controllers** - The files in this folder contain the logic for each page of your website (one file per page). In here, you provide the logic for how to render the HTML for each path.
* **views.py** - This file imports all of the pages of the website, held in the `/controllers` directory.
* **templates/base.html** - This file is the basic HTML template for your website. Other templates will add onto it.
* **templates/index.html** - This page is used as the template for the index page of the website. It extends the `base.html` page. It is used in the files within `/controllers` as a template. It includes examples of the Jinja markup, including `if` statements and `for` loops.

and here are files you will not editing, but should know what they are used for:
* **.gitignore** - there are certain files we don't want "checked-in" to our git repository, such as those which vary computer to computer. This file contains a list of which files we want to ignore. See git documentation for more info.
* **Procfile** - this file tells Heroku how it should run your website. See [here](https://devcenter.heroku.com/articles/procfile) for details.
* **README.md** - contains general information about your project.
* **app.py** - this is the core of your application. It includes the `app` object, which is used by Flask to run your website. If you need to add additional configuration variables, it is recommended that you do so here.
* **requirements.txt** - This file contains a list of packages and their versions that your project depends on. If you wish to add a new package to your project, you should install it using Pip, then update the requirements file by doing: `pip freeze > requirements.txt`
* **run.py** - This file includes a main to run your program locally.

## Next Steps

Now you have a working website! You should continue through the project overview page.