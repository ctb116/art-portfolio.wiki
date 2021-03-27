This project works with Firebase. The following setup and installation guide assumes you already have a Firebase account. You can set one up at [Firebase](https://firebase.google.com/) quite easily! 

## Create a Firebase Project

1. From the Firebase console, click `add project` or `create a project` if this is your first project using Firebase.
2. Enter a project name. This is a permanent name that will be used for your project's id.
3. Enable Google Analytics,
4. Select Default Account for Firebase when asked to Configure Google Analytics.

After the above steps, Firebase will take a moment to create your project. Follow the next steps to use this Firebase project in your application.

## Add Firebase to your web project

1. From the Project Overview page, click on `add app` or, if this is a new project, click the `</>` symbol to add a web app.
2. Enter an app nickname. This name can be changed later. Skip "set up Firebase Hosting". Click `register app` to continue.
3. Hold onto your web app's Firebase configuration. From the code block, it looks like this:

```
var firebaseConfig = {
    apiKey: "YOUR-UNIQUE-CREDENTIALS",
    authDomain: "YOUR-PROJECT-NAME.firebaseapp.com",
    projectId: "YOUR-UNIQUE-PROJECT-NAME",
    storageBucket: "YOUR-UNIQUE-URL",
    messagingSenderId: "YOUR-UNIQUE-CREDENTIALS",
    appId: "YOUR-UNIQUE-APPID"
    measurementId: "YOUR-MEASUREMENT-ID"

  };
```

You can find the information stored in `firebaseCongfig` at any time by clicking on the gear to the right of *Project Overview*.

4. Clone this repo.
5. In the root directory, create a `.env` file. Add these variables using your Firebase configuration:

```
REACT_APP_FIREBASE_API_KEY = "YOUR-UNIQUE-CREDENTIALS"
REACT_APP_FIREBASE_AUTH_DOMAIN = "YOUR-PROJECT-NAME.firebaseapp.com"
REACT_APP_FIREBASE_PROJECT_ID = "YOUR-PROJECT-FIREBASE-PROJECT-ID"
REACT_APP_FIREBASE_STORAGE_BUCKET = "YOUR-PROJECT-NAME.appspot.com"
REACT_APP_FIREBASE_MESSAGING_SENDER_ID = "YOUR-PROJECT-SENDER-ID"
REACT_APP_FIREBASE_APP_ID = "YOUR-PROJECT-APP-ID"
REACT_APP_FIREBASE_DATABASE_URL = "https://YOUR-PROJECT-NAME.firebaseio.com"
```

*Note:* Do not need firebaseConfig.measurementId`. For `REACT_APP_FIREBASE_DATABASE_URL`, use the url as is but add your Firebase project name instead of YOUR-PROJECT-NAME. Use hyphens for spaces as in the example.

6. Make sure `.env` is in your `.gitignore` file. If not, do so now and commit your .gitignore file.
7. From the root directory, run `npm install`
8. Run `npm start` to open project in your default browser


## Deployment
*more in progress*

###### Apache Servers

1. In the build folder, create a file called `.htaccess` and copy/paste the following:
```
Options -MultiViews
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteRule ^ index.html [QSA,L]
FallbackResource ./index.html
```
2. Create production build with `npm run build` 
