Debugging
To debug the user interface, start the server in debug mode. Edit app.js in the base folder and set the debugMode to true:
core.debugMode = true;

The app needs to be restarted so that the debug mode can be activated. Once activated scripts are injected over the HTTP server and can be debugged with the browser:
![debuging](https://user-images.githubusercontent.com/8376341/84861938-dee0e200-b07a-11ea-8766-aac217698234.png)
 
The scripts are always injected over localhost:8080/components

Also see the ping review on this wiki . The [process document ](https://github.com/IISJKU/EasyReading-dev/wiki/Process-for-adding-new-engines-to-the-Easy-Reader-Framework) will tell you what tests you need to do before going live

