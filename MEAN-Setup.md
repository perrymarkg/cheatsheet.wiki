Install NodeJS  
Install [Mongo DB](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-windows)  
Install Angular-Cli  


Create new angular app

```javascript
ng new angular-mean
```

navigate inside the created app and install express and body parser for the server

```node
npm install --save express body-parser
```

next create **server.js** file

```javascript
var express = require('express');
var bodyParser = require('body-parser');
var path = require('path');
var http = require('http');

var app = express();

var api = require('./api/index');

app.use(bodyParser.json());
app.use(bodyParser.urlencoded({ extended: false}));

// We point this to the 'dist' folder where the angular build file will reside when ng build is run
app.use(express.static(path.join( __dirname, 'dist')))

app.use('/api', api);

app.get('*'), (req, res) => {
    res.sendFile(path.join(__dirname, 'dist/index.html'));
}

var port = process.env.PORT || '3000'
app.set('port', port);

var server = http.createServer(app);
server.listen(port, () => console.log('Server running'))

```

next install mongodb to be used for the project.

```
npm install mongodb --save
```

run to global mongodb server

```
mongod
```
