Welcome to the nitty-gritty of the project! On this page, we will try to concisely describe all the moving parts on this project, and how they all work together to get your starter code working.

## When you enter `python run.py`...
Just like C++, when you run your website using `python run.py`, you are running a Python file. This is a unique file though-- it begins running and **does not terminate** until you manually shut down your website. In other words, this is the file that is running your website. However, it uses many other files to accomplish this. Here is an overview of the different files and languages that are used to accomplish this:

### app.py
In C++, if we want to include another file, we use `#include "filename.cpp"`. We have used this previously to include header files. In Python, we can accomplish this by using the `import` command, as long as the file is in the same directory. This file is *imported* by `run.py`, and thus is ran.

`app.py` is responsible for creating a Flask website object and then giving it to `run.py` to be used. You may be wondering: what is Flask?

## The Other Files
Here are files you will not editing, but should know what they are used for:
* **.gitignore** - there are certain files we don't want "checked-in" to our git repository, such as those which vary computer to computer. This file contains a list of which files we want to ignore. See git documentation for more info.
* **Procfile** - this file tells Heroku how it should run your website. See [here](https://devcenter.heroku.com/articles/procfile) for details.
* **README.md** - contains general information about your project.
* **requirements.txt** - This file contains a list of packages and their versions that your project depends on. If you wish to add a new package to your project, you should install it using Pip, then update the requirements file by doing: `pip freeze > requirements.txt`