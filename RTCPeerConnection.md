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
