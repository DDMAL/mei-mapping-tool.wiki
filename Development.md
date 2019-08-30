# Development

Cress uses Express, Node.js and Mongodb, and the views are made with pug (formerly jade). There are 5 main sections to the development structure of Cress. 

## Setup

Make sure you have all the requirements for the application to work. See [here](https://github.com/DDMAL/mei-mapping-tool/wiki/Installation) to setup the app. Once you have cloned the repository to your local machine, you can open a text editor of your choice (SublimeText, for example) and you will be ready to work on the development of Cress. 

## Models

There are 5 models located in the `model` folder, and a db.js file that is simply the connection call to the cluster. The cluster we are currently using is linked to a session in Mongodb Atlas. To gain access to this cluster, you must inform the developper in charge and you will be added as an admin. Each model is a schema that the mongodb database uses in order to save the data. The main schemas are the neumes, projects, storedImages and user schemas. The neumes schema has all the information that a neume component will have, such as the images in binary added to the neume, its name and classification. The project schema simply has a name and an array of users that have access to that project. The storedImages schema has all of the images stored in binary format, base64 and the id of the neume it is linked to. The user schema contains information about the registration data for a user, username, role, bio, collaborators and resetPassword tokens, used in the forget password feature and the profile page of the user. The images schema is used to save the paths of the images downloaded in the `uploads` folder for reference to the user only. 


## Public

All of the images used in the application, whether it be the favicon or the background image, are stored in the `images` folder of the public directory. The javascripts used for creating modals, ace editor instances and dropzones are located in the `javascripts` folder. The css files for the buttons, the background layout, the collapsible elements and the login style can be found in the `stylesheets` folder. 


## Routes

The `routes` folder is divided in 3 parts : `neumes`, `projects` and `router`. The neumes route takes care of the get, post, put and delete methods of the neumes on the show page. The projects route has information about creating new projects and getting projects from the database. The router.js file has the remaining routes that take care of the user authentication, the about page and the csv/fork features of the application. Cress uses the MVC pattern where the routes are the controllers that interact with the model and simply render the views after completion. When making changes to the routes or the models, you can press `CTRL-C` in your bash to stop the process and `npm start` again to see the changes applied to the application. This is where you can find the routes for uploading files, forgot password and confirmation email sending with sendgrid.

## Views

The views are separated depending on whether you are a public user or if you logged-in and can edit the projects. If you accessed the app as a public user, you will see the views from the `neumes` folder. The `user.jade` page has information about how the projects are shown and the `show.jade` has information about how the neumes are shown to a public user. If you register or log-in to the application, you will see the views from the `projects` folder. The files that have not been added to a folder are used everywhere such as the reset.jade page and the forgot.jade page for when you forget your password. If you make changes to the view, you can simply reload the page to see your changes, without having to stop the process.

## App.js

The `app.js` is the main file that controls the node-module requirements and how the routes are accessed by the user. There are also some routes for error handling in this file. If you want something to act upon every file in the application, you can add it in the apps.js file.

### sendgrid.env 

The forget password feature uses the `sendgrid` environment to send emails to users if they have forgotten their password so that they can reset it. The application is currently using a free session of the SendGrid app and allows for 100 emails maximum to be sent. We might need to change the environment for sending the emails in the future. 

### bin - www

This file is updated automatically and has information on creating the server. You can change the port from where to access the app in this file. 

## Licenses

Some of the licenses used in the application are listed under this folder. For more information on dependencies and modules used, you can see the `package.json` file.

 
