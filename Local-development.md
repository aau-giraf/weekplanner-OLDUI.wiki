The weekplanner will by default run against the development (DEV) environment, when communicating with the api-client and the web-api. If you are developing some new features on the other repos it can be helpful to point the weekplanner at your local development.

# Api-client
Inorder to use your version of the api-client please follow these steps:
1. Open your cloned version of the weekplanner repo
2. In the top folder locate the *pubspec.yaml*-file
3. Go to line 13 (it should look like *ref: develop*)
4. Change *develop* to the name of your branch
5. Run `flutter pub get` in the terminal to update the packages 

**IMPORTANT** ***do remember to not upload this change to Github***

# Web-api
Inorder to use your version of the web-api please follow these steps:
1. Open your cloned version of the weekplanner repo
2. Go to the *lib* folder and locate the *main.dart*-file
3. Find line 19 (it should look like *environment.setFile('assets/environments.dev.json').whenComplete(()*)
4. Change *environments.dev.json* to *environments.local.json*

If you are using an IOS emulator, please proceed with the following steps:

5. Go to the *assets* folder and locate the *environments.local.json*-file
6. Find line 2 (it should look like *"SERVER_HOST": "http://10.0.2.2:5000",*)
7. Change *10.0.2.2* to *localhost*

> For this to work properly, you should run your local web-api and the weekplanner simultaneously

**IMPORTANT** ***do remember to not upload this change to Github***