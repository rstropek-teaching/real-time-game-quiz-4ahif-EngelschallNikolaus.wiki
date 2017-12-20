# Technical Concept
* Communication between the two players to a server through web sockets
* typescript (transformed into javascript), CSS, HTML is used
* The server runs on Node.js
* for recognizing the placing of discs the touch events of MDN are used
* (probably) SVG for graphics (but maybe the browsers DOM will do)
* a high score list (depending on the amount of turns/discs) with the names of the players and the date is stored on disk in the nedb database