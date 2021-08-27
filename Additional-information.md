### Continuous integration
We did make continuous integration by pushing our code after every feature development. In fact everytime we had finished working on a part of a user story or a technical task we pushed our work to the github so that everyone could get the last version to keep working on it.

### Socket.io
We used socket.io, which is a JavaScript framework that allows us to use websockets, to make our frontend and backend communicate on the database changes, this framework is one of the main pieces of the project because without it we would have had to fetch every x seconds the database to check for new data, which would have been heavier for both the database and the node server.

At this day we still didn't manage to make socket.io work on our host. In local it works perfectly but as soon as we host the website they don't work.
We tried a lot of thing that could be useful but it didn't manage to work and we still don't know why.
For example with tried several nginx host configurations, we tried a lot of react and node socket.io configurations aswell, we followed Mr Dubruille and Mr Noël tips but didn't work either. 
We checked if our ports were opened with netstat and they are working well.
We upgraded both socket.io packages, for client and server but it still didn't change anything.
The next links are some ways that we tried but without success and unfortunately the socket.io documentation isn't very provided for this kind of situation.
We also tried to host our website with heroku but it was changing the port we were using randomly so we were not able to use socket.io on heroku despite the fact that we changed configurations to especially use those ports.

* https://serverfault.com/questions/645643/using-nginx-to-proxy-multiple-instances-of-sockets-io
* https://stackoverflow.com/questions/29043879/socket-io-with-nginx
* https://socket.io/docs/v3/reverse-proxy/#NginX
* https://stackoverflow.com/questions/62704062/websocket-is-closed-before-the-connection-is-established-socket-io-usage-error
* https://serverfault.com/questions/535366/nginx-proxying-websockets-connections-not-closed
* https://support.pusher.com/hc/en-us/articles/360019089234-Why-am-I-receiving-WebSocket-is-closed-before-the-connection-is-established-error-messages-
* https://github.com/luixaviles/socket-io-typescript-chat/issues/5