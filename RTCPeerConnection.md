##RTCPeerConnection
RTCPeerConnection接口是代表本地端与远程端的WebRTC连接。它被用来高效的处理两端的流数据。
```
var peerConnection = window.RTCPeerConnection || window.mozRTCPeerConnection || 
                       window.webkitRTCPeerConnection || window.msRTCPeerConnection;
var sessionDescription = window.RTCSessionDescription || window.mozRTCSessionDescription ||
                       window.webkitRTCSessionDescription || window.msRTCSessionDescription;

navigator.getUserMedia = navigator.getUserMedia || navigator.mozGetUserMedia ||
                       navigator.webkitGetUserMedia || navigator.msGetUserMedia;
```
上述代码可以确保你在各个浏览器上的兼容性

###基本用法
基本的RTCPeerConnection用法需要通过生成的SDP来进行本地和远程两端的连接商讨。发起者通过发送一个offer到远程端来开启流程，收到接收或者是拒绝call的回应。

发起方和接收方都得创建自己的RTCPeerConnection的实例来代表连接的两端。

```
pc.onaddstream = function(obj){
    var vid = document.createElement("video");
    document.appendChild(vid);
    vid.srcObject = obj.stream;
}


// 关闭连接
function endCall(){
    var videos = document.getElementsByTadName("video");
    for(var i = 0 ; i < videos.length ; i++){
        videos[i].pasue();
    }

    pc.close();
}
```

###初始化一个通话
如果你是那个首先发起通话的人，那么你需要使用navgator.getUserMedia()来获取到视频流，然后把该流添加到RTCPeerConnection。一旦完成这个，调用`RTCPeerConnection.createOffer()`方法来创建一个offer，配置这个offer,然后通过之前建立好的连接将其发送到服务器。

```
// 1、从服务器获取朋友列表
// 2、用户选择一个朋友开始点对点连接
navigator.getUserMedia({audio:true,video:true},function(stream){
    // 添加本地流并不会触发onaddstream监听器中的回调函数
    pc.onaddstream({stream:stream});
    pc.addStream(stream);
    pc.createOffer(function(offer){
        pc.setLocalDescription(new RTCSessionSescription(offer),function(){
            // send the offer to a server to be forwarded to the friend you're calling.
        },error);
    },error);
});
```

###应答通话
反过来讲，那个朋友
```
var offer = getOfferFromFrind();
navigator.getUserMedia({video:true},function(stream){
    pc.onaddstream({stream:stream});
    pc.addStream(stream);

    pc.setRemoteDescription(new RTCSessionSescription(offer),function(){
        pc.createAnswer(function(answer){
            pc.setLocalDescription(new RTCSessionSescription(answer),function(){
                 // send the answer to a server to be forwarded back to the caller (you)
             },error);
        },error);
    },error);
});
```
