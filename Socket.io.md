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

**Server(opts:Object)**：可选参数：
- **serverClient**：为服务器serverclient()设值
- **path**：为服务器path()设值
