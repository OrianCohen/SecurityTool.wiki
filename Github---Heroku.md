How to connect your project with Heroku ``


**_Commit and push your code to git_**
> `git init`



> `git add .`



> `git commit -m "My first commit"`


**_Creating a Heroku remote_**
> `heroku create`

> `git remote -v`
You can use the git remote command to confirm that a remote name Heroku has been set for your app

> `heroku git:remote -a security-tool`

> `git push heroku master` 
Deploy your app to Heroku