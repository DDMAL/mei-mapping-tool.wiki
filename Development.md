# Development

Cress uses Express, Node.js and Mongodb, and the views are made with pug (formerly jade). There are 5 main sections to the development structure of Cress. 

## Setup

Make sure you have all the requirements for the application to work. See [here](https://github.com/DDMAL/mei-mapping-tool/wiki/Installation) to setup the app. Once you have cloned the repository to your local machine, you can open a text editor of your choice (SublimeText, for example) and you will be ready to work on the development of Cress. 

## Models

There are 5 models located in the `model` folder, and a db.js file that is simply the connection call to the cluster. The cluster we are currently using is linked to a session in Mongodb Atlas. To gain access to this cluster, you must inform the developper in charge and you will be added as an admin. Each model is a schema that the mongodb database uses in order to save the data. The main schemas are the neumes, projects, storedImages and user schemas. The neumes schema has all the information that a neume component will have, such as the images in binary added to the neume, its name and classification. The project schema simply has a name and an array of users that have access to that project. The storedImages schema has all of the images stored in binary format, base64 and the id of the neume it is linked to. The user schema contains information about the registration data for a user, username, role, bio, collaborators and resetPassword tokens, used in the forget password feature and the profile page of the user. The images schema is used to save the paths of the images downloaded in the `uploads` folder for reference to the user only. 


## Public

All of the images used in the application, whether it be the favicon or the background image, are stored in the `images` folder of the public directory. The javascripts used for creating modals, ace editor instances and dropzones are located in the `javascripts` folder. The css files for the buttons, the background layout, the collapsible elements and the login style can be found in the `stylesheets` folder. 


## Routes

The `routes` folder is divided in 3 parts : `neumes`, `projects` and `router`. The neumes route takes care of the get, post, put and delete methods of the neumes on the show page. The projects route has information about creating new projects and getting projects from the database. The router.js file has the remaining routes that take care of the user authentication, the about page, the ability to upload/download files, and the ability to fork projects. Cress uses the MVC pattern where the routes are the controllers that interact with the model and simply render the views after completion. When making changes to the routes or the models, you can press `CTRL-C` in your bash to stop the process and `npm start` again to see the changes applied to the application. This is where you can find the routes for uploading files, forgot password and confirmation email sending with sendgrid. It's also worth noting that not all of the routes, especially the `/neume` ones, have .get functions. This means that they are called but ultimately render another page. For example, `/neume/:id/edit` gets called when editing a neume, but redirects back to the project where the neume resides once the changes have been saved to the database.

### Error Logging

Each of the route files has an error logging function at the top, which, when passed an error (and the current state of the execution through the `res` parameter) will render the error and its stack trace. It's important when changing or adding error logging to the route files that you always **return** the error or it's rendering, since continuing execution after trying to render an error will cause problems in express and will often cause the application to crash.

Since you can't print to the console or easily debug the logic in the route files, the best way to add debug statements is to use `logger.error()` to print things, and to add the following snippet to `logger.js` while in development:

`logger.add(new winston.transports.File({filename: 'test.log', level: 'error'}));`

Then all of your print statements will get written to `test.log`


## Views

Since many pages appear differently depending on whether you are logged in or not, many of the jade files contain if statements which read the render parameters to change the view of the page. For example, when you view a project you own you have the ability to edit it, while if you look at a project that you don't own you have the ability to fork it, and if you aren't logged in then you can only view and download projects.

There are also scripts that are called and run in the jade files, many of which have been moved into separate JavaScript files in `/public/javascripts/`. These scripts are included in the jade files, and called as helper functions. Passing the render parameters from the jade file to the external file can be tricky, so generally there is a script directly inside the jade files which creates new JavaScript parameters which are then passed to the external helper functions. In some cases (like initializing modals, or dynamic variable names) there is JavaScript executed directly inside the jade file.


## App.js

The `app.js` is the main file that controls the node-module requirements and how the routes are accessed by the user. There are also some routes for error handling in this file. If you want something to act upon every file in the application, you can add it in the apps.js file.

### sendgrid.env 

The forget password feature uses the `sendgrid` environment to send emails to users if they have forgotten their password so that they can reset it. The application is currently using a free session of the SendGrid app and allows for 100 emails maximum to be sent. We might need to change the environment for sending the emails in the future. 

### bin - www

This file is updated automatically and has information on creating the server. You can change the port from where to access the app in this file. 

## Database

Cress uses mongodb as its database. To manipulate the database manually, you can access the mongodb command line by simply typing `mongo`. If you wanted to delete some test projects from the development or production server, you would do something like:

```
use mei-mapping-tool
db.projects.deleteMany({'name': 'test'})
db.neumes.deleteMany({'project': {$nin: db.projects.find().map(function(item){return item._id.str})}})
```

This snippet would delete projects with the name 'test', and delete all the neumes in the database which aren't part of any project currently in the database by extracting the project IDs from all the projects, and deleting all neumes whose project ID isn't in that list. Code to delete users or manipulate tables in the database in other ways would be similar.

You can see the mongo command line docs [here](https://docs.mongodb.com/manual/mongo/)

## Licenses

Some of the licenses used in the application are listed under this folder. For more information on dependencies and modules used, you can see the `package.json` file.

 
