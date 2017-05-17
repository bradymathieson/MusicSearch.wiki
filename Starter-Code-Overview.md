Welcome to the nitty-gritty of the project! On this page, we will try to concisely describe all the moving parts on this project, and how they all work together to get your starter code working. We will reference the [[glossary|Glossary]], so make sure you are acquainted with it.

## When you enter `python run.py`...
Just like C++, when you run your website using `python run.py`, you are running a Python file. This is a unique file though-- it begins running and **does not terminate** until you manually shut down your website. In other words, this is the file that is running your website. However, it uses many other files to accomplish this. Here is an overview of the different files and languages that are used to accomplish this:

### `app.py`
`app.py` is responsible for creating a Flask website object and then [[importing|Glossary#import-command]] it to `run.py` to be used. You may be wondering: what is Flask?

**Flask** is a python library that is used to run websites. [Here](http://flask.pocoo.org/docs/0.10/quickstart/) is great resource to get started. Focus primarily on "Routing" all the way down to, and including, "URL Building". You should recognize other code on this page from the starter code, and by the end of this page, you should be well versed in how it works!

To create a Flask website, we must create a Flask object. In our starter code, we named it `app`, and called the `Flask(...)` constructor to create the object. Do not worry too much about the `__name__`, and let's continue forward.

### Back to `run.py`
This `app` object was imported from `app.py`, so now we can use it to start our website. But first, we need to actually customize the website! For this, we import data from `views.py`.

### `views.py`
This file looks extremely simple, but it is very important! Here, we are collecting all of our routes in one file so we can import them into `run.py` and thus have data to run our website.

Remember how we can only import files in Python that are in the same directory? To get around this, we use `sys.path.append` to allow files in the `/controllers` directory to be imported.

There are instructions in this file on how to edit this file. You will make additions as you create new routes for your website. Let's jump into the `/controllers` now to take a closer look at routing.

### `/controllers`
Your `/controllers` directory will contain all of the controllers you need to create your [[routes|Glossary#routes]]. 

For the sake of this project, **we will require that each route is contained in its own Python file, which must be imported in the `views.py` file** to be imported into the `run.py` file, so we can run these routes on our Flask object. This means that there are two layers of indirection for the files in this `controllers` directory (pretty cool, huh?). Make sure you are using our convention here with separate files, or expect to lose points on the core.

You will notice that the example route ends with a call to `render_template`. This is how we return the HTML code that will be rendered in the web browser. The templates must be stored in the `/templates` directory, so let's move onto there.

### `/templates`
Now, we are using [[HTML|Glossary#HTML]]. In particular, we are using a supercharged HTML which has the ability to incorporate [[Jinja templating|Glossary#jinja-templating]]. The glossary has explanations on what all of this means.

This directory contains a `base.html` which includes the base of the template, and an `index.html` which contains the code for the homepage of your website. Make sure to edit both when you need to. Whenever you create a new route, you will most likely have a new template that will need to be rendered for this specific route. That would go into this folder as a separate HTML file.

### Back to `/controllers`
Now that we have our template, we can return from our route functions.

### Back to `views.py`
Now that we have written all of our routes for our current website and they are all properly imported, we can send this information to `run.py`.

### Finally, back to `run.py`
Now that our current website (routes and templates) is implemented and linked to `run.py`, we can run our website! 

In Python, we use `if __name__ == '__main__':` similar to `int main()` in C++. Therefore, when this file is ran, it will enter this function, which will call `app.run()` with the [[debug flag|Glossary#debug-flag]] set to True. This function never returns! So, the only time `run.py` will terminate is when we manually terminate it, by hitting Ctrl-C on your keyboard.

That's it! This is how the puzzle of your website comes together. Make sure all the information on this page is understood before moving forward on this project. For any clarifications, feel free to ask specific questions on Piazza or in office hours-- this is the real meat of this project, so it makes sense to not understand everything on first read through.

## The Other Files
Here are files you will not editing, but should know what they are used for:
* **.gitignore** - there are certain files we don't want "checked-in" to our git repository, such as those which vary computer to computer. This file contains a list of which files we want to ignore. See git documentation for more info.
* **Procfile** - this file tells Heroku how it should run your website. See [here](https://devcenter.heroku.com/articles/procfile) for details.
* **README.md** - contains general information about your project.
* **requirements.txt** - This file contains a list of packages and their versions that your project depends on. If you wish to add a new package to your project, you should install it using Pip, then update the requirements file by doing: `pip freeze > requirements.txt`