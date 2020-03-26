## Architecture
There exist separate repositories for the frontend and the backend. You can find the frontend repository [here](https://github.com/project-invisible/frontend). Front- and backend communicate with the help of a REST Api that is documented in the backend.

## User Interface
The application is separated into the map, the left sidebar and additional pages with static content that can be selected via the top navigation bar. For most actions users don't have to be logged in, as searching for universities or viewing the assesments of an university. Also the static content is accessible for everyone. 

![](https://user-images.githubusercontent.com/34370162/77632602-8522bd00-6f4e-11ea-9fa3-ed62e8409cd3.PNG)

However, some actions are restricted to logged in users. This concerns leaving an assessment, giving feedback, reporting users and adding entries to "Gender diverse cultures". Users can have the different roles "User", "Moderator" and "Admin". Only Moderators and Admins are able to see reported users and assesments and the feedback by users.

## Used Technologies
The application was bootstrapped with Create-React App, Jest and Typescript. Create-React App is a scaffolder that enables users to create a react app without any build configuration.
For the UI we use Material-UI as an UI framework. Material-UI comes with React components that enable a faster development and a uniform design.

For state management we are using the React library Redux that comes with a central state management. React is being used in version 16.12.0 and hooks are available and used in the application.

All Typescript interfaces are currently mantained in a folder called "types". In the future they should also be mantained in this folder.

For the creation of the map, [react-leaflet](https://react-leaflet.js.org/) and some additional leaflet packages are used. React-Leaflet provides an abstraction for leaflet so that it can be used as React components. For server-side communication the library "fetch" is in use.

To be able to merge a Pull Request, all tests have to be successful. The test are run with Travis. On every change to the master branch, a new build is triggered and the changes are deployed with the help of Travis to the server.

## Outlook
During the contextual design process we developed mutliple ideas that we weren't possible to realize yet. All of these ideas are collected as issues and we welcome everyone who wants to help implementing them in the future.