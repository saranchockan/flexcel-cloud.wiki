# Auth

For authentication, the authentication service Auth0 will be used. In order to customize the user interface of the login page, first login into auth0 via the Flexcel Cloud google account, then go to the following [link](https://manage.auth0.com/dashboard/us/flexcel-cloud/login_page). There, you can click on the tabs for Login, Password Reset, or Multi-factor Authentication to find editable HTML code, which can be changed in order to customize the user interfaces. 

[The video that was used to set up Auth0](https://www.youtube.com/watch?v=MqczHS3Z2bc&t=293s).

[This](https://auth0.com/docs/quickstart/spa/vanillajs/01-login) has information on accessing the authentication state, and [this](https://auth0.com/docs/libraries/auth0-single-page-app-sdk) has information on the log in and log out functions. 

After pulling the repository to your local workspace, go to the google drive, and in the information folder, there is an 'APIkeys.json' file. Add that to frontend/src in order for the API keys to work properly.  