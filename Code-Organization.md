### Code Organization

#### /actions
* alt.js actions (LIST OF ACTIONS TO COME)  
* ajax calls should be performed here
* submitting a form or clicking a button should create these actions
* dispatch necessary information

#### /bin
- www - server side socket.io is initialized here

#### /components
- react components (LIST OF COMPONENTS TO COME)

#### /public
- images 
- javascript render
- libraries (bower)
- stylesheets (css)

#### /routes
- express routes to provide necessary endpoints

#### /stores
- alt.js stores to provide states for react components

#### /util
- utilities the server uses

##### /util/db-scripts 
- needed database scripts

##### /util/socket-scripts
- load server side socket functions

#### /views
- jade rendered to provide footholds for any main react components