##RTCDataChannel

RTCDataChannel代表两点连接的双向数据通道
该类型的对象可以使用RTCPeerConnection.createDataChannel()创建，或者是现存的RTCPeerConnection接收到一个datachannel事件，事件类型是RTCDataChannelEvent。

###属性

**RTCDataChannel.label (只读)**：返回一个DOMString包含一个name描述这个数据通道。并没有唯一性的限制

**RTCDataChannel.ordered （只读）**：返回一个Boolean值，指示传递数据时的顺序是否得到保证

**RTCDataChannel.protocol （只读）**：返回一个DOMString包含所用的subprotocol的名字，如果没有则返回空字符

**RTCDataChannel.id （只读）**：返回一个无符号短整数作为通道的唯一id。在创建RTCDataChanne对象的时候被设置

**RTCDataChannel.readyState （只读）**：返回一个枚举变量，RTCDataChannelState代表在数据连接之下的状态，有以下值：

- **connecting**：连接还未设置和激活，该状态为通过RTCPeerConnection.createDataChannel()创建数据通道的初始状态

- **open**：连接正在打开和运行

- **closing**：连接正处于将关闭的状态。没有新任务将被接收，但是被缓存下来的信息依然将被发送或者接收

- **closed**：连接已经被关闭

**RTCDataChannel.bufferedAmount （只读）**：

###事件处理
**RTCDataChannel.onopen**：当open事件接收到的时候触发。当数据传输被建立，这样一个事件将被触发
