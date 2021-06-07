## Pulling
* Clone the repository into your local machine.
* Fork the repository. Add the remote by running the following command in the repository root:
```
git remote add forky git@github.com:<your_git_username>/sandboxportfolio.git
```
* Open with the IDE of your choosing. I use WebStorm.

## Run The App
* To run the app, you first need to configure a .env file.
```env
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_REDIRECT_URL=http://localhost/auth/google/redirect
NODE_ENV=development
```
* To get a `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET`, you must create a new Project in Google Cloud Platform. Then, enable the People API and setup your credentials.
* Start the app with docker-compose:
```bash
docker-compose up -d --build
```
* By default nodemon will watch for file changes and automatically restart the app. If you need to rebuild, you can stop the containers using the following command:
```bash
docker-compose down
```
* Hit `localhost` in your browser to use the app.

## Making Changes
* First, checkout `develop` and ensure the branch is up to date.
```
git checkout develop
git pull
```
* Create a new branch for development.
```
git checkout -b "descriptive_change_name"
```
* Make your changes.
* Add, commit, and push your changes:
``` 
git add .
git commit -m "Descriptive commit message"
git push forky
```
* Create a Pull Request from your feature branch into `origin/develop` and set trundler-dev as the reviewer.
* If your change is based on an issue, be sure to link the issue in the description of your Pull Request.

