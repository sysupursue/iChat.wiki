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

**Server#onconnection(socket:engine#Socket):Server**：从接收到的engine.io socket来创建一个新socket.io客户端

**Server#emit**：发送一个事件给所有连接上德客户端。下面两个是等价的
```
var io = require('socket.io')();
io.sockets.emit('an event sent to all connected clients');
io.emit('an event send to all connected clients');
```

**Namespace**
代表一个已连接的套接字池，在一个给定的作用域下通过路径名来标识（如/chat）
默认客户端是连接到/.

####事件
- connection/connect.一旦有连接就fire.  参数：Socket,将要接收的socket

**Namespace#name:String**：namespace标示符属性

**Namespace#connected：Object**：Hash of Socket objects that are connected to this namespace indexed
by id.

**Namespace#use(fn:Function):Namespace**：注册一个中间件

**Socket**：套接字是和浏览器客户端交互的一个基础。套接字属于一个特定的Namespace(默认是/)，用于和客户端交流

**Socket#room:Array**：一个标识当前socket所在房间的字符列表

**Socket#client:Client**：Client对象的一个索引

**Socket#conn:Socket**：A reference to the underyling Client transport connection (engine.io
Socket object).

**Socket#request:Request**：A getter proxy that returns the reference to the request that
originated the underlying engine.io Client. Useful for accessing
request headers such as Cookie or User-Agent.

**Socket#emit(name:String[,...]):Socket**：触发一个事件给由name指定的socket标示符。任何其他的参数可以被包含
```
var io = require('socket.io')();
io.on('connection', function(socket){
  socket.emit('an event', { some: 'data' });
});
```