# Node für Designer

* Tutorial von Daniel Shiffmann: https://www.youtube.com/watch?v=bjULmG8fqc8
* Node installieren über Website https://nodejs.org/en/

Basic Code server.js<br/><br/>
`var express = require('express');`<br/>

`var app= express();`<br/>

`var server = app.listen(3000);`<br/>

`app.use(express.static('public'));`<br/>

`console.log("my server is running");`<br/>

`var socket = require('socket.io');`<br/>

`var io = socket(server);`<br/>

`io.sockets.on('connection', newConnection);`<br/>

`function newConnection(socket){`<br/>
  

   ` socket.on('mouse', mouseMsg);`<br/>

    `function mouseMsg(data){`<br/>
        `socket.broadcast.emit('mouse', data); //msg geht nicht an den client der gesendet hat`<br/>
        `//io.sockets.emit('mouse', data); //msg geht an alle clients`<br/>
        `//console.log(data);`<br/>
    `}`<br/>
`}`<br/><br/>
set up package, create json file<br/>
`npm init`<br/><br/>

Install express, Install socket<br/>
`npm install express --save`<br/>
`npm install socket.io --save`<br/><br/>
Start server: <br/>
`node server.js`<br/><br/>
