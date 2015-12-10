##How to use WEBRTC
###设置一个WebRTC会话
- 获得贝蒂媒体流
- 设置浏览器与端（peer 或者是浏览器或者是其他端点）之间的连接
- 将媒体流（media）与数据通道(data channel)添加到连接（connection）上
- 交换会话描述（session description）

TOADD WebRTC Session Establishment API View
TOADD WebRTC API View with Signaling

####获取本地媒体
getUserMedia（）
MediaStream API

####设置点对点连接（Peer Connection）
RTCPeerConnection
注意有服务器与无服务器时的区别

####交换媒体流和数据
交换SDP

####关闭连接
RTCPeerConnection.close()关闭连接
导致：ICE处理和媒体流停止

###WebRTC 例子实现
