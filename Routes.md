## List of express routes:

### Index
**GET /**  
Main landing page (checks of the user has a valid id to determine whether to load the signup page or the home page)

### Rooms
**GET /rooms**  
Return active rooms

**POST /rooms**  
Create a new room

**GET /rooms/roomId**  
Returns the users in the room

**POST /rooms/roomId/startGame**  
Starts the game given the roomId

### Users
**GET /users**  
Return the names of all the users

### Words
**GET /words/getRandomWords**  
Grab random words

