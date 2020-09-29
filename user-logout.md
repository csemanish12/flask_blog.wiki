# user logout
we will create a new route for logout. For logging out user we will be using logout_user method from flask-login package.

lets add these codes in our routes.py
```python
.
from flask_login import logout_user
.

@app.route("/logout")
def logout():
    logout_user()
    return redirect("/")
```
logout_user does not require any parameter as it already knows which user is logged in.

Implementation can be found over this [commit](https://github.com/csemanish12/flask_blog/commit/7fbcc876422f5c39c85df62388f4b04e0f0b47a7)