##RTCSessionDescription

###属性
####type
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