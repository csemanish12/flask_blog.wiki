## Define routes for your application
In flask, we use route() decorator to tell flask what URL should trigger our function.

- create routes.py in blog directory and add the following codes
```python
@app.route("/")
def home():
    return "Hello World"
 
```
Here, flask will execute the home method when user visits the home url i.e localhost:5000/

similarly we can add multiple routes in the same way
```python
@app.route("/about")
def about():
    return "About Page"
```
here the flask will execute the about method when user visits the url localhost:5000/about


## Note: 
- For the routes to work, we need to import routes in our \__init\__.py 
- Importing routes in init file will inform flask about the existence of routes file ,
 otherwise flask will not know that routes file exists in our application 

 our \__init\__.py, will now be as follows
```python
from flask import Flask

app = Flask(__name__)

from blog import routes
```
**Remember to put the import for routes at the end of the files, or we will run into circular import

Implementation can be found over this [commit](https://github.com/csemanish12/flask_blog/commit/da90cc8effc6275fea387f2af04fad44f89f6c20)