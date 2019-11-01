# **Heroku Deployment**

## **Introduction**

Heroku is a free platform where we can deploy our web application and generate a puplic URL. This URL can be used as a normal web URL so that we can use it to show our project to other people. 

## **Task**

In this assignment we have to deploy the Assignment 9 to heroku platform.

## **Procedure**

In order to perform this task we have to first download the heroku CLI. Use the following link to download the heroku CLI.
Sign up on Heroku and create a new app.

![](https://user-images.githubusercontent.com/44099157/68005109-275da380-fc42-11e9-9374-46b8416c3866.JPG)

Enter the credentials for a new app and then click the create app.

![](https://user-images.githubusercontent.com/44099157/68005103-275da380-fc42-11e9-9211-b0f7e79950e4.JPG)

After creating the new app click the Heroku CLI option and then download the heroku CLI.

![](https://user-images.githubusercontent.com/44099157/68005104-275da380-fc42-11e9-928f-f47d1af0cd2e.JPG)

After downloading the CLI open the command prompt and move to the project directory.

Run the following command to make the empty local git repository in the folder.

**_git init_**

![](https://user-images.githubusercontent.com/44099157/68005105-275da380-fc42-11e9-8954-825d4e29db22.JPG)

After running this command run the following command to push all the files in the repository.

**_git add ._**

You have to login the heroku through cmd. For this run the following command

**_heroku login_** (in newer version running this command will open the browser to login)

**_heroku login --interactive_** (ask the user login credentials inside the command prompt)

![](https://user-images.githubusercontent.com/44099157/68005107-275da380-fc42-11e9-87ba-343b728c752b.JPG)

To run the app on heroku we have to add one more file in the project by the name of "**Procfile**". Write the following line in the Procfile.

**_web: node app.js_**

![](https://user-images.githubusercontent.com/44099157/68005111-27f63a00-fc42-11e9-9414-bd622839d94d.JPG)

Also make some changes in the **.js** file so that heroku can easily pick up the port to run the application.

![](https://user-images.githubusercontent.com/44099157/68005110-275da380-fc42-11e9-8ba1-12242f6e7fbc.JPG)

After making these changes go back to the command prompt and run the following command.

**_heroku git:remote -a app-name_**

After this it will generate a link.

![](https://user-images.githubusercontent.com/44099157/68005106-275da380-fc42-11e9-809a-c0c913eccd1c.JPG)

After this line run the final command.

git push heroku master

![](https://user-images.githubusercontent.com/44099157/68005108-275da380-fc42-11e9-89ed-1fb95321e2af.JPG)

Once the process is completed go to the heroku dashboard and click on the app to run it.

My application runs on the following link.

**_https://ase-as-lab9.herokuapp.com_**