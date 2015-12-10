##WebRTC Peer-To-Peer Media
通过服务器的通信与点对点建立连接通信的对比

###WebRTC and Network Address Translation（NAT）


###Hole Punching
Hole Punching是一个普通的IP包，用来验证一个特定的目标地址是否可达NATs



###Interactive Connectivity Establishment (ICE)

四类候选地址：Host 、 server reflexive 、 Peer reflexive 、 relayed

- Gathering candidate transport address
- exchange of candidate 
  浏览器之间candidate交换是通过signal channel进行的，candidates 有一定的顺序和优先级，host candidate优先级最高，其次是通过stun server 获取的映射地址，最后是通过turn server获取的映射地址(relayed);

  `Candidates are associated with a particular media stream in SDP`

- STUN Connectivity Checks
   ICE Agents generate STUN responses to any STUN connectivity requests they receive from their peer that pass authentication
   
   candidate配对：减少connectivity checks的数量，缩短获取一个working candidate的时间

