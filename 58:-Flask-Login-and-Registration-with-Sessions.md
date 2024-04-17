# Flask Login and Registration

Today we will be making a simple login/registration system for our website. To start with this lesson, clone (or copy) this starting code. It has some routes, templates, and styling prepared. 

We'll use Flask's session management to handle user sessions.

Make sure to have all the necessary imports:
```
from flask import Flask, render_template, request, redirect, url_for, session
from flask_sqlalchemy import SQLAlchemy
```

## Preparing database

First of all, let's initialize SQLAlchemy to create a User class, with its help we will store the User data:

```
app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///site.db'  # Change the database URI as per your needs
db = SQLAlchemy(app)

class User(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    username = db.Column(db.String(20), unique=True, nullable=False)
    password = db.Column(db.String(60), nullable=False)
```

Also add database creation:

```
if __name__ == '__main__':
    with app.app_context():
        db.create_all()
    app.run(debug=True)
```

## Register route and sessions

Currently if hit "Register" button, nothing happens. Lets implement the register route:

```
@app.route('/register', methods=['GET', 'POST'])
def register():
    if request.method == 'POST':
        username = request.form['username']
        password = request.form['password']
        user = User.query.filter_by(username=username).first()
        if user:
            return render_template('register.html', message='Username already exists')
        new_user = User(username=username, password=password)
        db.session.add(new_user)
        db.session.commit()
        session['username'] = username
        return redirect(url_for('login'))
    return render_template('register.html')
```

* This route handles both GET and POST requests. When a user visits the /register URL, they either see the registration template (GET request) or submit the form to register a new user (POST request).
* Inside the POST request block we extract the username and password from the form data submitted by the user (look at the register.html template)
* We then query the database to check if a user with the same username already exists. If a user is found, we render the registration form again with an error message indicating that the username already exists.
* If the username is unique, we create a new User object with the provided username and password. We add this new user to the database session and commit the transaction to persist the changes to the database.
* After successfully registering the user, we store their username in the session using `session['username'] = username`. Storing the username in the session allows us to keep track of the logged-in user across requests.
* Finally, we redirect the user to the login page (redirect(url_for('login'))) so they can log in with their newly registered credentials.

## Login route

However, for us to log in, we have to implement that as well: 

```
@app.route('/login', methods=['GET', 'POST'])
def login():
    if request.method == 'POST':
        username = request.form['username']
        password = request.form['password']
        user = User.query.filter_by(username=username).first()
        if user and user.password == password:
            session['username'] = username
            return redirect(url_for('home'))
        else:
            return render_template('login.html', message='Invalid username or password')
    return render_template('login.html')
```

* Similar to the register route, the login route handles both GET and POST requests.
* When a user submits the login form (POST request), we retrieve the entered username and password from the form data. (look at the login.html)
* We then query the database to find a user with the provided username. If a user is found and the password matches the one stored in the database, we consider the login successful.
* If the login is successful, we store the username in the session using session['username'] = username. This indicates that the user is logged in.
* After successful login, we redirect the user to the homepage (redirect(url_for('home'))).
* If the username or password is incorrect, or if no user with the provided username exists, we render the login form template again (render_template('login.html')) with an error message indicating invalid credentials.

So now, you should see 