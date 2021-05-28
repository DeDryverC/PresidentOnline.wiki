### Continuous integration
We did make continuous integration by pushing our code after every feature development. In fact everytime we had finished working on a part of a user story or a technical task we pushed our work to the github so that everyone could get the last version to keep working on it.

### Socket.io
We used socket.io, which is a JavaScript framework that allows us to use websockets, to make our frontend and backend communicate on the database changes, this framework is one of the main pieces of the project because without it we would have had to fetch every x seconds the database to check for new data, which would have been heavier for both the database and the node server.