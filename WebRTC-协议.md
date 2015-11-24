###ICE
Interactive Connectivity Established (ICE) 交互式连接建立：一个允许浏览器点对点连接的框架。直接进行点对点连接存在着很多原因。你需要穿越能够阻止连接的防火墙，你的设备在没有公共的IP地址时，给你一个唯一的地址，如果路由不能进行直接连接，则会通过服务器进行中转。ICE使用以下的技术来实现：

###STUN
Session Traversal Utilities for NAT,一个发现你的公共地址和解决在进行点对点直接连接时路由时的限制。
客户端的请求被发送到STUN服务器，服务器将返回客户端的公共IP地址和该客户端是否能够穿越NAT
![STUN 图式](https://mdn.mozillademos.org/files/6115/webrtc-stun.png)


###NAT
Network Address Translation , 用于给你的设备分配一个公共IP地址。router拥有一个公共的IP地址和连接到这个router所有的设备将会f分配一个私有IP地址。请求通过唯一端口将私有的IP地址转送给router的公共地址。这样你就不需要为每一个设备分配一个公共IP地址，也仍可以在因特网上被发现。[NAT详细介绍](https://zh.wikipedia.org/wiki/%E7%BD%91%E7%BB%9C%E5%9C%B0%E5%9D%80%E8%BD%AC%E6%8D%A2)

一些路由在谁能连接网络设备上会做出限制，这也表明即使我们拥有通过STUN服务器找到的公共IP地址，也不能创建一个连接。在这种情况下我们需要转用TURN

###TURN
一些路由器使用NAT引入一个叫做'Symmetric NAT'限制，这意味着路由将只接受你之前连接过的点对点连接。
Traversal Using Relays around NAT,通过打开一个与TURN服务器的连接和将服务器作为信息的中转站来实现穿越‘Symmetric NAT’的限制。你将创建一个与TURN服务器的连接，并告知所有向该服务器发送数据包的端点将会把这些数据转发给你。
![TURN图式](https://mdn.mozillademos.org/files/6117/webrtc-turn.png)

###SDP
Session Description Protocol , 用来描述多媒体内容连接的一个标准，如分辨率、媒体格式、编码/解码器等。这样连接的两端一旦接收到这个信息就能理解对方。本质上，元数据描述内容，但并不是媒体内容本身。