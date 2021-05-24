Welcome to the weeasel wiki!

# Background and Overview 
Hey, ever wanted to draw with your friends? We have the thing just for you. Check out Weeasel!!! The collaborative live drawing and chat board. You can create your own group sketches are even draw funny images that your friends have to guess. Let's see whose the Picasso fo the group.

We will need to implement:
* Web sockets for users to collaborate on in real time
* An environment that lets people draw and edit on
* User authentication so people have accounts to track their own data and friends
* AWS to store users drawings so they may refer to them later

# Functionality & MVP
* User authorization: sign up and sign in
* Having the ability to refer to created drawings later
* Being able to draw with friends in real time on a canvas
* Being able to chat with with friends in real time
* Hosting a pictionary like game where all participants can see whats being drawn as well as guess whats it may be
* Send receive and accept friend requests

**Bonus Features** 
* Option for different color themes

# Technologies and Technical Challenges

The main functionalities of weeasel are Websocket and Canvas API. Weeasel allows users can have conversation, draw a picture together, and play drawing game with your friends in real-time over the browser.

Backend
* Express
* MongoDB
* Websocket

Frontend
* Node.js
* React

### Technical challenges:
Integration between canvas drawings and AWS storage  
communication of live status across Websockets between servers.  


