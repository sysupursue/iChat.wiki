##Socket.io

###Server API
**Server**：通过require('socket.io')引入

**Server()**：创建一个新server(服务器)。使用或者不使用new都可以
```
var io = require('socket.io');
//or
var Server = require('socket.io');
var io = new Server();
```

**Server(opts:Object)**:
- **serverClient**：为服务器serverclient()设值
- **path**：为服务器path()设值

**Server(srv:http#Server,opts:Object)**：创建一个新服务器，与给定的srv绑定。

**Server(port:Number,opts:Object)**：将socket.io绑定到一个新http:Server服务器的端口

****
