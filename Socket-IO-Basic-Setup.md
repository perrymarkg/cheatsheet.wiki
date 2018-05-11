### Install

`npm install socket.io express --save`

#### Create `server.js`

```javascript
var app = require('express')();
var http = require('http').Server(app);
var io = require('socket.io')(http);

app.get('/', function(req, res){
  res.sendFile(__dirname + '/index.html');
});

io.on('connection', function(socket){
    console.log('a user connected');
    socket.on('disconnect', function(){
      console.log('user disconnected');
    });
    // EMITTING EVENTS USING SOCKET
    socket.on('settings saved', function(settings){
      io.emit('new settings', settings);
    })
  });

http.listen(3000, function(){
  console.log('listening on *:3000');
});
```

#### Run `server.js`

In current directory run
```
node server.js
```

or use [pm2](https://www.npmjs.com/package/pm2) to run the server as a package

```
pm2 start server.js
```

#### Connect to the server socket

add js script
```
<script src="http://localhost:3000/socket.io/socket.io.js"></script>
```

#### Send to server socket

```javascript
<script type="text/javascript">
        
        (function($){
            var socket = io.connect('http://localhost:3000');

            $(document).ready(function(){
                
                
                $('#settings_form').submit( function(e){
                    e.preventDefault();
                    saveSettings( $('#color').val() );
                })

            });

            function saveSettings(color){
                console.log(color, opts.base_url);
                $.ajax({
                    type: 'POST',
                    url: opts.base_url + 'testvue/savesettings',
                    data: {color: color},
                    success: function( r ){
                        socket.emit('settings saved', {color: color});
                    }
                });
            }
        })(jQuery);
    </script>
```

#### Listen to server socket

```javascript
<script>
 ( function($){

    var socket = io.connect('http://localhost:3000');
        socket.on('new settings', function(settings){
            $("body").css({backgroundColor: settings.color})
        });

 })(jQuery)
  
</script>
```

