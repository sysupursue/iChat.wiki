##WebRTC connectivity

这篇文章将讲解WebRTC相关协议在点对点之间是如何交互、建立连接和传送数据的。

###什么是Offer/Answer和SignalChannel？
WebRTC连接的建立需要服务器的参与。通过SignalChannel。一系列的通信channel用于连接建立之前交换数据。我们需要交换的信息是Offer和Answer(包含SDP描述信息)

Peer A 是连接建立的发起者，将创建一个Offer。将A创建好的Offer通过选中的signal channel发送给Peer B。Peer B接收发送过来的Offer，并创建一个Answer。Answer将被发送给Peer A。

###什么是ICE candidate？
和上述信息传递一样，点对点连接之间必须交换网络连接相关的信息。这被称为一个ICE候选和详细说明了可用的方法对端能够通信（直接或通过一个TURN服务器）

###完整的信息交换
![清晰的信息交互图](https://mdn.mozillademos.org/files/6119/webrtc-complete-diagram.png)