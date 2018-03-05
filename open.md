# 这是一个用来开门的插件
## 示例
* 用户：芝麻开门
* 叮当：发出mqtt消息，并语音提示
## 配置（profile.xml）
```
open:
   host：'mqtt代理器的地址'
   port:'端口号'
   topic_p：'订阅的主题'
   message: '发送的消息'
```