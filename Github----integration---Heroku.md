How to connect your project with Heroku ``

**Steps:**
Make sure to follow those steps before commit and push to Github.
1. `pip install gunicorn`
2. Add file name "Procfile" with no extension and write inside this file: "web: gunicorn --bind 0.0.0.0:$PORT main:app"
3. `pip freeze > requirements.txt`


**_Commit and push your code to git_**
> `git init`


> `git add .`



> `git commit -m "My first commit"`


> `git push origin --force`




***

**_Creating a Heroku remote_**
> `heroku create` -> it will create a new app on the Heroku website 

_**Existing App**_
> `heroku login"` -> if you already have an app in Heroku you just need to log in

> `heroku git:remote -a security-tool` ->you need to connect your Heroku app to your git remote 

> `git remote -v`
You can use the git remote command to confirm that a remote name Heroku has been set for your app



> `git push heroku master` -> Deploy your app (code) to Heroku

> `heroku ps:scale web=1`

>`Heroku open`