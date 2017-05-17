# Useful Links
- [Codecademy HTML/CSS tutorial](https://www.codecademy.com/learn/learn-html-css) (complete *at least* chapters 1-5)
- [Flask quickstart](http://flask.pocoo.org/docs/0.10/quickstart/)

# Glossary
## CSS
CSS stands for **C**ascading **S**tyle **S**heets, and is essentially the design of a webpage. We already have our *content* (this is provided by the HTML), but now we can use CSS to say how we want our content to *look*. This can include customizing colors, sizes, ordering, layout... the list goes on. For a fantastic tutorial on CSS and how it fits with HTML, please complete chapters 3-5 of the Codecademy course on HTML/CSS, whose start is [here](https://www.codecademy.com/learn/learn-html-css).

## Debug Flag
The `debug` variable when running a Flask object simply allows the version of the site running in this shell to update whenever you save any files that would affect the running of the website. This includes any files that are imported in `run.py`. We set this to True in the starter code; please keep it this way. Otherwise, you will need to constantly kill and restart the website whenever you make any changes! Talk about tedious.

## HTML
HTML stands for **H**yper**T**ext **M**arkup **L**anguage, and is essentially the structure of webpage. Every webpage needs *content*, or the body of what we want to display. HTML is concerned with the content, and less so with how the content explicitly *looks* on a page (this is provided by CSS). For a fantastic tutorial on HTML and how to fit it with CSS, please complete the first 5 chapters of the Codecademy course on HTML/CSS, whose start is [here](https://www.codecademy.com/learn/learn-html-css).

## `import` command
In C++, if we want to include another file, we use `#include "filename.cpp"`. We have used this previously to include header files. In Python, we can accomplish this by using the `import` command, as long as the file is in the same directory. This file is *imported* by `run.py`, and thus is ran.

## Routes
What is a *route*? Essentially, Flask uses routes to specify one page versus another. Every URL starts with a base URL (`http://localhost:5000/` if running your website locally, and `http://your-website-name.herokuapp.com/` if you are running your Heroku website), and you will create new page types by appending on the end of this URL. For the rest of this page, we will use `BASE_URL` to refer to either, and you will insert whichever URL you need (either local or Heroku).

This is not to say each URL in a website is a different route-- we can generalize our routes using *variables*. For instance, if our route was specifically `/page`, then you would need to specifically navigate to `BASE_URL/page` to go into this route. However, if we define our route as `/<WORD>`, then we can navigate to `BASE_URL/hello` or `BASE_URL/goodbye` to go down this route. When we do this, we would obtain whatever `<WORD>` is as a variable we can use on our webpage. You will see why this is useful later! (more info on Flask routes can be found on the Flask quickstart page, which we will link again [here](http://flask.pocoo.org/docs/0.10/quickstart/)).

It is up to your group to do your own research using the [quickstart](http://flask.pocoo.org/docs/0.10/quickstart/) and the example to learn how to create routes in Flask/Python. If these do not answer all your questions, the internet (in particular YouTube) is a great resource to see some explanations.