##WebRTC Signaling

####Signaling扮演的角色
在实时通信中，signaling有四个重要的角色：
- 商谈media capabilities 和 setting
- 在一个会话中标识和授权参与者
- 控制media会话，指示进度，改变或终止会话
- 密切关注，一个会话两端同一时刻的改变

######Media Negotiation
Signaling最终要的作用是在涉及到得端点之间交换SDP信息；

JSEP 

######Indentification and Authentication
WebRTC，两种non-signaling sources of identity
- 网页应用提供的上下文（context）
- 通过URL传递的identification，可以包含一个随机的token；参加WebRTC会话需要指定的token。

ZRTP：media path keying protocol，标识与授权不需要signaling channel参与
WebRTC使用DTLS-SRTP来提供media path identity

######控制媒体会话（Meida Session）
一些传统的多媒体signaling 协议，例如SIP、Jingle或一些专有的协议，可以提供会话控制。在WebRTC中，signaling需要用来初始化和改变媒体会

话，signaling不需要用来指示会话的状态和终止会话。取而代之的，ICE状态机可以提供这些信息。（简而言之，signaling提供会话的初始化以及会话

的改变，而ICE状态机则提供关于会话状态方面的信息）

######Glare Resolution
Signaling 协议例如SIP内置于glare resolution。Glare 的意思是当会话通信的两端尝试在同一时间搭建或者改变一个会话。这会导致一个非确定性（nondeterministic）状态的会话。SDP常被用来解决这一类问题

####Signaling Transport
WebRTC需要在两个浏览器之间搭建全双工（bi-directional）signaling通道。首先，传输的signaling信息将被讨论。三种常见的传输方式：HTTP、WebSocket和Data channel

######HTTP 传输
利用HTTP来进行数据传输

######WebSocket 传输
利用websocket进行数据传输

######Data Channel 传输
Data Channel一旦在两个浏览器之间建立，就会提供一个直达的、低延时的连接，适用于signaling传输。data channel初始化建立需要分离的signaling 机制，data channel不能用于所有的WebRTC signaling。

data channel的优势：可以缩短连接建立（connection establishment）时间

####Signaling  Protocol
WebRTC的signaling 协议的选择非常重要

######Signaling 状态机
注意并不是所有在signaling状态机中的状态需要在浏览器之间交换signaling message的。

使用标准signaling 协议的一个优势就是它的状态机被完整定义了，signaling message包含了路由的有用信息

TOADD Signaling 状态机

