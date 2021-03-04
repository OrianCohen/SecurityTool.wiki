How to connect your project with Heroku ``


**_Commit and push your code to git_**
> `git init`



> `git add .`



> `git commit -m "My first commit"`


> `git push origin --force`




***

**_Creating a Heroku remote_**
> `heroku create` -> will create new app in Heroku website 

_**Existing App**_
> `heroku login -m "` -> if you already have an app in Heroku you just need to log in

> `heroku git:remote -a security-tool`

> `git remote -v`
You can use the git remote command to confirm that a remote name Heroku has been set for your app



> `git push heroku master` 
Deploy your app to Heroku

> `heroku ps:scale web=1`

>`Heroku open`