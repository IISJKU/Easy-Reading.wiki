# Workflow 
The framework can be operated in two different modes: The debug mode and the regular mode. As the name implies the debug mode makes injected scripts easier to debug, as it shows up as page-script. The regular mode injects scripts as string in the content script, where it is more difficult to insert breakpoints. 

## Terminology
Node.js
* •	HTTPS: This is just a normal web-server hosting the JS/CSS files to inject
* •	Websocket: A websocket server that is used to communicate with the extension.

Client:
* •	Background script: Privileged script, only one instance of this script is running, manages tabs and windows and communicates to the content script of each tab
* •	Content script: Privileged script, one instance per tab, communicates with background script, has direct access to the pages DOM, but not the it's JavaScript)
* •	Page script: JavaScript of the web-page, has no privileges
Workflow - Regular Mode 
 ![workflow](https://user-images.githubusercontent.com/8376341/84857606-1dbe6a00-b072-11ea-903d-678644caf048.png)
Figure 2: Sequence diagram of the workflow (regular mode)

## User login and code injection
When the extension loads a websocket is created to the Node.js server to fetch a user profile with a token. After that a user profile with an array of textual-data with scripts and CSS to inject is send back to the background script. Whenever a new webpage loads that is not a system page, the content script of the extension is loaded.
The downloaded script and data is injected into the content script of the page. Once loaded the code in this JS/CSS string creates the personalized user interface.

The content script creates also port to communicate with the background script.

### Cloud request
When a request for conversion of content to the cloud is made, an event is sent from the injected content script. This event contains information on what to convert, how to convert and where to display the result. This event is forwarded from content script to background script, which hosts the websocket connection to the Node.js websocket server. Using this connection the request is forwarded to the node.js server, where a response is created. This response is then sent back the same way and rendered in the webpage.
### Injected JS Request
A function of the injected content script is called, that does not require cloud engines to be performed. This is needed for client based actions that do not need to go via a server. 
### Discussion 
As with most architectures there are advantages and disadvantages to all option. This workflow was chosen for the run mode for the following reasons: 

Advantages (Pros)
* •	Injected as content script
* •	Allows to do everything in the cloud
* •	JS/CSS files injected are cached in the background script
* •	Content Security Policy of web-pages - works even with strict policies

Disadvantages (Cons)
* •	More difficult to debug - injected background script. However, this is overcome by having a different workflow for debugging.  

## Workflow - Debug Mode
 ![debug work flow (as discussed bellow)](https://user-images.githubusercontent.com/8376341/84857626-244ce180-b072-11ea-9e0b-c24f10078f55.png)
Figure 3: Sequence diagram of the workflow (debug mode)
### User login and code injection
When the extension loads a websocket is created to the Node.js server to fetch the user profile. After that a user profile with an array of URLs to scripts and CSS files to inject is send back to the background script. Whenever a new webpage loads that is not a system page, the content script of the extension is loaded.
The content script creates a port to communicate with the background script and requests the user profile. As soon as the user profile is received, the JS/CSS URLs in the profile are loaded and injected into the page script with jQuery . Once loaded the code in this JS/CSS files creates a simple user interface based on jQuery UI.

### Cloud request

When a request for conversion of content to the cloud is made, a custom event is sent from the injected page script to the content script. This event contains information on what to convert, how to convert and where to display the result. This event is forwarded from content script to background script, which has the websocket connection to the Node.js websocket server. Using this connection the request is forwarded to the node.js server, where a simple response is created. This response is then sent back the same way and rendered in the webpage.

### Injected JS Request

Here a function of the injected JS is called, that does not require cloud engines to be performed.

### Discussion
This workflow is being used for the debug mode because the following considerations:

Advantages (Pros)
* •	Easy to debug
* •	JS/CSS files injected are cached by the browser
* •	Debugging without having to restart the node.js server and then to login

Disadvantages (Cons)
We are not using this workflow in the regular mode because the following considerations:
* •	Communication between page-script and content script is done by custom events. Custom events can send additional data using the event.detail attribute. Communication works flawless from page script to content script - but not the other way round as content script is a privileged script, while the page script is not. On Firefox the event is received but the page script is not able get the additional data from event.detail. Therefore the data is stored in a data-tag of an element, and as soon as the event is received, the data is fetched from the tag.
* •	Content Security Policy of web-pages - images are not loaded, JS is loaded but images injected are not 
