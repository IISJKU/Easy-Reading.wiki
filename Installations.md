# Installations
## Framework
1. Download and install node.js: https://nodejs.org/en/download/
2.	Download and install MySQL  or a database with similar syntax like MariaDB 
3.	Checkout the framework code from the following repository:
4.	Create a new database
5.	Adjust the credentials to access the dataset in the database-config.js file. The default settings are: 
module.exports = {
    driver: "mysql",
    host: "localhost",
    user: "root",
    password: "",
    port:"3306",
    database: "easyreading",

};

6.	Use the console to run “npm install” in the root directory to install the dependencies:
![screen shot of dos ](https://user-images.githubusercontent.com/8376341/84858317-9a9e1380-b073-11ea-8548-750f57ada9f0.png)  
7.	Use “npm start” to start the Easy Reading framework: 
![screen shot of dos ](https://user-images.githubusercontent.com/8376341/84858302-92de6f00-b073-11ea-8616-5283cc11a4d9.png) 
8.	If the database is running, the credentials were properly updated in the dabase-config.js file, and node.js is installed the server will start-up properly resulting in the outcome above.
9.	Once the server is running you need to accept the self- signed certificates. This certificates are needed to simulate https on the local host. Open Chrome or Firefox and open the following URL: https://localhost:8080/
10.	Accept the certificate: 
 ![screen shot of warnign screen - click the process link at the bottom](https://user-images.githubusercontent.com/8376341/84858287-8bb76100-b073-11ea-898b-26db9cd13d67.png)
Note: You need to do this only once for Firefox. For Chrome it is required each time you restart your operating system.

## Client installation
### Firefox
1.	Clone or download and unzip the repository
2.	Open Firefox
3.	Open the url: about:debugging.
4.	Click on "This Firefox" in the left menu
 ![screen shot of left menu](https://user-images.githubusercontent.com/8376341/84858273-83f7bc80-b073-11ea-979c-dd804afa89af.png)
5.	Click on "Load temporary Add-on..."
 ![screen shot of the link in the main content](https://user-images.githubusercontent.com/8376341/84858244-77736400-b073-11ea-9960-81ed0c2c4587.png)
6.	Locate the manifest.json file in the EasyReading directory in the unzipped repository using the file dialog
 ![document manager](https://user-images.githubusercontent.com/8376341/84858244-77736400-b073-11ea-9960-81ed0c2c4587.png)
7.	The extension has been loaded successfully.
 ![thank you screen](https://user-images.githubusercontent.com/8376341/84858226-6e829280-b073-11ea-9ad2-3d2ebec3c410.png)
8.	To make the client connect to the localhost and not to the original server in the cloud, add “?debug=true” as parameter in the URL:
  ![moz-extension://cb22b367-5f12-482f-8832-e61e5db516ca/background/config/config.html?debug=true](https://user-images.githubusercontent.com/8376341/84858840-9e7e6580-b074-11ea-8d57-215d0719d1db.png)
9.	Hit enter and a cogwheel will appear, allowing you to change the cloud endpoint to localhost:  
![screen shot with the link to localhost at the bottom of the screen](https://user-images.githubusercontent.com/8376341/84858211-6591c100-b073-11ea-89c3-25253651fd8d.png)
### Chrome
1.	Clone or download and unzip the repository
2.	Open Chrome
3.	Goto: chrome://extensions/
4.	Enable the developer mode, and press the “Load unpacked” button
 ![load unpack button](https://user-images.githubusercontent.com/8376341/84859328-94a93200-b075-11ea-8545-f307db3be060.png)
5.	Select  the EasyReading directory in the unzipped repository using the file dialog
  ![thank you screen](https://user-images.githubusercontent.com/8376341/84858226-6e829280-b073-11ea-9ad2-3d2ebec3c410.png)
6.	Once the extension is loaded follow step 8 from the Firefox installation instructions to change the cloud endpoint to localhost
7.	Make sure that the self-signed certificate is trusted (Framework installation step 10). For Chrome this needs to do be done on each restart of the system.

### Restrictions
Some of the remote function will not work when running on localhost. An error message like this will be displayed when such a function is triggered:
 ![error screen - missing credentials ](https://user-images.githubusercontent.com/8376341/84858163-4abf4c80-b073-11ea-9db9-9cbf1e16b4e3.png)
The error arises because no credentials were found to access the service. As this credentials would enable anybody to access fee-based cloud services, the credentials for the following services are not public:
* All Amazon Webservices
* All IBM services
* All Microsoft Azure services
* All Texthelp services
