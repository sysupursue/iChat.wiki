##WebRTC Session 生命周期

该文主要讲述WebRTC Session生命周期，从建立一条连接直到关闭连接都发生了什么。不涉及具体的处理连接的API，简单地讲述处理过程中为什么某些信息是必须的。详细见 [ Signaling and video calling](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Signaling_and_video_calling)实例。

###建立连接
互联网快速增长，原有的32位IP地址已不能满足人们的需求，新的64位地址正在被设计。但是他们意识到比起32位地址需要花更长的时间完成转换，一些聪明的人想到方法让多台电脑分享同一个32位IP地址。Network Address Translation（NAT）支持通过路由地址分享


###Signaling
Signaling是两设备之间发送控制信息的过程，用于决定通信协议、channel途径、媒体编解码器、格式和数据传输的方法以及一些必备的路由信息。对于WebRTC signaling 处理过程中最重要的是：没有定义标准规范，也就是说可以通过各种方式实现信号通信。

####Signaling过程中交换的信息
Signaling过程中有三类需要交换的信息：
（1）控制信息：用于建立、打开和关闭通信信道
（2）建立连接的信息：建立点对点通话所需要的IP地址和端口号
（3）媒体能力：双方关于媒体的类型、编解码器、分辨率等信息
只有signaling过程成功完成才能开始真正的打开WebRTC点对点连接

####signaling process
确保WebRTC session能正常开始的几个步骤：
（1）每端创建一个RTCPeerConnection对象代表WebRTC session两端
（2）每端为icecandidate事件创建一个处理器，通过信道将这些candidates发送到对方端
（3）每端为addstream事件创建一个处理器，从远程接收的stream,将被连接到它的消费者，如<video>元素
（4）发起者创建并与接收端分享一个唯一的标示符或者token，以便之间发起通话时可以被服务器识别。
（5）每端连接到一个agreed-upon的signaling 服务器，例如一个WebSocket服务器它知道之间如何交换数据
（6）每端告诉signaling服务器，它们想加入同一个WebRTC session（通过步骤4创建的标示符/token）