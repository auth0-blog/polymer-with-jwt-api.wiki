Follow the [Set Up](https://www.polymer-project.org/1.0/start/toolbox/set-up) instructions from the Polymer Project for building an app:

1. Install the Polymer CLI: `npm install -g polymer-CLI`
2. Create a folder for your project
3. Initialize your project in the new folder: `polymer init starter-kit`
4. Serve the project: `polymer serve` (browse to [http://localhost:8080](http://localhost:8080))

Adding elements:

1. Install additional elements: `bower install --save PolymerElements/iron-ajax PolymerElements/iron-input PolymerElements/paper-input PolymerElements/paper-button`
2. Import `iron-ajax`, `iron-localstorage`, `iron-input`, `paper-input`, and `paper-button` in the appropriate views

Clone and run the API:

1. Clone [nodejs-jwt-authentication-sample](https://github.com/auth0-blog/nodejs-jwt-authentication-sample)
2. Serve the API: `node server.js` (runs on [http://localhost:3001](http://localhost:3001))