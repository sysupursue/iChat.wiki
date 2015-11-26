##RTCSessionDescription

###属性
####RTCSessionDescription.type
RTCSessionDescription.type属性是一个RTCSdpType的枚举型变量，描述description's的类型
#####语法
```
var value = sessionDescription.type;
sessionDescription.type = value;
```
#####常见值
- **offer**，该描述在一个offer/answer交换中扮演一个初始化提议（initial proposal）的角色
- **answer**，该描述在一个offer/answer交换中扮演一个权威性的选择（definitive choice）的角色
- **preanswer**，该描述是一个临时的answer，后续当给出definitive choice的时候可能会被改变

####RTCSessionDescription.sdp
一个DOMString包含了描述session的SDP格式
#####语法
```
var value = sessionDescription.sdp;
sessionDescription.sdp = value;
```

#####常见值
该值是一个DOMString包含了SDP信息
```
v=0
 o=alice 2890844526 2890844526 IN IP4 host.anywhere.com
 s=
 c=IN IP4 host.anywhere.com
 t=0 0
 m=audio 49170 RTP/AVP 0
 a=rtpmap:0 PCMU/8000
 m=video 51372 RTP/AVP 31
 a=rtpmap:31 H261/90000
 m=video 53000 RTP/AVP 32
 a=rtpmap:32 MPV/90000
```

###方法
**RTCSessionDescription（）**

**RTCSessionDescription.toJSON()**：返回对象的JSON description

###栗子🌰
```
signalingChannel.onmessage = function (evt) {
    if (!pc)
        start(false);

    var message = JSON.parse(evt.data);
    if (message.sdp)
        pc.setRemoteDescription(new RTCSessionDescription(message.sdp), function () {
            // if we received an offer, we need to answer
            if (pc.remoteDescription.type == "offer")
                pc.createAnswer(localDescCreated, logError);
        }, logError);
    else
        pc.addIceCandidate(new RTCIceCandidate(message.candidate),
            function () {}, logError);
};
```